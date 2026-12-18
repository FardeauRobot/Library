# `class` — une `struct` qui cache son intérieur par défaut

> 🇬🇧 [English version](../../../en/cpp/lexique/CLASS.md)

> **En bref.** `class` et `struct` sont *presque* identiques en C++. Les seules différences : l'accès par défaut (`private` vs `public`) et l'héritage par défaut (`private` vs `public`). Tout le reste — membres, méthodes, virtuelles, disposition, sizeof — est identique.

Voir aussi : [`STRUCT.md`](STRUCT.md) · [`PUBLIC_PRIVATE_PROTECTED.md`](PUBLIC_PRIVATE_PROTECTED.md) · [`THIS.md`](THIS.md) · [`BASICS.md`](../notions/fundamentals/BASICS.md#7.%20Les%20classes%20%E2%80%94%20le%20cœur%20du%20C%2B%2B) · [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

---

## 1. Le saut du C au C++

En C, `struct` colle des données ensemble ; les fonctions sont à part.

```c
typedef struct s_point { int x, y; } t_point;
void   point_translate(t_point *p, int dx, int dy);
```

En C++, une `class` colle les données **et** les opérations qui agissent dessus en un seul type :

```cpp
class Point {
    int _x, _y;
public:
    Point(int x, int y) : _x(x), _y(y) {}
    void translate(int dx, int dy) { _x += dx; _y += dy; }
    int  x() const { return _x; }
    int  y() const { return _y; }
};
```

Le point est maintenant **responsable de lui-même**. Il transporte ses opérations avec lui ; le contrôle d'accès empêche l'extérieur de tripoter `_x` directement.

---

## 2. L'anatomie d'une classe

```cpp
class MyClass {
private:
    int _data;                                          // member variable

public:
    MyClass();                                          // default ctor
    MyClass(int d);                                     // converting ctor
    MyClass(const MyClass& other);                      // copy ctor
    MyClass& operator=(const MyClass& other);           // copy assignment
    ~MyClass();                                         // destructor

    int  getData() const;                               // const member fn (getter)
    void setData(int d);                                // non-const member fn (setter)

    static int instances();                             // static member fn

private:
    static int _instanceCount;                          // static member variable
};
```

Le compilateur C++ **synthétise** chacun des quatre membres de la forme canonique que tu ne déclares pas (constructeur par défaut, constructeur de copie, affectation par copie, destructeur) — mais seulement s'il le peut. Voir [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md).

---

## 3. Disposition en mémoire — ce que `class` donne vraiment à la compilation

Dans le cas le plus simple, une classe a **la même disposition qu'une struct C**. Le compilateur dispose les membres **dans l'ordre de déclaration**, en insérant éventuellement du bourrage pour l'alignement.

```cpp
class A {
    char  _c;       // 1 byte
    int   _i;       // 4 bytes, must align to 4 → 3 bytes of padding before
    char  _d;       // 1 byte
};                   // total: 12 bytes (1 + 3 pad + 4 + 1 + 3 tail pad)
```

```
   address →    0    1    2    3    4    5    6    7    8    9   10   11
              ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
              │_c  │ pd │ pd │ pd │_i.0│_i.1│_i.2│_i.3│_d  │ pd │ pd │ pd │
              └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
              ↑                 ↑                       ↑
              │                 │                       └ tail padding so the
              │                 └ aligned to 4              size is a multiple
              └ start of object                             of the strictest
                                                            alignment (4)
```

Réordonner pour la compacité :

```cpp
class B {
    int  _i;       // 4
    char _c;       // 1
    char _d;       // 1
};                  // total: 8 (4 + 1 + 1 + 2 tail pad)
```

`sizeof(classe)` vaut le total de la disposition — prévisible et inspectable :

```cpp
std::cout << sizeof(A) << " " << sizeof(B);   // 12 8
```

### Et les fonctions membres ?

Les fonctions membres ne sont **pas** stockées dans l'objet. Ce sont des fonctions ordinaires dans `.text` qui prennent un premier paramètre caché, `this` :

```cpp
class Point {
    int _x, _y;
public:
    void translate(int dx, int dy);
};

// the compiler effectively emits:
// void Point__translate(Point *this, int dx, int dy);
```

Donc :

```
   sizeof(Point) == sizeof(int) * 2 == 8

   memory:                            code (.text):
   ┌─────────────────┐                Point::translate(this, dx, dy)
   │ _x   │   _y     │                Point::x(this)
   └─────────────────┘                Point::y(this)
   one Point object,                  one copy in the binary
   8 bytes total                      shared by all Point instances
```

C'est en partie pour ça que le C++ peut revendiquer des « abstractions à coût nul » — les méthodes n'ajoutent pas d'octets par instance (sauf si elles sont [`virtual`](VIRTUAL.md) — voir cette fiche).

---

## 4. Le pointeur caché `this`

Dans toute fonction membre non statique, `this` est un pointeur vers l'objet sur lequel la fonction a été appelée :

```cpp
void Point::translate(int dx, int dy) {
    this->_x += dx;          // explicit
    _y += dy;                // implicit — same as this->_y
}
```

Voir [`THIS.md`](THIS.md) pour le détail complet.

---

## 5. Contrôle d'accès : `private`, `protected`, `public`

```cpp
class Point {
private:    int _x, _y;        // accessible only inside Point's own member fns
protected:                     // accessible in Point + subclasses
public:                        // accessible everywhere
    Point(int x, int y);
};
```

`class` est `private` par défaut. `struct` est `public` par défaut. C'est la **seule** vraie différence entre les deux. Voir [`PUBLIC_PRIVATE_PROTECTED.md`](PUBLIC_PRIVATE_PROTECTED.md).

Le contrôle d'accès est appliqué **à la compilation** — il n'y a aucune vérification à l'exécution, et la mémoire de `_x` est tout aussi modifiable que celle de `x`. Un appelant déterminé, avec un cast de pointeur, peut y toucher ; le contrôle d'accès sert à faire respecter la conception à l'amiable, pas à la sécurité.

---

## 6. Constructeur / destructeur — les points d'ancrage du cycle de vie

Toute classe a implicitement un cycle de vie :

```
   Point p(3, 4);   ─────►  constructor runs
                                _x ← 3
                                _y ← 4
   p.translate(1, 1);
   p.translate(2, 2);
                            ... use ...
   }                ─────►  destructor runs as p goes out of scope
```

```cpp
Point::Point(int x, int y) : _x(x), _y(y) {       // initializer list
    // body — runs after members initialized
}

Point::~Point() {
    // cleanup — close files, release memory, etc.
    // for trivial members like int there's nothing to do.
}
```

Pour le RAII, voir [`MEMORY.md`](../notions/fundamentals/MEMORY.md). Pour la forme canonique, voir [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md).

---

## 7. Déclaration anticipée

Tu peux dire au compilateur « cette classe existe, les détails suivront » sans inclure sa définition complète :

```cpp
class Point;             // forward declaration

void f(Point *p);        // OK — pointers/refs only need a forward decl
void g(Point  p);        // ERROR — full type needed for value parameters
```

C'est de l'or pour casser les inclusions circulaires et réduire le temps de compilation. Utilise-la chaque fois qu'un header n'a besoin que de `T*` ou `T&`.

---

## 8. Types imbriqués

Une classe peut contenir une autre classe, un enum, un typedef :

```cpp
class List {
public:
    class Iterator {              // nested class
        // ...
    };

    typedef int size_type;        // nested typedef
    enum { MAX = 1024 };          // nested enum
};

List::Iterator it;                // outside, qualify with List::
```

Les types imbriqués partagent le contrôle d'accès de l'endroit où ils sont déclarés (public ici).

---

## 9. Déclarer à l'avance avec le « mauvais » mot-clé (`class` vs `struct`)

Les deux fonctionnent :

```cpp
struct Foo;
class  Foo;                     // identical at the type-system level
```

Mais choisis-en un et tiens-t'y, par clarté (les éditeurs de liens s'en moquent ; les lecteurs, non).

