# `static` — un mot-clé, trois métiers différents

> 🇬🇧 [English version](../../../en/cpp/lexique/STATIC.md)

> **En bref.** `static` fait **trois choses sans rapport** selon l'endroit où tu le places. Liaison interne en portée fichier ; stockage persistant en portée fonction ; membre partagé par toute la classe en portée classe. Ils partagent un nom et presque rien d'autre.

Voir aussi : [`CONST.md`](CONST.md) · [`EXTERN.md`](EXTERN.md) · [`BASICS.md`](../notions/fundamentals/BASICS.md#11.%20Les%20membres%20static) · [`MEMORY.md`](../notions/fundamentals/MEMORY.md)

---

## 1. Les trois sens en un coup d'œil

```
┌────────────────────────────────────────────────────────────────────┐
│ where you put it          │ what it means                          │
├───────────────────────────┼────────────────────────────────────────┤
│ file scope (.cpp)         │ internal linkage — symbol stays in     │
│ static int counter;       │ this translation unit only             │
├───────────────────────────┼────────────────────────────────────────┤
│ inside a function         │ static storage — variable lives for    │
│ void f() { static int n;} │ entire program lifetime, init once     │
├───────────────────────────┼────────────────────────────────────────┤
│ inside a class            │ class-wide member — one copy shared    │
│ static int count;         │ by all instances; called via Class::   │
└───────────────────────────────────────────────────────────────────┘
```

Ce sont trois fonctionnalités du langage complètement différentes qui se trouvent utiliser le même mot-clé. Ne les confonds pas.

---

## 2. `static` en portée fichier — liaison interne

```cpp
// utils.cpp
static int helper(int x) { return x * 2; }   // not visible from other .cpp files
```

La fonction (ou variable) n'est **pas exportée** vers l'éditeur de liens. Deux fichiers `.cpp` peuvent chacun définir leur propre `static int helper(...)` sans collision.

### Vue matérielle/éditeur de liens

```
            translation unit       object file        executable
            (one .cpp + headers)  (.o file)           (linked binary)
                  │                  │                   │
non-static fn ────┼─► global symbol ─┼─► visible ───────┼─► one symbol
                  │                  │   to linker       │   for the whole program
                  │                  │                   │
    static fn ────┼─► local symbol  ─┼─► not exported    │  no risk of collision
                  │                  │                   │
```

Inspecte-le avec `nm` :
```
$ nm utils.o
0000000000000000 T extern_helper       ← T = global text symbol
0000000000000010 t static_helper       ← t = local (lowercase) text symbol
```

### Pourquoi l'utiliser

- **Évite les collisions de noms** entre unités de traduction.
- **Dit à l'optimiseur** que la fonction ne peut pas être appelée depuis l'extérieur de ce fichier → elle peut être insérée en ligne plus agressivement, et éliminée plus facilement si elle est morte.
- **Documente l'intention** — « c'est interne ».

### L'alternative moderne — les namespaces anonymes

```cpp
namespace {
    int helper(int x) { return x * 2; }   // also internal-linkage
    int counter = 0;
}
```

`static` en portée fichier est l'approche à la C ; les namespaces anonymes sont la façon C++. Les deux sont acceptés par la norme 42. Les namespaces anonymes marchent aussi pour les types (tu ne peux pas mettre `static` sur une classe).

---

## 3. `static` dans une fonction — la locale persistante

```cpp
int next_id() {
    static int counter = 0;   // initialized once, on first call
    return ++counter;
}

next_id();   // 1
next_id();   // 2
next_id();   // 3 — counter survived between calls
```

La variable est **construite une fois** (à la première entrée) et **détruite à la fin du programme**.

### Où vit-elle ?

Pas sur la pile. Elle vit dans le **segment de données** (initialisée) ou le **BSS** (initialisée à zéro), exactement comme une globale — mais son **nom** n'est visible que dans la fonction.

```
function call frames                   static storage (program lifetime)
┌────────────────┐ stack pointer       ┌───────────────────────────────┐
│  next_id() #3  │ ─── reads/writes ──►│    counter = 3                │
└────────────────┘                     └───────────────────────────────┘
       │
   pop on return
       ▼
┌────────────────┐
│  caller frame  │
└────────────────┘
```

### L'initialisation est « magique »

La première fois que la fonction est appelée, le compilateur exécute l'initialiseur. Pour éviter de l'exécuter deux fois (en multithread, à chaque entrée, etc.), le compilateur émet un drapeau caché et, en C++11+, une garde à usage unique thread-safe.

En C++98, l'initialisation n'était **pas thread-safe** par défaut. Si ta locale `static` est un objet complexe, deux threads peuvent tomber sur le constructeur en même temps. (Pour les modules CPP de 42, monothreads, ça n'a pas d'importance, mais retiens-le.)

```cpp
void log() {
    static std::ofstream f("trace.log");   // opened once, on first call
    f << "called\n";
}                                          // f closed at program exit
```

### Astuce — le singleton de Meyers

Le singleton le plus propre en C++ :

```cpp
class Logger {
public:
    static Logger& instance() {
        static Logger inst;   // constructed on first call, destroyed at exit
        return inst;
    }
private:
    Logger() {}
    Logger(const Logger&);                 // disabled
    Logger& operator=(const Logger&);      // disabled
};
```

Pas de `new`, pas de `delete`, pas de fuite. La construction est paresseuse.

---

## 4. `static` dans une classe — le membre partagé par toute la classe

```cpp
class PhoneBook {
    static int _count;        // declaration: shared by all instances
public:
    PhoneBook()  { ++_count; }
    ~PhoneBook() { --_count; }
    static int getCount() { return _count; }
};

int PhoneBook::_count = 0;    // DEFINITION — must live in exactly one .cpp
```

Deux parties :
1. **Déclaration** dans la classe. Dit au compilateur que le membre existe.
2. **Définition** dans un `.cpp`. Réserve le stockage. **L'oublier est l'erreur d'édition de liens n° 1** — `undefined reference to PhoneBook::_count`.

### Disposition en mémoire

```
PhoneBook a, b, c;

stack                              static (.data)
┌─────────────┐                    ┌──────────────────┐
│      a      │                    │                  │
│  (no _count │ ─────┐              │  PhoneBook::    │
│   inside!)  │      │              │     _count = 3  │
├─────────────┤      ├─────────────►│                  │
│      b      │      │              └──────────────────┘
├─────────────┤      │              ▲
│      c      │ ─────┘              │
└─────────────┘                     all three instances
                                    share this single int
```

`sizeof(PhoneBook)` n'inclut **pas** `_count`. Ce sont les membres non statiques qui constituent l'empreinte par instance.

### Fonctions membres statiques

```cpp
static int getCount();   // no 'this' pointer
```

Différences avec une fonction membre non statique :
- **Pas de paramètre `this` implicite.** La fonction ne sait pas quelle instance l'a appelée.
- **Ne peut pas accéder aux membres non statiques** (il leur faudrait un `this`).
- **Ne peut pas être `const`** — il n'y a pas d'instance dont garantir la constance.
- **Ne peut pas être `virtual`** — il n'y a pas d'instance sur laquelle aiguiller.
- **S'appelle `Class::fn()`** — même si `obj.fn()` compile aussi, par compatibilité syntaxique.

### Les membres `static const` entiers — le cas particulier

```cpp
class Buffer {
    static const int CAPACITY = 1024;   // declaration AND in-class initializer
public:
    char data[CAPACITY];                // can use it as a constant expression
};
```

Pour les types **entiers ou énumérés** déclarés `static const`, le C++98 te laisse mettre l'initialiseur directement dans le corps de la classe. Tu n'as généralement pas besoin d'une définition séparée dans un `.cpp`, sauf si tu prends l'adresse (`&CAPACITY`).

Pour les types non entiers (par ex. `static const std::string`), il te faut toujours une définition dans un `.cpp`.

---

## 5. Ce que `static` ne veut PAS dire

Les gens qui viennent du C/Java font ces erreurs :

- ❌ `static` ne veut pas dire « constant ». Utilise [`const`](CONST.md) pour ça.
- ❌ `static` ne veut pas dire « privé ». Utilise les spécificateurs d'accès ([PUBLIC/PRIVATE/PROTECTED](PUBLIC_PRIVATE_PROTECTED.md)).
- ❌ Un membre `static` n'est pas « global ». Sa portée est la classe.
- ❌ Une locale `static` n'est pas « sans surcoût ». L'initialisation au premier appel implique une vérification de garde cachée (petite mais réelle).
- ❌ `static` dans un header en portée fichier donne **à chaque .cpp qui l'inclut sa propre copie** — généralement faux. Utilise `inline` (C++17) ou `extern` + une seule définition.

---

## 6. Résumé des durées de stockage

```
┌──────────────────┬────────────────────┬──────────────────────────┐
│ duration         │ when does it exist │ examples                 │
├──────────────────┼────────────────────┼──────────────────────────┤
│ static           │ entire program     │ globals, static locals,  │
│                  │                    │ static class members     │
├──────────────────┼────────────────────┼──────────────────────────┤
│ automatic        │ scope of the block │ ordinary locals          │
├──────────────────┼────────────────────┼──────────────────────────┤
│ dynamic          │ new → delete       │ heap-allocated objects   │
├──────────────────┼────────────────────┼──────────────────────────┤
│ thread (C++11+)  │ thread lifetime    │ thread_local x;          │
└──────────────────┴────────────────────┴──────────────────────────┘
```

Le mot-clé `static` concerne la **première ligne**.

---

## 7. Le fiasco de l'ordre d'initialisation statique

Quand tu as deux objets `static` de portée fichier (ou globaux non `static`) dans des unités de traduction différentes qui dépendent l'un de l'autre :

```cpp
// a.cpp
extern Foo foo;
Bar bar = makeBar(foo);   // depends on foo being constructed

// b.cpp
Foo foo;
```

L'ordre entre unités de traduction n'est **pas spécifié**. `bar` peut être initialisé avant que `foo` soit construit → comportement indéfini.

**Correction — l'idiome « construire au premier usage » :**

```cpp
// a.cpp
Bar& bar() {
    static Bar instance = makeBar(foo());   // built on first call
    return instance;
}

// b.cpp
Foo& foo() {
    static Foo instance;
    return instance;
}
```

Ça marche parce que **l'ordre d'initialisation des locales statiques est bien défini** — le premier appel gagne.

---

## 8. Astuces et techniques

### 8.1 Initialisation par défaut à coût nul

Les variables `static` (et globales) sont **initialisées à zéro** avant que le moindre code utilisateur s'exécute :

```cpp
static int n;             // n is 0 — guaranteed
static int *p;            // p is NULL — guaranteed
static std::string s;     // s is "" — default-constructed
```

À l'inverse, `int n;` dans une fonction contient des déchets non initialisés.

### 8.2 `static` pour les constantes privées à un module

```cpp
// parser.cpp
static const int MAX_TOKENS = 4096;     // visible only here
```

Pas de pollution des headers ; pas de symbole exporté.

### 8.3 `static_cast` n'a rien à voir

`static_cast<T>(x)` réutilise le mot-clé pour une autre fonctionnalité — le cast à la compilation. Voir [`CASTS.md`](CASTS.md). Ne les confonds pas.

### 8.4 Déboguer avec un compteur

Un test de cycle de vie courant pour la forme canonique :

```cpp
class Tracer {
    static int _alive;
public:
    Tracer()  { ++_alive; }
    Tracer(const Tracer&)  { ++_alive; }
    ~Tracer() { --_alive; }
    static int alive() { return _alive; }
};
int Tracer::_alive = 0;
```

Si `Tracer::alive() != 0` à la fin du programme, tu as une fuite.

### 8.5 Ne renvoie pas une référence vers une locale statique qui dépend des paramètres

```cpp
const std::string& bad(int n) {
    static std::string s;
    s = std::to_string(n);   // overwrites every call!
    return s;                // caller holds a reference that mutates from under them
}
```

### 8.6 `static` dans les headers — le piège

```cpp
// utils.hpp
static int counter = 0;     // every .cpp that includes this gets ITS OWN counter
```

Presque certainement pas ce que tu veux. Utilise `extern int counter;` dans le header et `int counter = 0;` dans exactement un `.cpp`. Ou enveloppe-le dans une classe avec un membre `static` (la règle de la définition unique tient alors toujours).

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `undefined reference to ClassName::member` (éditeur de liens) | Définition dans le `.cpp` d'un membre de classe statique oubliée | Ajoute `int ClassName::member = 0;` dans un `.cpp` |
| `cannot declare member function 'X::f' to have static linkage` | `static` utilisé sur la définition d'une fonction membre hors de la classe | Retire `static` de la définition hors classe ; garde-le dans la déclaration |
| `'this' is unavailable for static member functions` | Utilisation de `this` dans une fonction membre statique | Ne le fais pas — passe l'objet explicitement |
| `multiple definition of 'foo'` (éditeur de liens) | `int foo;` (ni `static`, ni `extern`) dans un header → dupliqué dans chaque UT | Déplace-le dans un seul `.cpp` |

---

## 10. Résumé visuel

```
                  ┌──────────────────────────┐
                  │      keyword: static     │
                  └────────────┬─────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        ▼                      ▼                      ▼
  at file scope          inside a function       inside a class
  ───────────            ──────────────────      ──────────────
  internal linkage       static storage          one copy shared
  (not exported)         (lives forever,         by all instances
                          init once)              (Class::member)

  use for:               use for:                 use for:
  - .cpp helpers         - call counters          - shared state
  - file-private state   - lazy construction      - instance counters
  - Meyers singleton                              - class constants
```

---

## 11. Entraînement

1. Pourquoi mettre `static int n = 0;` dans un header crée-t-il un `n` par fichier source ? *(Chaque UT voit sa propre définition ; `static` lui donne une liaison interne.)*
2. Pourquoi un membre statique a-t-il besoin d'une définition dans un `.cpp` ? *(Le corps de la classe n'est qu'une déclaration ; le stockage doit être alloué exactement une fois.)*
3. Pourquoi une fonction membre statique ne peut-elle pas être `virtual` ? *(L'aiguillage virtuel a besoin de `this` ; les fonctions membres statiques n'en ont pas.)*
4. Qu'est-ce qui ne va pas avec `static T& bad() { static T t = makeT(); return t; }` si `makeT()` utilise elle-même une autre fonction qui renvoie une locale statique ? *(Rien ! C'est l'idiome « construire au premier usage » — il résout le fiasco de l'ordre d'initialisation statique.)*
