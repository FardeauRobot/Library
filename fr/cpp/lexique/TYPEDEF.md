# `typedef` — donner un autre nom à un type existant

> 🇬🇧 [English version](../../../en/cpp/lexique/TYPEDEF.md)

> **En bref.** `typedef` introduit un alias pour un type. L'alias et l'original sont **le même type** — le compilateur les traite à l'identique, aucune surcharge ne les distingue, aucune conversion n'est nécessaire. C'est un outil de documentation/d'abréviation.

Voir aussi : [`USING.md`](USING.md) · [`STRUCT.md`](STRUCT.md) · [`TEMPLATE.md`](TEMPLATE.md)

---

## 1. La forme de base

```cpp
typedef <existing-type>  <new-name>;
```

Exemples :

```cpp
typedef unsigned char        byte;
typedef long long            i64;
typedef std::vector<int>     IntVec;
typedef std::map<std::string, int> StringIntMap;
typedef int (*FnPtr)(int);                    // function pointer alias
typedef void (Container::*MemberFn)();        // pointer-to-member alias
```

Après ça :

```cpp
byte       b = 200;             // same as unsigned char b = 200;
IntVec     v;                   // same as std::vector<int> v;
FnPtr      f = &square;         // same as int (*f)(int) = &square;
```

---

## 2. Où va le nouveau nom — lis-le comme une déclaration

L'astuce pour lire un `typedef` : **le lire comme si tu déclarais une variable, puis remplacer le nom de la variable par l'alias de type** :

```cpp
int (*f)(int);            // 'f' is a pointer to a function taking int and returning int.
typedef int (*FnPtr)(int);// FnPtr is the TYPE: pointer to that kind of function.

FnPtr g = &square;        // g is a FnPtr (a function pointer)
```

```cpp
char buf[10];                  // 'buf' is array of 10 chars
typedef char Buffer[10];       // 'Buffer' is the TYPE: array of 10 chars

Buffer x;                      // declares 'x' as char[10]
```

```cpp
int (Container::*p)();              // p is a pointer-to-member-function
typedef int (Container::*MemFn)();  // MemFn is that type
```

Ça marche pour *n'importe quelle* déclaration. `typedef` transforme littéralement le nom de variable en alias de type.

---

## 3. La vue du compilateur — un pur alias

Un `typedef` n'est **pas un nouveau type**. C'est un synonyme. Le compilateur traite l'alias et l'original de façon interchangeable :

```cpp
typedef int Distance;
typedef int Mass;

void f(Distance d);
void f(Mass m);             // ERROR — same signature: void f(int)
```

Les deux noms veulent dire `int`. Tu ne peux pas surcharger dessus. Ils sont identiques du point de vue du système de types.

C'est parfois agaçant (tu voudrais que `Distance` et `Mass` soient distinguables). Solutions : une struct enveloppe, ou — en C++11+ — `enum class`. En C++98, c'est une vraie limite.

---

## 4. Pourquoi utiliser `typedef` ?

### 4.1 Raccourcir les longs types templates

```cpp
typedef std::map<std::string, std::vector<int> > NamedSeries;

NamedSeries data;                                // not std::map<std::string, std::vector<int> > data;
NamedSeries::iterator it = data.begin();         // also way shorter
```

### 4.2 Documenter l'intention

```cpp
typedef int FileDescriptor;
typedef int Bytes;
typedef int Seconds;

FileDescriptor fd = open(...);
Bytes          n  = read(fd, buf, BUF_SIZE);
Seconds        t  = time(0);
```

Le compilateur les traite toujours tous comme des `int`, mais le lecteur voit le sens.

### 4.3 Cacher des détails d'implémentation

```cpp
// MyContainer.hpp
class MyContainer {
public:
    typedef std::map<std::string, int>::iterator iterator;
    typedef std::size_t                           size_type;

    iterator begin();
    size_type size() const;
};
```

Si tu changes le conteneur sous-jacent plus tard, seul le typedef change ; le code client ne casse pas.

### 4.4 Types de pointeurs de fonction

```cpp
typedef int (*ComparatorFn)(const void*, const void*);

void mySort(void *base, std::size_t n, std::size_t sz, ComparatorFn cmp);
```

La syntaxe des pointeurs de fonction est réputée laide ; un alias rend les signatures lisibles.

### 4.5 Types d'itérateurs dans les templates

```cpp
template <typename T>
class Stack {
public:
    typedef T*       iterator;
    typedef const T* const_iterator;
    typedef std::size_t size_type;
    typedef T        value_type;
};
```

C'est le schéma standard de la STL. Le code peut alors écrire `Stack<int>::value_type` et rester générique.

---

## 5. `typedef` avec les structs/classes — l'astuce du C

En C, `struct s_node` exige le mot-clé `struct`. La convention était de le combiner avec `typedef` :

```c
typedef struct s_node {
    int data;
    struct s_node *next;
} t_node;

t_node n;             // shorter than 'struct s_node n;'
```

En C++, le nom de la classe/struct *est* le type — pas besoin du préfixe `struct` :

```cpp
struct Node {
    int data;
    Node *next;
};

Node n;               // works directly
```

Donc **tu n'as pas besoin de `typedef struct` en C++**. Juste `struct Name { … };`.

---

## 6. L'alternative C++11 : `using` (pas dans le C++98 de 42)

Le C++11 a ajouté une syntaxe d'alias plus propre :