---

## 10. La taille d'une classe vide

```cpp
class Empty {};
std::cout << sizeof(Empty);     // 1 — NOT zero
```

Pourquoi ? Un objet doit avoir une adresse unique. Si `sizeof(Empty)` valait zéro, deux objets `Empty` pourraient partager une adresse — ce qui embrouillerait des choses comme l'indexation de tableaux. Le standard impose *au moins* 1 octet.

```
   Empty array[3];
   address: 0x100   0x101   0x102
            ┌─────┬─────┬─────┐
            │  ?  │  ?  │  ?  │   ← 1 byte each, no overlap
            └─────┴─────┴─────┘
```

Quand une classe vide est la **classe de base** d'une classe dérivée non vide, le compilateur peut appliquer l'**optimisation de base vide** — pas d'octet supplémentaire pour la base.

---

## 11. Astuces et techniques

### 11.1 La convention 42 du tiret bas

La norme 42 préfixe les membres privés par `_` :

```cpp
class C {
private:
    int _value;             // not 'value', not 'm_value', not 'value_'
};
```

L'intérêt : quand tu lis du code comme `_value = x;`, tu sais immédiatement que tu touches un membre privé.

### 11.2 Organisation du header

L'organisation standard à 42 :

```cpp
#ifndef MYCLASS_HPP
# define MYCLASS_HPP

# include <string>           // include what you use

class MyClass {
private:
    std::string _name;
    int         _value;

public:
    MyClass();
    MyClass(const std::string& name, int value);
    MyClass(const MyClass& other);
    MyClass& operator=(const MyClass& other);
    ~MyClass();

    const std::string& getName() const;
    int                getValue() const;
    void               setName(const std::string& name);
    void               setValue(int value);
};

#endif
```

