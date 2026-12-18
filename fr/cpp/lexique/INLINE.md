# `inline` — un indice, une promesse à l'éditeur de liens, et une astuce pour les headers

> 🇬🇧 [English version](../../../en/cpp/lexique/INLINE.md)

> **En bref.** À l'origine, un *indice* pour insérer en ligne un appel de fonction. Dans les compilateurs modernes, l'indice d'insertion est surtout ignoré — mais l'**effet sur l'édition de liens** (autoriser la même fonction à apparaître dans plusieurs unités de traduction sans erreur « multiple definition ») est bien réel et porte toute la structure.

Voir aussi : [`STATIC.md`](STATIC.md) · [`MAKEFILE_CPP.md`](../notions/tooling/MAKEFILE_CPP.md) · [`LIBRARIES.md`](../notions/tooling/LIBRARIES.md)

---

## 1. Deux rôles emballés dans un seul mot-clé

```cpp
inline int square(int x) { return x * x; }
```

Cette déclaration fait deux choses :

1. **Suggère** au compilateur : *« envisage d'insérer en ligne les appels à cette fonction — substitue le corps au site d'appel au lieu de générer une instruction `call` »*.
2. **Dit à l'éditeur de liens** : *« cette fonction peut être définie dans plusieurs unités de traduction, mais elles ont toutes le même corps ; prends-en une »*.

L'effet (1) est le plus connu. L'effet (2) est celui qui rend vraiment les headers utilisables.

---

## 2. Qu'est-ce que l'insertion en ligne (effet compilateur) ?

Sans insertion en ligne :

```cpp
int square(int x) { return x * x; }
int main() { return square(7); }
```

```asm
square(int):
    mov eax, edi
    imul eax, edi
    ret
main:
    mov edi, 7
    call square(int)
    ret
```

Avec insertion en ligne (le compilateur décide d'insérer) :

```asm
main:
    mov eax, 49        ; constant-folded after inlining
    ret
```

L'appel de fonction disparaît entièrement. Le corps est *substitué* au site d'appel, puis l'optimiseur peut aller plus loin dans le pliage de constantes.

```
   without inlining            with inlining
   ────────────────            ─────────────
   main → call square          main { x*x }   ← copied in
                                                 then folded to 49
```

### Quand est-ce rentable ?

- Les fonctions minuscules (une ou deux opérations) — le coût de l'appel peut écraser le travail.
- Les fonctions dont le corps débloque d'autres optimisations (pliage de constantes, suppression de branches mortes).
- Les boucles critiques où chaque cycle compte.

### Quand est-ce que ça fait mal ?

- De grosses fonctions copiées à de nombreux sites d'appel → **gonflement du code** → pression sur le cache d'instructions → peut être *plus lent*.
- Les fonctions récursives que l'insertion ne réduit pas.

### Ce que font les compilateurs modernes

Les compilateurs en `-O2` (g++, clang) prennent leurs **propres** décisions d'insertion selon des heuristiques (taille de la fonction, nombre de sites d'appel, données de profilage). Ton mot-clé `inline` est en général une *suggestion qu'ils peuvent ignorer*. Inversement, ils insèrent des fonctions non `inline` dès que c'est rentable.

On peut aussi utiliser `__attribute__((always_inline))` (gcc/clang) et `__forceinline` (MSVC) pour exiger l'insertion — mais ce n'est pas standard.

---

## 3. L'effet sur l'édition de liens — pourquoi les headers ne cassent pas

Voici un problème en C : si tu mets une fonction non triviale dans un header,

```c
// utils.h
int square(int x) { return x * x; }
```

chaque fichier `.c` qui inclut le header reçoit sa propre copie de `square` dans son `.o`. En lier deux ensemble échoue :

```
multiple definition of `square'
```

En C, la règle est **une seule définition** dans tout le programme — la **règle de définition unique (ODR)**.

Le C++ assouplit ça : une fonction `inline` peut avoir **plusieurs définitions identiques** réparties entre unités de traduction. L'éditeur de liens en garde une et jette les autres. C'est ce qui fait marcher les headers avec des corps non triviaux.

```cpp
// utils.hpp
inline int square(int x) { return x * x; }   // can be included anywhere
```

```
   utils.hpp included in:
   ┌──────────┐  ┌──────────┐  ┌──────────┐
   │   a.cpp  │  │   b.cpp  │  │   c.cpp  │
   └────┬─────┘  └────┬─────┘  └────┬─────┘
        │             │             │
        ▼             ▼             ▼
       a.o           b.o           c.o
       has          has           has
       square()     square()      square()
        │             │             │
        └─────── linker ────────────┘
                   │
                   ▼
              one square()
              in the binary