```cpp
using FnPtr = int (*)(int);                       // C++11 — same as typedef
using IntVec = std::vector<int>;
```

Se lit de gauche à droite : « FnPtr est un alias de `int(*)(int)` ». Gère mieux les templates (alias templates, voir plus bas).

Dans le C++98 de 42, tiens-t'en à `typedef`.

---

## 7. Les alias templates (C++11+, pas à 42)

```cpp
template <typename T>
using Vec = std::vector<T>;

Vec<int>    v;        // same as std::vector<int>
```

`typedef` ne peut pas être paramétré comme ça en C++98. Il te faudrait une struct enveloppe :

```cpp
template <typename T>
struct Vec {
    typedef std::vector<T> type;
};

Vec<int>::type v;     // clunky but works in C++98
```

---

## 8. Vue matérielle/génération de code

`typedef` n'a aucun impact à l'exécution. Pas de type séparé, pas de conversion, pas de métadonnée. Le compilateur résout l'alias avant toute génération de code :

```
   typedef int  Distance;
   Distance d = 5;     →   int d = 5;     // same code as if you wrote int directly
```

Même alignement, même disposition, même convention d'appel.

---

## 9. Astuces et techniques

### 9.1 Utilise `typedef` dans les classes pour des interfaces façon STL

```cpp
template <typename T>
class List {
public:
    typedef T              value_type;
    typedef T&             reference;
    typedef const T&       const_reference;
    typedef T*             pointer;
    typedef const T*       const_pointer;
    typedef std::size_t    size_type;
    typedef std::ptrdiff_t difference_type;
};
```

Ça permet aux algorithmes génériques de demander au conteneur « quel est ton type de valeur ? » via `Container::value_type`.

### 9.2 Ne renomme pas les types intégrés sans raison

```cpp
typedef int   Integer;          // no value
typedef char  Character;        // no value
```

Renomme les types intégrés seulement pour ajouter une information **sémantique** (`FileDescriptor`, `Bytes`).

### 9.3 Écris les pointeurs de fonction avec des typedefs

```cpp
// painful:
void register_callback(void (*fn)(int, const char *), void *user);

// readable:
typedef void (*Callback)(int, const char *);
void register_callback(Callback fn, void *user);
```

### 9.4 Nom de typedef vs nom de classe — les deux sont des types

```cpp
struct S { int x; };
typedef S Synonym;

S        a;
Synonym  b;             // identical type — these vars are the same kind of thing
```

Tu peux passer `a` à une fonction qui prend un `Synonym` et inversement.

### 9.5 L'interaction avec le « spécificateur de type élaboré » du C++

```cpp
typedef int X;
class X { ... };          // this declares a *class* X, separate from the typedef

X x;                       // ambiguity? — looks up the class first
typedef X y;               // typedef-name lookup
```

Ne masque pas des typedefs avec des noms de classes. C'est légal mais déroutant.

---

## 10. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `redefinition of 'X'` en faisant deux fois le typedef du même nom | Deux typedefs dans la même portée | Retire le doublon ou garantis qu'ils sont dans des portées différentes |
| Erreurs de syntaxe sur un typedef de pointeur de fonction | Parenthèses mal placées | `typedef Ret (*Name)(Args);` — les parenthèses autour de `*Name` sont obligatoires |
| `'X' has not been declared` | Typedef utilisé avant d'être déclaré | Remonte le `typedef` au-dessus de sa première utilisation |
| Conflit de surcharge entre deux typedefs | Alias du même type sous-jacent | `typedef` n'introduit pas de nouveau type — utilise une struct enveloppe |

---

## 11. Résumé visuel

```
              ┌────────────────────────────────────────────┐
              │   typedef <type> <alias>;                   │
              │                                              │
              │   the alias and <type> are the SAME TYPE.   │
              │   no new type. no overload distinction.     │
              │   resolved by the compiler before codegen.  │
              └────────────────────┬───────────────────────┘
                                   │
              ┌────────────────────┼─────────────────────┐
              ▼                    ▼                     ▼
        readability            implementation        function /
        ─────────────          hiding                pointer aliases
        long template          ─────────────         ───────────────
        types                  client uses           int (*F)(int);
        intent                 typedef'd name        typedef int (*F)(int);
        documenting            internal type can     ──────────────────
        units                  change without
                              breaking client.

       reads like a declaration: replace the variable name with
       the alias name and that's the type.
       
       in C++, struct/class names are already types — no need
       for 'typedef struct s_X {…} t_X;'.
```

---

## 12. Entraînement

1. Pourquoi `typedef int Distance;` et `typedef int Mass;` ne sont-ils pas distinguables pour la surcharge ? *(`typedef` crée un alias d'un type existant ; les deux restent des `int`. La surcharge se base sur l'identité des types.)*
2. Comment créer un alias pour un type de pointeur de fonction ? *(`typedef Ret (*Name)(Args);` — note les parenthèses autour de `*Name`.)*
3. Pourquoi `typedef struct s_node { … } t_node;` est-il inutile en C++ ? *(En C++, `struct Name` déclare déjà `Name` comme type ; le `typedef` n'apporte rien.)*
4. Pourquoi la syntaxe `using` du C++11 (pas à 42) paraît-elle plus propre ? *(Elle se lit de gauche à droite et supporte les alias templates : `template <typename T> using Vec = std::vector<T>;`.)*