### 11.3 Ne mélange pas déclaration et définition pour les fonctions non triviales

```cpp
// good
class C {
public:
    void heavy_function() const;     // declaration only
};
// ... in C.cpp: void C::heavy_function() const { ... }

// avoid
class C {
public:
    void heavy_function() const {    // body in header — implicitly inline
        // 50 lines of logic
    }
};
```

Inline implicite signifie que chaque UT qui inclut le header recompile le corps.

### 11.4 Ordonne les membres par alignement pour la taille

Pour les classes de données pures, trier les membres du plus grand alignement au plus petit minimise le bourrage :

```cpp
struct Bad  { char a; double d; char b; };       // 24 bytes
struct Good { double d; char a; char b; };       // 16 bytes
```

Pour du code de niveau 42, ça compte rarement. Pour des boucles serrées sur des millions d'objets, ça compte beaucoup.

### 11.5 L'idiome Pimpl — cacher l'implémentation

Si tu veux que le header n'expose que l'interface publique et cache entièrement les données membres :

```cpp
// MyClass.hpp
class MyClass {
public:
    MyClass();
    ~MyClass();
    void doStuff();
private:
    class Impl;                   // forward decl
    Impl *_impl;                  // pointer to hidden type
};
```

```cpp
// MyClass.cpp
class MyClass::Impl {
    int _bigInternalState;
    // ...
};

MyClass::MyClass() : _impl(new Impl()) {}
MyClass::~MyClass() { delete _impl; }
```

Avantages : le header n'inclut pas de lourds headers d'implémentation ; ABI stable. Inconvénients : une allocation sur le tas en plus par objet. Pas imposé par la norme 42, mais un excellent schéma à connaître.

---

## 12. `class` vs `typedef struct` (C → C++)

```c
// C
typedef struct s_node {
    int data;
    struct s_node *next;
} t_node;
```

```cpp
// C++
class Node {
public:
    int   data;
    Node *next;
};
```

En C++, pas besoin de `typedef` ; le nom de la classe est automatiquement un type. Pas besoin non plus d'écrire `struct Node` — juste `Node`.

---

## 13. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `private member 'X::_y' is inaccessible` | Accès à un membre privé depuis l'extérieur | Ajoute un accesseur/mutateur, ou fais de l'accédant un `friend` |
| `class X has no member named 'foo'` | Faute de frappe ou membre déclaré dans la mauvaise section | Vérifie l'orthographe et le niveau d'accès |
| `field has incomplete type` | Type déclaré à l'avance utilisé par valeur | Inclus la définition complète, ou stocke un pointeur/une référence |
| `unresolved external symbol Class::method` | Déclarée mais jamais définie | Fournis le corps dans le `.cpp` |

---

## 14. Résumé visuel

```
                ┌────────────────────────────────────┐
                │   class C { … };                   │
                └─────────────────┬──────────────────┘
                                  │
              ┌───────────────────┼───────────────────┐
              ▼                   ▼                   ▼
         data members         member functions    access control
         ─────────────        ────────────────    ──────────────
         live in each         live in .text       enforced at compile
         object's memory      shared by all       time. private by
         (with padding        instances; receive  default. private/
          for alignment)      'this' as hidden    protected/public
                              first parameter.
              │
              ▼
         sizeof(C) =
         sum of members
         + padding
         + (8 bytes for vtable
            ptr if any virtuals)
```

---

## 15. Entraînement

1. Que vaut `sizeof(C)` pour `class C { char x; };` ? *(1 octet. Pas besoin de bourrage.)*
2. Qu'est-ce qui change si tu ajoutes `int y;` après `x` ? *(8 octets — 1 pour x, 3 de bourrage, 4 pour y.)*
3. Que se passe-t-il si tu déclares une classe à l'avance et la passes par valeur ? *(Erreur de compilation — le compilateur a besoin de la taille.)*
4. Pourquoi `sizeof(classe vide) >= 1` ? *(Pour que des objets distincts aient des adresses distinctes.)*
