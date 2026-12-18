# `extern` — « défini ailleurs »

> 🇬🇧 [English version](../../../en/cpp/lexique/EXTERN.md)

> **En bref.** `extern` déclare un nom à liaison externe mais **n'alloue pas de stockage** dans cette unité de traduction. Il promet que l'éditeur de liens trouvera la définition dans un autre `.cpp` (ou une autre bibliothèque).

Voir aussi : [`STATIC.md`](STATIC.md) · [`LIBRARIES.md`](../notions/tooling/LIBRARIES.md) · [`INLINE.md`](INLINE.md)

---

## 1. Le problème que résout `extern`

Deux fichiers `.cpp` veulent partager une variable globale.

```cpp
// counter.cpp
int total = 0;
```

```cpp
// main.cpp
total++;            // ERROR — main.cpp doesn't know `total` exists
```

Le compilateur compile chaque `.cpp` indépendamment. En compilant `main.cpp`, il n'a jamais entendu parler de `total`. Il te faut une déclaration :

```cpp
// main.cpp
extern int total;   // declaration only — no storage allocated here
total++;            // compiles. Linker resolves to the definition in counter.cpp.
```

C'est exactement le même modèle que pour les fonctions :

```cpp
extern void log(const char *);   // declaration; defined elsewhere
```

Pour les fonctions, `extern` est le défaut — une déclaration de fonction sans corps a automatiquement une liaison externe. Pour les variables, tu écris `extern` explicitement.

---

## 2. Déclaration vs définition

```
┌─────────────────────────────────────────────────────────────────┐
│  declaration                  │  definition                      │
│  "this name exists, here's    │  "allocate storage / generate    │
│   its type"                   │   code for this name"            │
├───────────────────────────────┼──────────────────────────────────┤
│  extern int x;                │  int x;                          │
│  void f();                    │  void f() { … }                  │
│  class C;                     │  class C { … };                  │
└───────────────────────────────┴──────────────────────────────────┘
```

La **règle de définition unique (ODR)** dit que chaque nom a **au plus une** définition dans tout le programme. Tu peux avoir autant de déclarations que tu veux.

Schéma pour une globale partagée :

```
   header  shared.hpp:    extern int total;     ← declaration
   source  shared.cpp:    int total = 0;        ← THE definition
   source  main.cpp:      #include "shared.hpp"
                          total++;
   source  log.cpp:       #include "shared.hpp"
                          log(total);
```

Trois UT voient la déclaration ; une seule fournit le stockage.

---

## 3. Vue de l'éditeur de liens

```
   compile phase (each .cpp independent):
   ┌─────────────────────────────────────────────────────────┐
   │ main.cpp     │ compiler sees:                          │
   │              │   extern int total;                      │
   │              │   …uses total…                           │
   │              │ ← emits in main.o:                       │
   │              │     UNDEFINED reference to "total"       │
   ├──────────────┼──────────────────────────────────────────┤
   │ counter.cpp  │ compiler sees:                          │
   │              │   int total = 0;                         │
   │              │ ← emits in counter.o:                    │
   │              │     DEFINED symbol "total" in .data      │
   └─────────────────────────────────────────────────────────┘

   link phase:
   ┌─────────────────────────────────────────────────────────┐
   │ linker resolves UNDEFINED total in main.o               │
   │ to the DEFINED total in counter.o.                      │
   │ Both .o files now point at the same .data slot.         │
   └─────────────────────────────────────────────────────────┘
```

À inspecter avec `nm` :

```bash
$ nm main.o
                 U total           ← U = undefined; needs linker resolution
$ nm counter.o
000000000000000c D total           ← D = defined data symbol

$ nm program
000000000201020 D total           ← linked binary: one symbol
```

---

## 4. Les variantes

### 4.1 `extern int x;` simple — déclaration

Dit au compilateur que le nom existe, est de type `int` et a une liaison externe. Aucun stockage alloué ; l'éditeur de liens doit trouver une définition.