```

Sans `inline`, l'éditeur de liens refuserait.

### `inline` implicite — fonctions membres définies dans le corps de la classe

```cpp
// MyClass.hpp
class MyClass {
public:
    int value() const { return _value; }   // body in class body → IMPLICITLY inline
private:
    int _value;
};
```

Toute fonction membre dont le corps se trouve dans la définition de la classe est implicitement `inline`. C'est pourquoi les définitions de classes dans les headers ne cassent pas l'édition de liens même quand elles contiennent des corps de fonctions.

Pareil pour :
- Les fonctions membres définies dans la classe.
- Les templates de fonctions (les templates sont quasi-inline du point de vue de l'ODR).

### `inline` implicite — les fonctions `constexpr` (C++11+, pas dans le C++98 de 42)

En C++11, une fonction `constexpr` est implicitement inline. Sans objet pour les modules 42, mais bon à savoir.

---

## 4. Le schéma de la norme 42

Déclaration de la classe dans le `.hpp`, définitions dans le `.cpp` — c'est ce que veut la norme 42 :

```cpp
// MyClass.hpp
class MyClass {
public:
    int value() const;   // declaration only
};
```

```cpp
// MyClass.cpp
int MyClass::value() const { return _value; }   // out-of-line definition
```

Les définitions hors de la classe ne sont **pas** implicitement inline. Ce n'est pas grave — elles vivent dans exactement un `.cpp`, donc l'ODR est respectée.

Si tu veux insérer en ligne un petit accesseur :

```cpp
// MyClass.hpp
class MyClass {
public:
    int value() const;
private:
    int _value;
};

inline int MyClass::value() const { return _value; }   // out-of-class but in the header
```

Ça marche grâce à l'effet sur l'édition de liens : le header peut être inclus par de nombreux `.cpp`, et `inline` rend la duplication légale.

---

## 5. Vue matérielle — le coût d'appel que tu essaies d'éviter

Un appel de fonction non inséré sur x86_64 (ABI System V) :

```
caller:                        callee:
   push args  to stack/regs       prologue: push rbp; mov rbp,rsp; sub rsp, N
   call    foo                    body: do work
                                  epilogue: leave; ret
   continue
```

Coûts :
- Empiler les arguments / remplir les registres
- L'instruction `call` (empile l'adresse de retour, saute)
- Le prologue de la fonction (mise en place du cadre)
- L'épilogue de la fonction (démontage du cadre)
- `ret` (dépile l'adresse de retour, revient)
- Perturbation du prédicteur de branchement + du pipeline
- Éventuelle sauvegarde des registres à la charge de l'appelant

Pour une fonction aussi petite que `int square(int x) { return x*x; }`, ce surcoût peut être **plus grand que le travail**. L'insertion en ligne économise tout ça.

```
                  call  cost ≈ 2–10 cycles + register spills
                  body  cost ≈ 1 cycle  (imul)

     before inline:  10+ cycles
     after inline:   1   cycle  (often constant-folded to 0 cycles)
```

---

## 6. Quand l'insertion se retourne contre toi — le gonflement du code

```
   square(7)   square(8)   square(9)   ...   square(99)
   inlined    inlined     inlined            inlined

   if each inlined body is 30 bytes:
   100 × 30 = 3 KB of duplicated code
