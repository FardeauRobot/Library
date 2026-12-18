# Quand `new` échoue — `bad_alloc`, `operator new` et la machinerie

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/ALLOCATION_FAILURE.md)

Le compagnon de [`MEMORY.md`](MEMORY.md). Cette note-là couvre *comment*
fonctionne l'allocation — pile vs tas, le protocole `new`/`delete`,
la durée de vie, valgrind. Celle-ci couvre la partie qui surprend les
programmeurs C : **ce qui se passe quand l'allocation échoue**, et **ce
qu'est vraiment `new` en dessous**.

À retenir en une ligne : en C tu testes `if (!ptr)` parce que `malloc`
renvoie `NULL`. En C++, `new` **ne renvoie jamais `NULL`** — il
**lance une exception**. Ce test est donc du code mort, et tout le modèle
d'erreur est différent.

> **Zoom sur les mots-clés :** [`NEW`](../../lexique/NEW.md) · [`DELETE`](../../lexique/DELETE.md) · [`TRY/CATCH/THROW`](../../lexique/TRY_CATCH_THROW.md)
> **Voir aussi :** [`ERROR_MANAGEMENT.md`](../io-errors/ERROR_MANAGEMENT.md) (exceptions), [`POLYMORPHISM.md`](../oop/POLYMORPHISM.md) (destructeur virtuel, pourquoi `delete` compte)

---

## Table des matières