### 4.2 `extern int x = 5;` — définition (rare, généralement une erreur)

Si tu fournis un initialiseur, `extern` est **silencieusement ignoré**. Ça devient une **définition**. Ne fais pas ça dans des headers — chaque UT qui l'inclut définit alors `x` et l'éditeur de liens explose.

### 4.3 `extern "C"` — liaison C

Dit au compilateur de ne pas **décorer** le symbole de ce nom. Sert à dialoguer avec les bibliothèques C :

```cpp
extern "C" {
    void c_function(int);
    int  c_global;
}
```

#### Qu'est-ce que la décoration de noms ?

Le C++ supporte la surcharge. Deux fonctions peuvent partager un nom dans le source tant que leurs signatures diffèrent. L'éditeur de liens, lui, voit des *symboles*, pas des signatures. Le compilateur **décore** donc le nom du source en un symbole unique qui encode la signature :

```
   void f(int)        →    _Z1fi          (Itanium ABI; varies by compiler)
   void f(double)     →    _Z1fd
   void f(int, int)   →    _Z1fii
```

```
$ nm prog | grep ' f'
0000000000401120 T _Z1fi
0000000000401140 T _Z1fd
```

Le C ne fait rien de tel — `void f(int)` est juste `f`. Appeler une fonction C depuis du C++ exige donc de couper la décoration :

```cpp
extern "C" int strcmp(const char *, const char *);   // C symbol: strcmp
```

C'est pourquoi les headers C utilisés en C++ s'enveloppent eux-mêmes ainsi :

```c
#ifdef __cplusplus
extern "C" {
#endif

void mylib_init(void);
int  mylib_sum(int, int);

#ifdef __cplusplus
}
#endif
```

#### `extern "C"` et la surcharge

Dans un `extern "C"`, **tu ne peux pas surcharger** — il n'y a pas de signature dans le symbole pour faire la différence. Le compilateur rejettera :

```cpp
extern "C" {
    void f(int);
    void f(double);   // ERROR — duplicate symbol after un-mangling
}
```

#### `extern "C"` et les pointeurs de fonction

Le *type* d'un pointeur de fonction inclut sa liaison de langage :

```cpp
extern "C" int qsort_cmp(const void*, const void*);    // C linkage
int (*p)(const void*, const void*) = qsort_cmp;        // technically a type mismatch on
                                                        // strict compilers
```

En pratique la plupart des compilateurs acceptent la conversion, mais le standard traite les types de fonction `extern "C"` et `extern "C++"` comme distincts.

---

## 5. `extern` pour les templates (C++11+ uniquement)

```cpp
extern template class std::vector<int>;   // C++11 — don't instantiate here
```

Dit au compilateur de ne pas instancier le template dans cette UT ; la définition sera trouvée à l'édition de liens. Réduit le temps de compilation et la taille du binaire. **Indisponible en C++98** — à ignorer pour 42.

---

## 6. `extern` et `static` — des opposés

```cpp
static int x;        // INTERNAL linkage — local to this TU
extern int y;        // EXTERNAL linkage — visible to other TUs
int       z;         // also external linkage at file scope (but a definition here)
```

| Modificateur | Liaison | Stockage |
|---|---|---|
| `static` (niveau fichier) | interne | défini ici, invisible de l'extérieur |
| `extern` (sans init) | externe | déclaré ici, défini ailleurs |
| `extern` (avec init) | externe | défini ici (l'initialiseur l'emporte) |
| aucun | externe | défini ici |

---

## 7. Schémas courants

### 7.1 Partager une globale entre UT

```cpp
// app_state.hpp
#ifndef APP_STATE_HPP
# define APP_STATE_HPP

extern bool g_debug;        // declaration

#endif
```

```cpp
// app_state.cpp
#include "app_state.hpp"

bool g_debug = false;       // definition — exactly one
```

### 7.2 Appeler une bibliothèque C depuis du C++

