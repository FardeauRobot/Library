# `enum` — un ensemble de constantes entières nommées

> 🇬🇧 [English version](../../../en/cpp/lexique/ENUM.md)

> **En bref.** `enum` définit un type dont les valeurs sont des constantes entières nommées. Les enums du C++98 sont des entiers sous le capot — ils se convertissent implicitement depuis/vers `int`, la largeur sous-jacente dépend de l'implémentation, et les noms vivent dans la portée englobante (pas dans l'enum). Le C++11 a ajouté `enum class` pour un typage plus strict.

Voir aussi : [`STATIC.md`](STATIC.md) · [`CONST.md`](CONST.md)

---

## 1. La forme de base

```cpp
enum Color {
    RED,         // 0
    GREEN,       // 1
    BLUE         // 2
};

Color c = GREEN;
int   x = c;     // implicit conversion to int — c is now 1
```

Chaque nom reçoit la valeur suivante, en partant de 0. Tu peux forcer les valeurs :

```cpp
enum HttpStatus {
    OK            = 200,
    NOT_FOUND     = 404,
    SERVER_ERROR  = 500
};

enum Mixed {
    A,           // 0
    B = 5,
    C,           // 6 — continues from B
    D = 5,       // legal — duplicates allowed
    E            // 6
};
```

---

## 2. Le piège de l'int implicite (C++98)

```cpp
enum State { IDLE, RUNNING, DONE };

State s = IDLE;
int   n = s;            // OK — implicit State → int
s = 42;                 // ERROR — int → State requires a cast
s = static_cast<State>(42);   // OK, but State has no enumerator with value 42
                              // → s holds an out-of-range value, behavior depends
```

La conversion est implicite dans un seul sens (enum → int). Le retour exige un cast.