```

Si ces sites d'appel sont répartis dans plusieurs boucles, les corps dupliqués chassent **d'autre** code du cache d'instructions L1. Un seul `call square` partagé serait bien plus petit.

Les compilateurs le savent et reculent quand les corps sont gros ou les sites d'appel nombreux. Ton mot-clé `inline` ne passe généralement pas outre leur jugement.

---

## 7. Astuces et techniques

### 7.1 Ne mets pas `inline` partout

Ce n'est pas un gain gratuit. Le compilateur insère souvent sans toi, et en mettre partout signale « je ne sais pas ce que je fais ».

### 7.2 `inline` ne veut PAS dire « rapide »

Le mot-clé concerne l'ODR + un indice, pas la performance. Mesure avant d'optimiser.

### 7.3 Le schéma de la bibliothèque « header-only »

Si tu veux une bibliothèque en un seul header (un `.hpp`, pas de `.cpp`), chaque fonction libre doit être `inline` (ou un template, implicitement inline du point de vue de l'ODR) :

```cpp
// my_header.hpp
inline int helper(int x) { return x * 2; }

template <typename T>
T add(T a, T b) { return a + b; }   // templates: ODR-safe in headers
```

### 7.4 Static + inline — des outils différents

```cpp
// in a header
static int helper(int x) { return x * 2; }
```

vs

```cpp
inline int helper(int x) { return x * 2; }
```

- `static` → chaque `.cpp` reçoit sa **propre** copie à liaison interne (des adresses différentes pour `&helper` selon l'UT !).
- `inline` → tous les `.cpp` partagent **un seul** symbole après l'édition de liens (même adresse partout).

Dans un header, c'est presque toujours `inline` que tu veux.

### 7.5 Les fonctions récursives

```cpp
inline int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
```

Les fonctions récursives peuvent être marquées `inline` (c'est un indice), mais le compilateur ne peut insérer qu'une profondeur finie. Avec `-O2 -fno-inline-functions` ou simplement ses heuristiques, il émet généralement un vrai appel après un ou deux déroulements.

### 7.6 Regarde ce qu'a fait le compilateur

```bash
$ g++ -O2 -S -o - file.cpp | less
```

Cherche `call square` — s'il a disparu, la fonction a été insérée. S'il est là, non.

Utile aussi : [godbolt.org](https://godbolt.org/) te montre l'assembleur de n'importe quel extrait avec n'importe quel flag de compilation.

### 7.7 `inline` et les fonctions virtuelles

Une fonction membre `virtual` peut être marquée `inline`. Le compilateur ne peut insérer des appels virtuels que quand il **connaît statiquement** le type dynamique — ce qui est rare. Ne compte pas sur l'insertion d'un aiguillage virtuel.

---

## 8. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `multiple definition of 'foo'` (éditeur de liens) | Fonction avec corps dans un header, non marquée `inline` | Ajoute `inline`, ou déplace le corps dans un `.cpp` |
| Compilation lente / binaire énorme | `inline` lourd partout | Déplace dans un `.cpp` les corps des fonctions non triviales |
| Pas d'insertion en `-O0` | Optimiseur désactivé | Utilise `-O2` ; ou `__attribute__((always_inline))` pour forcer l'insertion |

---

## 9. Résumé visuel

```
                ┌────────────────────────────────┐
                │     keyword: inline            │
                └─────────────┬──────────────────┘
                              │
              ┌───────────────┴────────────────┐
              ▼                                ▼
        compiler hint                    linker permission
        ─────────────                    ─────────────────
        "consider                        "this function
         substituting                    may have multiple
         the body at                     identical definitions
         call sites"                     across TUs"
              │                                │
        modern compilers                 lets you put non-trivial
        decide on their own.             function bodies in headers.
        the keyword is mostly            REQUIRED for free functions
        decorative for inlining.         in header-only libraries.
              │                                │
              └────────── one keyword ─────────┘

   implicit inline:
     • member functions defined in the class body
     • function templates
     • C++11+ constexpr functions
```

---

## 10. Entraînement

1. Pourquoi mettre dans un header une fonction libre non template avec un corps échoue-t-il à l'édition de liens ? *(ODR — chaque UT qui l'inclut définit sa propre copie. `inline` permet à l'éditeur de liens de dédoublonner.)*
2. Les fonctions membres définies dans le corps de la classe sont-elles inline ? *(Oui — implicitement.)*
3. `inline` rendra-t-il mon code plus rapide ? *(Peut-être — mais l'optimiseur décide généralement sans toi. Mesure, ne devine pas.)*
4. Pourquoi les templates sont-ils « sûrs vis-à-vis de l'ODR » dans les headers ? *(Les templates ont des règles de liaison implicites proches d'`inline` ; les instanciations identiques sont fusionnées.)*