```cpp
// my_glue.cpp
extern "C" {
    #include <unistd.h>
    #include <fcntl.h>
}

int x = open("file", O_RDONLY);
```

La plupart des headers standard C modernes s'enveloppent déjà dans `extern "C"`, donc tu n'en as pas besoin pour `<cstdio>`, `<cstring>`, etc.

### 7.3 Évite `extern` pour les constantes — préfère `static const` dans un header

```cpp
// avoid:
// header.hpp:  extern const int MAX;
// source.cpp:  const int MAX = 1024;

// prefer:
// header.hpp:
class Config {
public:
    static const int MAX = 1024;   // can be used as a constant expression
};
```

---

## 8. Astuces et techniques

### 8.1 La valeur d'une variable `extern` est inconnue à la compilation

```cpp
extern int N;
int arr[N];     // ERROR — N is not a constant expression
```

Si tu veux une constante pour une taille de tableau, utilise `enum { N = 10 };` ou `static const int N = 10;` (dans la classe).

### 8.2 `extern` ne s'échappe pas du namespace

```cpp
namespace ft {
    extern int counter;   // ft::counter
}

int counter;              // global counter — different symbol
```

### 8.3 Redéclarer ne pose pas de problème

```cpp
extern int x;
extern int x;             // OK — multiple declarations allowed
extern int x;
int x = 0;                // and one definition
```

### 8.4 Si tu oublies de définir un `extern`, l'éditeur de liens te le dit

```
undefined reference to `total'
```

Différent d'une erreur de compilation — les déclarations `extern` compilent toujours.

### 8.5 N'utilise pas `extern` pour « exposer » un état privé

Si tu veux une globale, demande-toi si ça devrait vraiment être un singleton, un membre de classe, ou juste un paramètre. Les globales `extern` sont un risque de maintenance ; privilégie l'encapsulation.

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `undefined reference to 'foo'` (éditeur de liens) | Déclaration `extern` sans définition correspondante | Ajoute `int foo;` dans un `.cpp`, ou lie la bibliothèque qui le définit |
| `multiple definition of 'foo'` (éditeur de liens) | Deux `.cpp` font chacun `int foo = 0;` | Mets `extern int foo;` dans l'un, garde une seule définition |
| `'extern' applied to function definition` | `extern void f() { ... }` | Retire `extern` des définitions (c'est le défaut pour les fonctions) |
| `cannot convert C function to C++` | Liaison de langage incompatible sur un pointeur de fonction | Mets les deux côtés d'accord (`extern "C"` ou rien) |

---

## 10. Résumé visuel

```
            ┌──────────────────────────────────────┐
            │           extern keyword             │
            └────────────────┬─────────────────────┘
                             │
       ┌─────────────────────┼─────────────────────┐
       ▼                     ▼                     ▼
  extern T x;          extern "C" {…}         extern template …
  ───────────          ──────────────         ─────────────────
  declaration only,    suppresses C++ name    suppress instantiation
  definition lives     mangling: lets you     in this TU (C++11+,
  in another TU.       call/expose C ABIs.    not in 42 C++98).
                       no overloading
                       allowed inside.
```

---

## 11. Entraînement

1. Pourquoi `extern int x = 5;` définit-il au lieu de déclarer ? *(L'initialiseur en fait une définition ; `extern` est silencieusement ignoré.)*
2. Pourquoi une fonction C appelée depuis du C++ doit-elle être enveloppée dans `extern "C"` ? *(Les symboles C ne sont pas décorés ; sans `extern "C"`, le compilateur C++ décorerait l'appel, et l'éditeur de liens ne trouverait pas le symbole C.)*
3. Quelle différence entre `static` et `extern` au niveau fichier ? *(Liaison interne vs externe. Static = privé à l'UT ; extern = visible par l'éditeur de liens.)*
4. Peux-tu marquer une fonction `extern "C"` ET la surcharger ? *(Non — le symbole C non décoré ne peut pas distinguer les surcharges.)*