1. [`new` lance une exception, il ne renvoie jamais NULL](#1.%20new%20lance%20une%20exception%2C%20il%20ne%20renvoie%20jamais%20NULL)
2. [Pourquoi le C et le C++ diffèrent](#2.%20Pourquoi%20le%20C%20et%20le%20C%2B%2B%20diffèrent)
3. [Pas de `try`/`catch` → `terminate()` → `abort()`](#3.%20Pas%20de%20try%2Fcatch%20%E2%86%92%20terminate%28%29%20%E2%86%92%20abort%28%29)
4. [Abort sur `bad_alloc` vs segfault](#4.%20Abort%20sur%20bad_alloc%20vs%20segfault)
5. [L'attraper, et la porte de sortie `nothrow`](#5.%20L'attraper%2C%20et%20la%20porte%20de%20sortie%20nothrow)
6. [Simuler un échec (et les pièges)](#6.%20Simuler%20un%20échec%20%28et%20les%20pièges%29)
7. [Sous le capot : l'expression new vs `operator new`](#7.%20Sous%20le%20capot%20%3A%20l'expression%20new%20vs%20operator%20new)
8. [Redéfinir `operator new`](#8.%20Redéfinir%20operator%20new)
9. [Conseils 42](#9.%20Conseils%2042)

---

## 1. `new` lance une exception, il ne renvoie jamais NULL

```cpp
Animal *p = new Animal();
if (!p)            // ❌ DEAD CODE — this branch can never be true
    ...;
```

Quand `new` **réussit**, `p` est valide. Quand il **échoue**, il lance
`std::bad_alloc` *avant* que l'affectation ait lieu — le contrôle n'atteint
donc jamais la ligne suivante avec un mauvais `p`. Il n'existe aucun état
intermédiaire où `p` pointerait vers quelque chose de cassé. Le test `if (!p)` est
un pur réflexe de C ; supprime-le.

**Ce que contient `p` en cas d'échec dépend de la variante :**

| Forme | En cas d'échec, `p`… | `if (!p)` valide ? |
|---|---|---|
| `new Animal()` | n'est jamais affecté — le contrôle saute au `catch` le plus proche | non |
| `new (std::nothrow) Animal()` | contient `NULL` | oui |
| `malloc` du C | contient `NULL` | oui |

---

## 2. Pourquoi le C et le C++ diffèrent

Le C et le C++ sont parents, mais `new` et `malloc` sont **deux outils
différents avec deux protocoles d'échec différents** — et les deux existent en
C++ (oui, `malloc` renvoie toujours `NULL` en C++ ; ça n'a jamais été
changé).

La raison profonde pour laquelle `new` ne peut pas simplement renvoyer `NULL`, ce sont les **constructeurs** :

```c
void *p = malloc(size);     // C: ONE job — find bytes. NULL = "failed".
```
```cpp
Animal *p = new Animal();   // C++: (1) allocate  AND  (2) run the ctor
```

`new` alloue **et construit**. Un constructeur n'a **pas de valeur de
retour** — il ne peut pas `return NULL` pour signaler un échec. Le C++ a déjà
résolu « comment un constructeur signale-t-il un échec ? » avec les **exceptions**
(un constructeur qui échoue lance une exception). Comme `new` inclut la construction,
toute l'opération utilise ce même canal. Donc :

- **C / `malloc`** — minimal, sans machinerie d'exécution, erreurs via la
  valeur de retour. « Fais confiance au programmeur. » Ton réflexe `if (!ptr)`.
- **C++ / `new`** — ajoute la construction → doit utiliser les exceptions, car
  les codes de retour ne peuvent pas sortir d'un constructeur.

La discipline se transpose, elle change juste de cible : en C++ la
« protection » n'est pas le test de NULL, c'est **associer chaque `new` à
un `delete`** (voir [`MEMORY.md`](MEMORY.md#3.%20Le%20tas%20%E2%80%94%20new%20et%20delete)).

---

## 3. Pas de `try`/`catch` → `terminate()` → `abort()`

Un `bad_alloc` non attrapé ne corrompt rien et ne bloque rien — il
**remonte la pile d'appels** à la recherche d'un gestionnaire, et s'il n'y
en a aucun :

```
new throws bad_alloc
  → no handler in this function   → unwind up
  → no handler in main()          → unwind past main
  → nothing above main            → std::terminate()
  → terminate() calls abort()     → SIGABRT (6), exit code 134
```

Sortie réelle observée sur macOS / Apple Silicon (`-std=c++98`) :

```
libc++abi: terminating due to uncaught exception of type std::bad_alloc: std::bad_alloc
exit code: 134                 # 128 + 6 (SIGABRT)
```

**Subtilité du déroulement de pile :** pendant que l'exception remonte, les objets
automatiques (sur la pile) des portées abandonnées voient leur destructeur
appelé correctement. Mais **les objets du tas que tu as déjà créés avec `new` et
pas encore libérés avec `delete` fuient** — les lignes `delete` sont sautées :

```cpp
Animal *a = new Dog();   // succeeds
Animal *b = new Cat();   // throws here
delete a;                // ← SKIPPED — a leaks during unwinding
delete b;
```

(Pour un programme qui *plante*, ça n'a pas d'importance — l'OS récupère
tout à la sortie. Ça compte dans du code qui tourne longtemps, comme un serveur.)
Note : le fait que la pile soit déroulée ou non pour une exception *non attrapée*
dépend de l'implémentation.

---

## 4. Abort sur `bad_alloc` vs segfault

Les deux terminent le programme, mais ce sont des morts de nature opposée.

| | Abort sur `std::bad_alloc` | Segfault |
|---|---|---|
| Signal / sortie | `SIGABRT` (6), sortie **134** | `SIGSEGV` (11), sortie **139** |
| Qui l'a déclenché | **ton programme**, volontairement | l'**OS/le matériel**, contre ta volonté |
| Classe de comportement | **défini** — chemin d'échec prévu | **indéfini** — accès mémoire illégal |
| Message | nommé et précis : `std::bad_alloc` | générique : `Segmentation fault` |
| Rattrapable ? | **oui** — `try`/`catch` permet de récupérer | **non** — c'est un signal, pas une exception |
| Analogie en C | (le C n'a pas d'équivalent) | le plantage C classique (déréférencement de NULL, mauvais free) |

**Modèle mental :** l'abort sur `bad_alloc` est une *alarme incendie* — le
système de sécurité détecte un problème et arrête tout de façon ordonnée
(et tu peux installer un `catch` pour le gérer). Un segfault, c'est *le
plancher qui s'effondre* — pas d'avertissement, pas de gestionnaire, tu as touché de la mémoire qui
t'était interdite et le matériel t'a arrêté. Le premier est le *bon*
échec (nommé, défini, récupérable) ; le second est le
symptôme d'un comportement indéfini dans tes pointeurs.

---

## 5. L'attraper, et la porte de sortie `nothrow`

Si tu veux le gérer plutôt que de terminer :

```cpp
try {
    Animal *p = new Animal();
    // ...
    delete p;
}
catch (const std::bad_alloc &e) {   // needs #include <new>
    std::cerr << "allocation failed: " << e.what() << std::endl;
}
```

Attrapée, l'exception laisse le programme récupérer et sortir avec 0.

Si tu veux vraiment le `NULL`-en-cas-d'échec à la C, active-le avec la
forme **`nothrow`** — le seul cas où `if (!p)` après `new` est
correct :

```cpp
Animal *p = new (std::nothrow) Animal();
if (!p)            // ✓ valid here — nothrow makes new return NULL
    ...;
```

---

## 6. Simuler un échec (et les pièges)

Pour forcer un `bad_alloc`, demande plus de mémoire qu'il ne pourra jamais en être
fourni — mais deux pièges rendent l'exercice délicat :

### Piège A — `()` vs `[]`

```cpp
new char(n);    // a SINGLE char, initialized to value n  → 1 byte, always succeeds
new char[n];    // an ARRAY of n chars                     → n bytes, can fail
```

Les parenthèses allouent un seul objet et utilisent `n` comme sa *valeur* ;
les crochets utilisent `n` comme un *nombre d'éléments*. Pour demander une allocation énorme,
il te faut `[]`.

### Piège B — la taille doit être une valeur connue à l'exécution

```cpp
new char[static_cast<std::size_t>(-1)];   // ❌ COMPILE error: "array is too large"
```

Une taille constante à la compilation est évaluée et rejetée par le
compilateur avant que le programme ne tourne — ce n'est pas l'échec à l'exécution
que tu veux. Cache la taille derrière une valeur d'exécution :

```cpp
char *boom = new char[static_cast<std::size_t>(-1) - argc];   // ✓ throws at runtime
```

`static_cast<std::size_t>(-1)` est la façon propre en C++98 d'écrire
`SIZE_MAX` (`-1` reboucle sur tous les bits à 1).

---

## 7. Sous le capot : l'expression new vs `operator new`

« Comment `new` est codé » se divise en deux moitiés :

**Moitié 1 — `operator new` : une vraie fonction, remplaçable.** C'est
la fonction d'allocation qu'appelle `new`. Sa déclaration vit dans
`<new>` (marquée *« replaceable »*), et sa définition par défaut est
essentiellement :

```cpp
void *operator new(std::size_t size) throw(std::bad_alloc) {  // C++98 spec
    void *p = malloc(size);
    while (!p) {
        new_handler h = get_new_handler();   // optional installed hook
        if (!h) throw std::bad_alloc();       // give up → throw
        h();                                  // else let it free memory...
        p = malloc(size);                     // ...and retry
    }
    return p;
}
```

Donc l'`operator new` par défaut **appelle vraiment `malloc`** et
**fait vraiment `throw std::bad_alloc`** — ce qui confirme tout ce qui précède. La
boucle `new_handler` est un crochet que tu peux installer pour essayer de libérer de la mémoire
avant d'abandonner.

**Moitié 2 — l'expression new : une règle du langage.** `new Animal()`
lui-même est de la grammaire générée par le compilateur, pas une fonction que tu peux lire :

```
new Animal()  expands to:
  1. operator new(sizeof(Animal))     → raw storage     ← Half 1 (a function)
  2. run Animal::Animal() on it       → construct        ← language rule
  3. yield a typed Animal*                                ← language rule
```

C'est la séparation allouer-puis-construire : tu peux *remplacer* l'étape
d'allocation, mais l'étape de construction est gravée dans le langage.
`delete` en est le miroir inversé : destruction, puis `operator delete`
(→ `free`).

> Le `throw(std::bad_alloc)` du C++98 est une *spécification dynamique
> d'exceptions* — dépréciée en C++11, supprimée plus tard, mais
> `-std=c++98` l'attend encore. L'omettre déclenche
> `-Wmissing-exception-spec`.

---

## 8. Redéfinir `operator new`

Comme `operator new` est une vraie fonction, tu peux la substituer.
Deux manœuvres distinctes :

- **Remplacer la globale** — il y en a exactement une dans le programme ;
  définis la tienne et l'éditeur de liens l'utilise partout.
- **`operator new` par classe** — un membre `static` ; seule cette classe
  (et ses dérivées) l'utilise. Les autres gardent celle par défaut.

```cpp
class Animal {
    public:
        static void *operator new(std::size_t size) {
            std::cout << "Animal new: " << size << " bytes" << std::endl;
            return ::operator new(size);     // delegate to the global one
        }
        static void operator delete(void *p) {
            ::operator delete(p);
        }
};
```

(`operator new`/`delete` sont implicitement `static` — il n'y a pas encore
d'objet au moment de l'allocation.) Les surcharges avec des paramètres
*supplémentaires* coexistent avec celle par défaut : `nothrow` et le placement-`new`
(`new (ptr) T`) sont exactement ça.

**Pourquoi on le fait :** suivi des allocations / compteurs de fuites,
pools de mémoire (blocs prédécoupés pour des objets alloués des millions de
fois), mémoire spéciale (alignement, mémoire partagée/GPU). Une paire
`operator new`/`operator delete` globale personnalisée est l'astuce standard
pour un **compteur de fuites maison** — utile ici puisque valgrind ne
tourne pas sur Apple Silicon.

---

## 9. Conseils 42

- **Pas de `if (!ptr)` après `new`.** Code mort. (Valide seulement avec
  `new (std::nothrow)`.)
- **N'enveloppe pas `new` dans un `try`/`catch` en Mod00–04.** `bad_alloc`
  ne se déclenche qu'en cas de vrai manque de mémoire, ce qui n'arrive jamais pour des programmes jouets.
  Le laisser remonter (et `terminate`) est le défaut idiomatique —
  conforme à la règle du CLAUDE.md « pas de gestion d'erreur pour les cas
  impossibles ».
- **Associe chaque `new` à un `delete`** (et `new[]` à
  `delete[]`). C'est ça, la vraie « protection » en C++ — voir
  [`MEMORY.md`](MEMORY.md).
- **Les expériences d'échec ne sont pas des livrables.** Une sonde `bad_alloc`
  est excellente pour *comprendre* ; retire-la avant le rendu — un
  correcteur ne devrait pas tomber sur une allocation géante égarée.

---

## Voir aussi

- [`MEMORY.md`](MEMORY.md) — la mécanique : pile/tas, `new`/
  `delete`, `new[]`, durée de vie, RAII, valgrind. **À lire en premier.**
- [`ERROR_MANAGEMENT.md`](../io-errors/ERROR_MANAGEMENT.md) —
  exceptions, `try`/`catch`, déroulement de pile en général.
- [`POLYMORPHISM.md`](../oop/POLYMORPHISM.md) — destructeur virtuel :
  pourquoi `delete` via un pointeur de base en a besoin, découpage d'objet (slicing).
