# La mémoire en C++ — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/MEMORY.md)

Où vivent les objets, comment ils sont alloués, quand ils meurent. Les quatre
durées de stockage, le protocole `new` / `delete`, la variante pour les
tableaux, et la vue matérielle en dessous.

Écrit avec le Mod 01 de 42 comme point d'ancrage, mais ça s'applique à chaque module
qui possède une ressource. Si tu confonds `new` et `new[]`, ou que tu fuis
à travers un destructeur non virtuel, la correction commence ici.

> **Zoom sur les mots-clés :** [`NEW`](../../lexique/NEW.md) · [`DELETE`](../../lexique/DELETE.md) · [`STATIC`](../../lexique/STATIC.md) · [`SIZEOF`](../../lexique/SIZEOF.md)

---

## Table des matières

1. [Les quatre durées de stockage](#1.%20Les%20quatre%20durées%20de%20stockage)
2. [La pile — le stockage automatique](#2.%20La%20pile%20%E2%80%94%20le%20stockage%20automatique)
3. [Le tas — `new` et `delete`](#3.%20Le%20tas%20%E2%80%94%20new%20et%20delete)
4. [Tableaux — `new[]` et `delete[]`](#4.%20Tableaux%20%E2%80%94%20new%5B%5D%20et%20delete%5B%5D)
5. [Stockage statique et local au thread](#5.%20Stockage%20statique%20et%20local%20au%20thread)
6. [La durée de vie d'un objet, dans l'ordre](#6.%20La%20durée%20de%20vie%20d'un%20objet%2C%20dans%20l'ordre)
7. [RAII — l'idée centrale](#7.%20RAII%20%E2%80%94%20l'idée%20centrale)
8. [Ce qui se passe au niveau machine](#8.%20Ce%20qui%20se%20passe%20au%20niveau%20machine)
9. [`new` vs `malloc`, `delete` vs `free`](#9.%20new%20vs%20malloc%2C%20delete%20vs%20free)
10. [Bugs courants et comment les repérer](#10.%20Bugs%20courants%20et%20comment%20les%20repérer)
11. [Valgrind — lire la sortie](#11.%20Valgrind%20%E2%80%94%20lire%20la%20sortie)
12. [Dans les modules CPP](#12.%20Dans%20les%20modules%20CPP)
13. [Règles empiriques](#13.%20Règles%20empiriques)

---

## 1. Les quatre durées de stockage

Chaque objet C++ en a exactement une :

| Durée | Où il vit | Quand il meurt | Comment l'obtenir |
|---|---|---|---|
| **Automatique** | pile | à la sortie de la portée | `T x;` dans une fonction |
| **Dynamique** | tas | quand tu fais `delete` | `T* p = new T;` |
| **Statique** | `.data` / `.bss` | à la fin du programme | `static T x;` ou portée de fichier |
| **Thread** (c++11+) | stockage par thread | à la fin du thread | `thread_local T x;` — pas en c++98 |

À 42 (c++98), tu travailles avec les trois premières. Le stockage par thread
n'existe pas encore ; `thread_local` est apparu en c++11.

---

## 2. La pile — le stockage automatique

### Déclaration

```cpp
void f() {
    Zombie z("Bob");    // automatic, on the stack
    // use z...
}                       // ← ~Zombie() fires here; z is gone
```

Pas de `new`, pas de `delete`. L'objet vit le temps du bloc
où il a été déclaré.

### Quand l'utiliser

- Valeurs de courte durée, taille connue à la compilation.
- Tout ce qui tient dans la portée d'une fonction.
- Quand tu veux que la destruction se fasse automatiquement à la sortie.

### Le coût

Rien au-delà de la taille de l'objet. Allouer un objet sur la pile, c'est une
**seule mise à jour de registre** — le compilateur soustrait la taille de l'objet
du pointeur de pile (`rsp` en x86-64) à l'entrée de la fonction,
et la rajoute au retour.

### La limite

La taille de la pile est bornée (8 Mo par défaut sous Linux, 1 Mo pour les threads
macOS). Allouer un tableau de 10 Mo sur la pile plante avec un
segfault. Règle : si ça dépasse quelques Ko, mets-le sur le tas.

### Le piège — la durée de vie

```cpp
Zombie* bad() {
    Zombie z("Bob");
    return &z;       // ← returning address of a dying object
}                    // z is destroyed before the caller reads *result
```

Le cadre de pile qui contient `z` disparaît quand `bad` retourne. L'appelant
détient maintenant un pointeur vers un stockage libéré. Lecture/écriture =
comportement indéfini.

---

## 3. Le tas — `new` et `delete`

### Déclaration

```cpp
Zombie* z = new Zombie("Bob");   // one construction
// use z...
delete z;                         // one destruction + free
```

### Le contrat

**Chaque `new` doit être associé à exactement un `delete`.**

- Oublie le `delete` → **fuite**. La mémoire reste allouée jusqu'à la
  fin du programme. Valgrind signale « definitely lost ».
- Appelle `delete` deux fois sur le même pointeur → **double libération**. Corruption
  du tas, souvent un plantage au second appel ou plus tard dans une
  allocation sans rapport.
- `delete` sur un pointeur qui ne vient pas de `new` → **comportement
  indéfini**. Pareil pour `delete` sur `NULL` — sauf que `NULL` est
  explicitement sûr (ne fait rien).

### Ce que fait `new`

```cpp
Zombie* z = new Zombie("Bob");
```

...équivaut à :

```cpp
void* raw = operator new(sizeof(Zombie));   // 1. allocate raw memory
Zombie* z = new (raw) Zombie("Bob");        // 2. construct in place
```

Deux étapes : **allocation brute** (passe par `malloc` au bout du compte)
puis **construction sur place** (appelle le constructeur). Si le constructeur
lance une exception, `operator delete` est appelé automatiquement sur la mémoire brute
— pas de fuite.

### Ce que fait `delete`

```cpp
delete z;
```

...équivaut à :

```cpp
z->~Zombie();                     // 1. run destructor
operator delete(z);               // 2. free raw memory
```

Deux étapes dans l'ordre inverse : **destructeur** (peut déclencher des chaînes de
sous-destructeurs — par ex. `std::string` qui libère son tampon sur le tas),
puis **libération brute** (retour à `free`).

### Quand l'utiliser

- L'objet doit survivre à la fonction qui l'a créé.
- La taille ou le nombre n'est connu qu'à l'exécution.
- Polymorphisme — il te faut un `Animal*` qui pointe vraiment vers
  un `Dog`, ce qui veut dire que l'objet ne peut pas être un `Animal` sur la
  pile (c'est un `Dog` ; il doit vivre derrière un pointeur de base).

### Le piège — la propriété

Quand tu renvoies un pointeur vers le tas, tu confies à l'appelant une
**responsabilité** : il doit le `delete`. Documente le contrat
dans le header ou par une convention de nommage (`newFoo()` renvoie par convention
quelque chose que l'appelant doit libérer).

---

## 4. Tableaux — `new[]` et `delete[]`

### La syntaxe

```cpp
Zombie* horde = new Zombie[10];   // 10 default-constructed zombies
// ...
delete[] horde;                    // ALL 10 destructors run, then free
```

### Les règles clés

- `new T[N]` invoque le **constructeur par défaut** de `T` N fois. Tu
  ne peux pas passer d'arguments au constructeur élément par élément en c++98.
- `new T[N]` est **un seul** appel à `operator new[]` pour `N * sizeof(T) +
  cookie`. Pas N allocations.
- `delete[] p` exécute **les N destructeurs** dans l'ordre inverse, puis
  libère tout le bloc en un seul appel.
- **`new T[N]` associé à `delete p` (sans `[]`) est un UB.** Incohérence
  de comptabilité de l'allocateur — généralement un plantage, parfois une
  corruption silencieuse.
- **`new T` associé à `delete[] p` est aussi un UB.**

### Le cookie

L'allocateur doit connaître N pour que `delete[]` puisse exécuter N destructeurs.
Implémentation typique : ajouter 8 octets en tête du bloc pour stocker N.

```
   returned ptr
        ↓
┌────┬──┬──┬──┬──┬──────────┐
│ N  │T0│T1│T2│..│(padding) │
└────┴──┴──┴──┴──┴──────────┘
 ← 8 →
(cookie)
```

`delete[] ptr` fait `N = ptr[-8]`, puis détruit `ptr[N-1..0]`,
puis libère `ptr - 8`.

### Pourquoi seulement le constructeur par défaut

`new T[N]("arg")` n'existe pas. Si `T` n'a pas de constructeur par défaut, cette
ligne ne compile pas. Tu initialises les éléments ensuite :

```cpp
Zombie* horde = new Zombie[N];
for (int i = 0; i < N; ++i)
    horde[i].setName(chosenName(i));
```

### Quand l'utiliser

Rarement, à 42. `std::vector<T>` couvre la plupart des cas à partir du Mod 08.
Le Mod 01 ex01 utilise `new[]` précisément pour te faire voir
la distinction entre new de tableau / delete de tableau.

---

## 5. Stockage statique et local au thread

### Durée statique

```cpp
static int counter = 0;    // file scope, or inside a function (once)
```

- Initialisé **une seule fois**, avant que `main` ne démarre (ou à la première utilisation si
  c'est local à une fonction).
- Détruit après le retour de `main`.
- Vit dans le segment `.data` (s'il est initialisé) ou `.bss` (s'il est
  initialisé à zéro) de l'image du programme — littéralement une partie du
  binaire sur disque pour `.data`, alloué au chargement pour `.bss`.

### Membres statiques de classe

```cpp
class Account {
    static int _nbAccounts;   // declaration
};

// In .cpp:
int Account::_nbAccounts = 0;   // definition — allocates storage
```

Un seul stockage par classe, partagé entre toutes les instances. L'exercice
`Account` du Mod 00 entraîne exactement ça.

### Local au thread — c++11+ uniquement

Indisponible en c++98. À ignorer pour 42.

---

## 6. La durée de vie d'un objet, dans l'ordre

Pour une variable automatique :

```
Entering scope:
  1. Raw storage allocated on stack (sp decrement).
  2. Constructor runs.
  3. ← Object is alive, usable.
Exiting scope:
  4. Destructor runs.
  5. Raw storage released (sp increment).
```

Pour un objet sur le tas :

```
new:
  1. operator new: ask for raw memory (typically malloc).
  2. Constructor runs.
  3. ← Object is alive, usable.
delete:
  4. Destructor runs.
  5. operator delete: return memory to the allocator (typically free).
```

Pour un tableau :

```
new T[N]:
  1. operator new[]: one big malloc for N*sizeof(T) + cookie.
  2. For i in 0..N-1: construct T at offset i. If ctor i throws,
     destroy 0..i-1 in reverse, then rethrow.
  3. ← N objects alive.
delete[] p:
  4. Read N from cookie.
  5. For i in N-1..0: destroy T at offset i.
  6. operator delete[]: free.
```

---

## 7. RAII — l'idée centrale

**Resource Acquisition Is Initialisation** (l'acquisition d'une ressource est une initialisation). Chaque ressource (mémoire
du tas, descripteur de fichier, socket, mutex) est **possédée** par un objet, et
**libérée** dans le destructeur de cet objet.

```cpp
class FileReader {
    std::ifstream ifs;
public:
    FileReader(std::string const& path) : ifs(path.c_str()) {
        if (!ifs) throw std::runtime_error("open failed");
    }
    ~FileReader() {
        // ifs's destructor closes the file automatically
    }
};

void f() {
    FileReader r("data.txt");
    // ... use r ...
}   // ← file closed here, no matter what (even on exception)
```

Le destructeur du membre `ifstream` ferme le fichier. `r` est sur la
pile, donc son destructeur est garanti de s'exécuter à la sortie de la portée —
retour normal *ou* propagation d'exception. Aucun chemin de fuite.

**Le RAII est la raison pour laquelle tu as rarement besoin de `try/finally` en C++.** Tu as
un nettoyage déterministe gratuitement.

Pour la mémoire du tas, RAII veut dire : **enveloppe `new`/`delete` dans une classe dont
le destructeur fait le `delete`**. `std::string` est l'exemple
type — tu n'appelles jamais `free` sur le tampon d'une `std::string`
parce que `~string()` s'en charge.

---

## 8. Ce qui se passe au niveau machine

### Allocation sur la pile

```cpp
Zombie z("Bob");    // sizeof(Zombie) = 32 bytes, say
```

Sortie du compilateur (x86-64, simplifiée) :

```asm
sub  rsp, 32              ; reserve 32 bytes on the stack
lea  rdi, [rsp]           ; point rdi at the reserved space
mov  rsi, "Bob"           ; arg 2: name
call Zombie::Zombie       ; run ctor on stack slot
```

Au retour de la fonction :

```asm
lea  rdi, [rsp]
call Zombie::~Zombie      ; dtor
add  rsp, 32              ; release stack
ret
```

Surcoût total : 2 instructions pour l'allocation (`sub`/`add`). L'objet
vit dans le cache L1 si la pile est chaude (presque toujours).

### Allocation sur le tas

```cpp
Zombie* z = new Zombie("Bob");
```

...compile à peu près en :

```asm
mov  rdi, 32              ; arg: size
call operator new          ; returns ptr in rax
mov  rdi, rax
mov  rsi, "Bob"
call Zombie::Zombie       ; ctor
```

`operator new` finit par appeler `malloc`, qui :

1. Cherche dans la liste libre de l'allocateur un emplacement libre de 32 octets.
2. Trouvé → O(1), renvoie l'emplacement.
3. Pas trouvé → demande plus de pages au noyau (`brk` ou `mmap`). Le
   noyau réserve des pages virtuelles et ne les associe à de la RAM physique
   qu'au premier accès.

Coût typique : 10-100 ns sur une liste libre chaude en L1, des microsecondes sur un
`mmap` neuf. L'allocation n'est pas gratuite.

### Libération sur le tas

```cpp
delete z;
```

...donne :

```asm
mov  rdi, z_ptr
call Zombie::~Zombie
mov  rdi, z_ptr
call operator delete
```

`operator delete` → `free`. La mémoire reste en général dans
l'allocateur (elle retourne dans la liste libre), elle n'est pas rendue au
noyau. C'est pourquoi `valgrind` peut montrer une fuite alors que le
tas est vide à la fin du programme — l'image du processus détient encore
ces pages.

### `new[]` de tableau

Pour `new Zombie[10]` :

```asm
mov  rdi, 328             ; 10 * 32 + 8 (cookie)
call operator new[]
mov  [rax], 10            ; store N in cookie
lea  rbx, [rax + 8]       ; ptr to first element (skipping cookie)
; loop 10 times: ctor at rbx + 32*i
; return rbx
```

Sur `delete[]` :

```asm
mov  rax, [rbx - 8]       ; read N
; loop: dtor at rbx + 32*i, i = N-1..0
lea  rdi, [rbx - 8]
call operator delete[]
```

---

## 9. `new` vs `malloc`, `delete` vs `free`

| Caractéristique | `malloc`/`free` | `new`/`delete` |
|---|---|---|
| Origine | C | C++ |
| Exécute le constructeur | ✗ | ✓ |
| Exécute le destructeur | ✗ | ✓ |
| Typage sûr | ✗ (renvoie `void*`) | ✓ |
| En cas de manque de mémoire | renvoie `NULL` | lance `std::bad_alloc` |
| Redéfinissable par classe | non | oui |
| S'associe avec | `free` uniquement | `delete` (ou `delete[]`) |

**Ne les mélange jamais.** `malloc` + `delete` = UB. `new` + `free` = UB.

À 42, tu utilises exclusivement `new`/`delete` (le sujet interdit
`*alloc`/`free`). Ça inclut l'intérieur d'`operator new` —
si tu le redéfinis, utiliser `malloc` en interne est *permis* parce que
c'est comme ça qu'on l'implémenterait. Mais côté utilisateur, reste dans
le monde de `new`/`delete`.

---

## 10. Bugs courants et comment les repérer

### Fuite

```cpp
Zombie* z = new Zombie("Bob");
// ... forgot delete ...
```

**Symptôme :** `valgrind` signale « definitely lost: 32 bytes in 1
blocks ».

**Correction :** ajoute le `delete` manquant sur chaque chemin de sortie (return,
exception, sortie anticipée).

### Double libération

```cpp
delete z;
// ... later ...
delete z;   // UB
```

**Symptôme :** plantage au second `delete` ou plus tard, parfois avec
`*** Error in '...': double free or corruption ***`.

**Correction :** mets le pointeur à `NULL` après le `delete` (un double
`delete` sur null est sans danger), ou évite complètement le delete en double.

### Utilisation après libération

```cpp
delete z;
z->attack("somewhere");   // UB
```

**Symptôme :** plantage aléatoire, ou pire, lecture silencieuse de mémoire libérée
(parfois ça marche, parfois c'est n'importe quoi). Valgrind l'attrape avec
« Invalid read of size N ».

**Correction :** ne le fais pas.

### `new` / `delete[]` dépareillés

```cpp
Zombie* horde = new Zombie[10];
delete horde;               // UB: should be delete[]
```

**Symptôme :** valgrind : « Mismatched free() / delete / delete[] ».

**Correction :** associe-les. `new` ↔ `delete`, `new[]` ↔ `delete[]`.

### Fuite via un destructeur non virtuel

```cpp
Animal* a = new Dog();   // Dog owns a Brain*
delete a;                 // if ~Animal is not virtual: Brain leaks
```

**Symptôme :** valgrind montre une fuite du `Brain`. Si `Brain`
possède lui-même quelque chose, la fuite se propage en cascade.

**Correction :** `virtual ~Animal();`.

---

## 11. Valgrind — lire la sortie

```bash
valgrind --leak-check=full --show-leak-kinds=all ./program
```

Messages clés :

- **`definitely lost`** — un pointeur vers de la mémoire allouée a été
  écrasé ou est sorti de portée sans `delete`.
- **`indirectly lost`** — ce qui possède ce bloc est lui-même perdu.
  Corrige la fuite parente, celle-ci disparaît.
- **`possibly lost`** — valgrind n'est pas sûr (par ex. le pointeur pointe
  au milieu d'un bloc). En général c'est quand même ta faute.
- **`still reachable`** — à la sortie, le pointeur était encore détenu par
  quelque chose, mais il n'y a pas eu de `delete` avant la sortie. Pas strictement une
  fuite (l'OS récupère la mémoire), mais le sujet la traite comme telle.
- **`Invalid read/write of size N`** — utilisation après libération ou hors limites. Arrête
  tout, lis la trace de pile.

Les traces de pile de valgrind pointent vers le site d'**allocation** ou de
**libération**, pas là où le bug s'est manifesté. La backtrace
est celle du thread où la mauvaise opération a eu lieu.

---

## 12. Dans les modules CPP

| Module | Notion mémoire entraînée |
|---|---|
| Mod 00 | Pile (objets locaux, tableau de `Contact` du répertoire) |
| Mod 01 ex00 | Pile vs tas explicitement (`newZombie` vs `randomChump`) |
| Mod 01 ex01 | Tableau sur le tas (`new Zombie[N]` + `delete[]`) |
| Mod 01 ex03 | Membre référence (pas d'allocation, mais des décisions proches de la mémoire) |
| Mod 02 | Pile, entièrement — `Fixed` n'a pas de tas |
| Mod 03 | Pile, surtout — les classes ne contiennent que des `std::string` |
| Mod 04 ex01+ | Tas + destructeur virtuel + copie profonde de pointeurs polymorphes |
| Mod 08+ | `std::vector`, `std::list` — tas, mais enveloppé en RAII |

Le Mod 04 ex01 est l'endroit où tout ça converge. Réussis-le là, et le
reste paraît évident.

---

## 13. Règles empiriques

1. **Préfère la pile.** Si tu n'as pas *besoin* du tas, ne l'utilise
   pas. Le nettoyage automatique est la meilleure des sécurités.
2. **Un seul propriétaire par ressource.** Chaque allocation sur le tas a exactement
   une classe/fonction responsable de son `delete`. Si tu ne sais
   pas laquelle, repense la conception.
3. **RAII partout.** Ce qui alloue est aussi ce qui
   nettoie — généralement via un destructeur.
4. **Associe chaque `new` à un `delete`, chaque `new[]` à
   `delete[]`.** Sans exception.
5. **Destructeur virtuel quand on supprime via un pointeur de base.**
   Toujours.
6. **Garde contre l'auto-affectation dans `operator=`.** Même quand ça semble
   du théâtre.
7. **Supprime l'ancien avant d'affecter le nouveau** dans `operator=`, sinon tu
   fuis.
8. **Valgrind avant chaque push.** Zéro fuite est une barrière stricte, pas
   un bonus.

---

## Voir aussi

- [`REFERENCE.md`](REFERENCE.md) — les références n'allouent pas mais
  ont une sémantique proche de la propriété.
- [`ORTHODOX_CANONICAL_FORM.md`](../oop/ORTHODOX_CANONICAL_FORM.md)
  — l'OCF est la machinerie RAII des classes qui possèdent des ressources.
- [`POLYMORPHISM.md`](../oop/POLYMORPHISM.md) — destructeur virtuel,
  découpage d'objet (slicing).
- [`CASTS.md`](../../lexique/CASTS.md) — caster des pointeurs vers le tas.