Cette conversion implicite vers int est pratique (tu peux utiliser des valeurs d'enum là où des ints sont attendus) et dangereuse (mélanger des enums de types différents compile en silence) :

```cpp
enum Color { RED, GREEN };
enum Fruit { APPLE, BANANA };

Color c = RED;
Fruit f = APPLE;

if (c == f) { … }        // compiles! both convert to int → both are 0 → equal
```

L'`enum class` du C++11 corrige ça ; en C++98, sois prudent.

---

## 3. Les énumérateurs fuient dans la portée englobante

```cpp
enum Direction { NORTH, SOUTH, EAST, WEST };

Direction d = NORTH;     // can use NORTH directly
```

`NORTH`, `SOUTH`, etc. sont visibles **dans la portée qui englobe l'enum** — pas à l'intérieur de `Direction`. Tu n'écris pas `Direction::NORTH`. Ça pollue l'espace de noms :

```cpp
enum Color    { RED, GREEN, BLUE };
enum Severity { GREEN, YELLOW, RED };  // ERROR — RED and GREEN already declared
```

L'`enum class` du C++11 garde les noms dans leur portée (`Color::RED`, `Severity::GREEN`).

En C++98, tu contournes la fuite en :

- Mettant l'enum dans une classe ou un namespace :

```cpp
class Color {
public:
    enum Value { RED, GREEN, BLUE };
};

Color::Value c = Color::RED;
```

---

## 4. Vue matérielle/stockage

Le compilateur choisit un type entier sous-jacent « assez grand pour contenir tous les énumérateurs ». Sur la plupart des compilateurs c'est `int` (4 octets), mais ça peut être plus petit ou plus grand :

```cpp
enum Tiny  { A };                           // could be 1, 2, 4 bytes — impl-defined
enum Big   { LARGE = 0x70000000 };          // needs at least 32-bit
enum Huge  { HUGE  = 0x100000000LL };       // requires 64-bit (impl-specific)
```

```
   memory:
   ┌────┐                                       
   │  1 │  enum Color { RED }; sizeof = ? (often 4)
   └────┘                                       
```

En général tu ne peux pas compter sur `sizeof(enum) == sizeof(int)`, mais en pratique avec g++ c'est le cas.

En C++11 tu peux fixer le type sous-jacent :

```cpp
enum class Severity : char { LOW, MEDIUM, HIGH };   // 1 byte guaranteed
```

Pas en C++98.

---

## 5. Idiome courant à 42 : l'enum comme constantes entières typées

```cpp
class Animal {
public:
    enum Type { CAT, DOG, BIRD, UNKNOWN };

    Animal();
    Animal(Type t);

    Type getType() const;
private:
    Type _type;
};

Animal a(Animal::CAT);
if (a.getType() == Animal::DOG) { … }
```

C'est bien mieux que :

```cpp
class Animal {
public:
    static const int CAT = 0;
    static const int DOG = 1;
    static const int BIRD = 2;
    static const int UNKNOWN = 3;
};
```

— parce que l'enum est au moins *distinguable par son type* d'un int quelconque (même s'il se convertit implicitement).

---

## 6. L'enum comme constante de compilation

```cpp
enum { BUFFER_SIZE = 1024 };          // anonymous enum — just a constant

char buffer[BUFFER_SIZE];              // OK, BUFFER_SIZE is a constant expression
```

C'est une astuce C++98 courante pour déclarer des constantes entières quand un `static const int` dans la classe est maladroit (ça marche, mais avant le C++11 on tombe parfois sur des problèmes si on prend son adresse). L'« enum hack » contourne ça.

```cpp
template <int N>
class Buffer {
    enum { CAPACITY = N * 2 };       // computed compile-time constant
    int data[CAPACITY];
};
```

Utile dans les templates quand tu veux une constante calculée à partir de paramètres de template.

---

## 7. Itérer sur un enum

Il n'y a pas de moyen intégré. Schéma courant :

```cpp
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN, DAY_COUNT };

for (int d = MON; d < DAY_COUNT; ++d) {
    Day day = static_cast<Day>(d);
    // ...
}
```

Le `DAY_COUNT` final est une sentinelle — le nombre de vraies valeurs. Idiome courant pour « rendre cet enum itérable ».

---

## 8. Enum vs `#define` vs `static const`

```cpp
#define MAX 1024                  // textual replacement, not typed, no scope
const int MAX = 1024;             // typed, scoped, has an address
static const int MAX = 1024;      // file-local typed constant
enum { MAX = 1024 };              // compile-time constant, no address
```

Choisis :
- `enum` pour un *ensemble* de constantes liées.
- `static const int` pour une seule constante entière dans une classe (`class C { static const int N = 10; };`).
- `const int` au niveau namespace pour une seule constante typée (avec la bonne liaison).
- `#define` seulement pour les gardes d'inclusion et la compilation conditionnelle.

---

## 9. L'`enum class` du C++11 — pour le contexte seulement (pas dans le C++98 de 42)

```cpp
enum class Color : int { RED, GREEN, BLUE };

Color c = Color::RED;             // must qualify
int   x = c;                       // ERROR — no implicit conversion
int   y = static_cast<int>(c);     // OK
```

`enum class` est **fortement typé** et **à portée** :
- Les noms ne fuient pas — écris `Color::RED`, pas `RED`.
- Pas de conversion implicite vers int.
- Type sous-jacent optionnel : `: int`, `: char`, etc.

Si tu passes de 42 à une base de code C++ moderne, préfère `enum class` partout où il est disponible.

---

## 10. Astuces et techniques

### 10.1 Inclus toujours un UNKNOWN / NONE / DEFAULT

```cpp
enum LogLevel { DEBUG, INFO, WARN, ERR, NONE };
```

Une valeur neutre ou sentinelle est utile pour les objets construits par défaut.

### 10.2 Utilise le schéma de la sentinelle de comptage

```cpp
enum Direction { NORTH, SOUTH, EAST, WEST, DIR_COUNT };
const char *names[DIR_COUNT] = { "north", "south", "east", "west" };
```

Ajouter une direction, c'est modifier l'enum et ajouter un nom — la taille du tableau suit automatiquement `DIR_COUNT`.

### 10.3 Attention aux collisions de noms

```cpp
enum Color { RED, GREEN };

void RED() { }       // ERROR — RED is already declared
```

Les noms d'un enum simple vivent dans la portée englobante et peuvent masquer / être masqués.

### 10.4 Ne compare pas des enums de types différents

```cpp
enum A { X };
enum B { Y };

if (X == Y) { }      // compiles — both are 0 — silently true
```

Deux enums sans rapport qui se comparent égaux parce que leurs ints sous-jacents coïncident : un des bugs silencieux les plus courants du C++98.

### 10.5 Switch sur un enum — active les avertissements

```cpp
enum State { IDLE, RUNNING, DONE };

void f(State s) {
    switch (s) {
        case IDLE:    handleIdle(); break;
        case RUNNING: handleRun();  break;
        // forgot DONE!
    }
}
```

Les compilateurs peuvent avertir (`-Wswitch`) quand un switch sur un enum ne couvre pas tous les énumérateurs. Active-le toujours.

### 10.6 Convertir un enum en chaîne pour le débogage

Pas de moyen intégré en C++98. Schéma :

```cpp
const char *toString(LogLevel l) {
    switch (l) {
        case DEBUG: return "DEBUG";
        case INFO:  return "INFO";
        case WARN:  return "WARN";
        case ERR:   return "ERR";
        case NONE:  return "NONE";
    }
    return "??";
}
```

Fastidieux mais explicite. Le C++ n'a pas de réflexion.

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `cannot convert int to enum X` | Affectation d'un int brut à un enum | `static_cast<X>(value)` |
| `redeclaration of 'RED'` | Deux enums dans la même portée utilisent le même nom | Enveloppe-les dans des classes/namespaces, ou renomme |
| Des enums se comparent égaux en silence | Types d'enum différents valant tous deux 0 | Enveloppe-les dans des classes ; active `-Wsign-compare`/`-Wenum-compare` |
| `enumerator value too large` | Valeur qui dépasse le type sous-jacent | Ajoute un cast, ou précise un type sous-jacent plus large (C++11) |

---

## 12. Résumé visuel

```
              ┌──────────────────────────────────────────────┐
              │   enum Color { RED, GREEN, BLUE };           │
              │                                              │
              │   integer constants with names.              │
              │   names live in the ENCLOSING scope.         │
              │   implicit conversion to int.                │
              │   underlying type implementation-defined.    │
              └────────────────────┬─────────────────────────┘
                                   │
              ┌────────────────────┼─────────────────────────┐
              ▼                    ▼                         ▼
       set of constants       compile-time constant     scoping trick
       ─────────────────      ──────────────────        ──────────────
       enum Day { MON, …};    enum { N = 10 };          class C {
       enum Status {…};       int arr[N];                   enum E { A,B };
                                                          };
                                                          C::E e = C::A;

       C++11 alternative: enum class — strongly typed, scoped,
       no implicit conversion. Use when you have the option.
```

---

## 13. Entraînement

1. Pourquoi `enum Color {RED, GREEN}; enum Severity {GREEN, YELLOW};` ne compile-t-il pas ? *(Les deux définissent `GREEN` dans la portée englobante — collision de noms.)*
2. Pourquoi `enum E { A };` suivi de `int x = A;` est-il légal ? *(Conversion implicite enum → int.)*
3. Quel est le type sous-jacent de `enum E { X };` ? *(Dépend de l'implémentation, mais typiquement `int` sur les compilateurs 32/64 bits.)*
4. Qu'est-ce que l'« enum hack » pour les constantes de compilation ? *(Un `enum { N = …};` anonyme — donne une expression constante utilisable pour des tailles de tableau, etc.)*
