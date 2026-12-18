# Bases du C++ — du C au C++

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/BASICS.md)

Écrit pour quelqu'un qui connaît le C et commence les modules CPP de 42.

> **Zoom sur les mots-clés :** [`CLASS`](../../lexique/CLASS.md) · [`STRUCT`](../../lexique/STRUCT.md) · [`PUBLIC/PRIVATE/PROTECTED`](../../lexique/PUBLIC_PRIVATE_PROTECTED.md) · [`CONST`](../../lexique/CONST.md) · [`STATIC`](../../lexique/STATIC.md) · [`THIS`](../../lexique/THIS.md) · [`NAMESPACE`](../../lexique/NAMESPACE.md) · [`NEW`](../../lexique/NEW.md) · [`DELETE`](../../lexique/DELETE.md). Index complet des mots-clés : [`lexique/INDEX.md`](../../lexique/INDEX.md).

---

## 1. Qu'est-ce que le C++ et pourquoi existe-t-il ?

Le C++ a été créé par Bjarne Stroustrup au début des années 1980. Son nom d'origine était **« C with Classes »** (C avec des classes) — ce qui reste la description la plus honnête de ce qu'il est.

La motivation de fond : le C te donne un contrôle total sur la mémoire et le matériel, mais **aucun outil pour organiser de gros programmes**. Quand les programmes grossissent, les structs brutes + pointeurs de fonction deviennent ingérables. Le C++ ajoute une façon structurée de regrouper **données + comportement**, de faire respecter des **invariants**, et de réutiliser du code par l'**héritage et le polymorphisme** — sans renoncer à la performance du C.

Le principe directeur du C++ :
> **Tu ne paies pas pour ce que tu n'utilises pas.**

Si tu n'utilises pas de fonctions virtuelles, il n'y a pas de surcoût de vtable. Si tu n'utilises pas d'exceptions, il n'y a pas de coût de gestion des exceptions. C'est ce qui distingue le C++ de Java ou Python.

---

## 2. Le changement de modèle mental : du C au C++

En C, tu penses en termes de :
- Fonctions qui manipulent des données
- Structs qui contiennent des données
- Pointeurs qui les relient

En C++, tu penses en termes de :
- **Objets** qui *sont* quelque chose et *savent faire* des choses
- **Classes** qui définissent ce que sont ces objets
- **Interfaces** qui définissent ce que des objets différents ont en commun

Le changement est subtil mais fondamental. En C, tu écris :

```c
// C: functions that act on data
t_phonebook *pb = phonebook_create();
phonebook_add(pb, contact);
phonebook_destroy(pb);
```

En C++, tu écris :

```cpp
// C++: objects that own data and manage their own lifetime
PhoneBook pb;       // constructor runs automatically
pb.add(contact);
// destructor runs automatically when pb goes out of scope
```

Ce n'est pas qu'une question de sucre syntaxique. L'objet est **responsable de lui-même**.

---

## 3. Les forces du C++

| Force | Ce que ça veut dire en pratique |
|---|---|
| **Performance** | Aussi rapide que le C. Pas de runtime, pas de GC, pas de VM. |
| **Abstractions à coût nul** | Classes, templates, fonctions inline disparaissent à la compilation. |
| **RAII** | Les ressources (mémoire, fichiers, verrous) sont liées à la durée de vie des objets — elles se libèrent automatiquement. |
| **Compatibilité avec le C** | Tu peux appeler n'importe quelle bibliothèque C directement. |
| **Expressivité** | La surcharge d'opérateurs, les références et les templates permettent d'écrire du code très naturel. |
| **Contrôle** | Tu décides exactement où vit la mémoire (pile vs tas). |

---

## 4. Les faiblesses du C++

| Faiblesse | Ce que ça veut dire en pratique |
|---|---|
| **Complexité** | Le langage est immense. Beaucoup de façons de faire la même chose. |
| **Pas de sûreté mémoire** | Tu as toujours des pointeurs pendants, des utilisations après libération, des débordements de tampon. Contrairement à Rust. |
| **Compilation lente** | Les headers sont inclus et réanalysés partout. Les templates aggravent les choses. |
| **Bagage historique** | Le C++ doit rester rétrocompatible avec le C. Les vieux mauvais schémas compilent toujours. |
| **Comportement indéfini** | Beaucoup d'erreurs (dépassement, déréférencement de null, lectures non initialisées) sont des UB — le compilateur peut faire n'importe quoi. |
| **Messages d'erreur difficiles** | Les erreurs de templates sont réputées illisibles. |

---

## 5. C++ vs C — ce qui reste pareil

Tout ce que tu connais du C marche toujours :

- Tous les types de base : `int`, `char`, `float`, `double`, `size_t`, ...
- Tous les opérateurs : `+`, `-`, `*`, `/`, `%`, `&`, `|`, `>>`, `<<`, ...
- Les pointeurs : même syntaxe, mêmes règles, mêmes dangers
- Les tableaux : mêmes règles pile/tas
- Le flot de contrôle : `if`, `for`, `while`, `switch`, `return`
- Le préprocesseur : `#include`, `#define`, `#ifndef`, `#pragma once`
- `malloc` / `free` existent et fonctionnent toujours
- Tous les headers de la bibliothèque standard C (`<cstdio>`, `<cstring>`, `<cmath>`, ...)
- `main(int argc, char **argv)` est identique

**Règle empirique :** si ça compile en C89, ça compile presque certainement en C++.

---

## 6. C++ vs C — ce qui change

### 6.1 `new` / `delete` au lieu de `malloc` / `free`

```c
// C
int *arr = malloc(10 * sizeof(int));
free(arr);
```

```cpp
// C++
int *arr = new int[10];
delete[] arr;

// Single object
MyClass *obj = new MyClass();
delete obj;  // calls the destructor first, then frees memory
```

Différences clés :
- `new` appelle le **constructeur**. `malloc` non.
- `delete` appelle le **destructeur**. `free` non.
- `new` lance `std::bad_alloc` en cas d'échec (pas besoin de tester NULL, sauf si tu utilises `new (std::nothrow)`).
- Dans les modules CPP de 42, **utilise toujours `new`/`delete`**, jamais `malloc`/`free`.

---

### 6.2 Les références — un alias, pas un pointeur

Une référence est un alias pour une variable existante. Elle ne peut pas être NULL et ne peut pas être reliée ailleurs.

```cpp
int x = 42;
int &ref = x;    // ref IS x — same memory address
ref = 100;       // x is now 100

// Pointers vs references
void doubleVal_ptr(int *p) { *p *= 2; }   // C style, caller passes &x
void doubleVal_ref(int &r) { r  *= 2; }   // C++ style, caller passes x directly

int n = 5;
doubleVal_ptr(&n);   // n = 10
doubleVal_ref(n);    // n = 20  — no & at the call site
```

**Quoi utiliser quand :**
- Utilise des **références** pour les paramètres de fonction quand tu veux modifier la variable de l'appelant (pas de NULL possible).
- Utilise des **références const** pour passer de gros objets à moindre coût sans les copier.
- Utilise des **pointeurs** quand la valeur peut être NULL, ou quand tu dois changer ce vers quoi ça pointe.

```cpp
// Passing large object cheaply — const reference
void print(const std::string &s) { std::cout << s; }

// Will NOT compile — references must be initialized
int &bad;         // error: reference not bound
int *ok = nullptr; // pointers can be null
```

---

### 6.3 Les namespaces

Les namespaces évitent les collisions de noms entre bibliothèques.

```cpp
namespace ft {
    int max(int a, int b) { return a > b ? a : b; }
}

int main() {
    ft::max(3, 5);        // explicit namespace
    using ft::max;        // bring one name in
    max(3, 5);            // works now

    using namespace ft;   // bring everything in (avoid in headers)
}
```

`std::` est le namespace de la bibliothèque standard. Chaque fonction/type de la bibliothèque standard y vit.

**Règle 42 :** n'écris jamais `using namespace std;` dans un header. C'est acceptable dans les `.cpp`, mais la norme 42 préfère souvent le `std::` explicite.

---

### 6.4 `std::string` au lieu de `char *`

```c
// C
char *s = strdup("hello");
strcat(s, " world");
free(s);
```

```cpp
// C++
std::string s = "hello";
s += " world";              // automatic memory management
s.length();                 // 11
s.substr(0, 5);             // "hello"
s.find("world");            // 6
s.empty();                  // false
```

`std::string` gère sa propre mémoire. Pas de `malloc`, pas de `free`, pas de débordement de tampon.

---

### 6.5 La surcharge de fonctions

En C, tu ne peux pas avoir deux fonctions du même nom. En C++ tu peux, tant que leurs types de paramètres diffèrent :

```cpp
int    add(int a, int b)       { return a + b; }
double add(double a, double b) { return a + b; }
std::string add(std::string a, std::string b) { return a + b; }

add(1, 2);         // calls int version
add(1.0, 2.0);     // calls double version
add("hi", "bye");  // calls string version
```

---

### 6.6 Les arguments par défaut

```cpp
void greet(std::string name, std::string title = "Mr.") {
    std::cout << "Hello, " << title << " " << name << '\n';
}

greet("Smith");           // Hello, Mr. Smith
greet("Smith", "Dr.");    // Hello, Dr. Smith
```

Les arguments par défaut doivent être **à la fin** de la liste des paramètres, et déclarés dans le **header** (pas dans le `.cpp`).

---

## 7. Les classes — le cœur du C++

Une classe est une struct qui porte aussi ses fonctions (appelées **fonctions membres** ou **méthodes**), un contrôle d'accès et des fonctions spéciales de cycle de vie.

```cpp
// C struct
typedef struct s_point {
    int x;
    int y;
} t_point;

// C++ class
class Point {
private:
    int _x;   // 42 convention: prefix private members with _
    int _y;

public:
    // Constructor: runs when object is created
    Point(int x, int y) : _x(x), _y(y) {}

    // Member functions
    int getX() const { return _x; }
    int getY() const { return _y; }

    void move(int dx, int dy) { _x += dx; _y += dy; }
};

int main() {
    Point p(3, 4);         // stack-allocated, constructor called
    p.move(1, 2);
    std::cout << p.getX(); // 4

    Point *q = new Point(0, 0); // heap-allocated
    delete q;                   // destructor called, memory freed
}
```

### Contrôle d'accès

| Mot-clé     | Accessible depuis                    |
|-------------|--------------------------------------|
| `public`    | Partout                              |
| `private`   | Seulement dans la classe elle-même   |
| `protected` | Dans la classe + les sous-classes    |

**Accès par défaut :** `struct` est `public` par défaut, `class` est `private` par défaut.

---

## 8. La forme canonique orthodoxe (OCF) — obligatoire à 42

Chaque classe des CPP de 42 doit implémenter ces quatre fonctions sauf raison explicite de ne pas le faire :

```
1. Default constructor       MyClass();
2. Copy constructor          MyClass(const MyClass& other);
3. Copy assignment operator  MyClass& operator=(const MyClass& other);
4. Destructor                ~MyClass();
```

C'est la **règle de trois** (règle de cinq en C++ moderne, mais 42 utilise le C++98).

```cpp
// Contact.hpp
class Contact {
private:
    std::string _firstName;
    std::string _lastName;
    int         _index;

public:
    Contact();                              // 1. Default constructor
    Contact(const Contact& other);          // 2. Copy constructor
    Contact& operator=(const Contact& other); // 3. Copy assignment
    ~Contact();                             // 4. Destructor

    // Getters and setters
    std::string getFirstName() const;
    void        setFirstName(const std::string& name);
};
```

```cpp
// Contact.cpp
Contact::Contact() : _firstName(""), _lastName(""), _index(0) {}

Contact::Contact(const Contact& other)
    : _firstName(other._firstName),
      _lastName(other._lastName),
      _index(other._index) {}

Contact& Contact::operator=(const Contact& other) {
    if (this != &other) {           // guard against self-assignment
        _firstName = other._firstName;
        _lastName  = other._lastName;
        _index     = other._index;
    }
    return *this;                   // always return *this
}

Contact::~Contact() {}             // string members clean up themselves
```

**Pourquoi c'est important ?**
Si tu alloues de la mémoire avec `new` dans une classe et que tu n'écris pas de constructeur de copie, le C++ fera une **copie superficielle** — il copie le pointeur, pas les données. Deux objets pointent alors vers la même mémoire. Quand l'un est détruit, il la libère. L'autre se retrouve avec un pointeur pendant. C'est un bug C++ classique.

---

## 9. La liste d'initialisation — utilise-la toujours

Préfère la liste d'initialisation à l'affectation dans le corps du constructeur :

```cpp
// Bad (default-constructs then assigns)
Contact::Contact(std::string name) {
    _name = name;   // _name was already default-constructed, now re-assigned
}

// Good (initializes directly)
Contact::Contact(std::string name) : _name(name) {}
```

La liste d'initialisation est **obligatoire** pour :
- Les variables membres `const`
- Les variables membres références
- Les objets membres sans constructeur par défaut

---

## 10. `const` — bien plus puissant qu'en C

En C++, `const` peut s'appliquer aux fonctions membres pour dire « cette fonction ne modifie pas l'objet » :

```cpp
class Circle {
private:
    double _radius;

public:
    Circle(double r) : _radius(r) {}

    // const member function: can be called on const objects
    double area() const { return 3.14159 * _radius * _radius; }

    // non-const: modifies the object
    void setRadius(double r) { _radius = r; }
};

const Circle c(5.0);
c.area();       // OK — const function
c.setRadius(3); // ERROR — non-const function on const object
```

**Règle :** tout getter ou toute fonction qui ne modifie pas l'objet devrait être `const`.

---

## 11. Les membres `static`

Un membre `static` appartient à la **classe**, pas à une instance.

```cpp
class PhoneBook {
private:
    static int _count; // shared by all PhoneBook objects

public:
    PhoneBook()  { _count++; }
    ~PhoneBook() { _count--; }

    static int getCount() { return _count; }
};

int PhoneBook::_count = 0; // must be defined in the .cpp

PhoneBook a, b, c;
std::cout << PhoneBook::getCount(); // 3
```

---

## 12. Les gardes d'inclusion — comme en C, mais plus strict

```cpp
// Contact.hpp
#ifndef CONTACT_HPP
# define CONTACT_HPP

# include <string>  // include what you use

class Contact {
    // ...
};

#endif
```

**Important :** inclus `<string>` dans le header si `std::string` y est utilisé. Ne compte pas sur une inclusion transitive.

---

## 13. La compilation et le Makefile 42

Les fichiers C++ ont l'extension `.cpp`. Le compilateur est `c++` ou `g++` :

```makefile
NAME    = phonebook
CXX     = c++
CXXFLAGS = -Wall -Wextra -Werror -std=c++98

SRCS    = phonebook.cpp Contact.cpp PhoneBook.cpp
OBJS    = $(SRCS:.cpp=.o)

$(NAME): $(OBJS)
	$(CXX) $(CXXFLAGS) -o $(NAME) $(OBJS)

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS)

fclean: clean
	rm -f $(NAME)

re: fclean $(NAME)
```

Le flag `-std=c++98` est exigé par 42. Il te limite aux fonctionnalités du C++98 (pas d'`auto`, pas de `for` sur intervalle, pas de lambdas, pas de pointeurs intelligents).

---

## 14. Sur quoi se concentre chaque module CPP

| Module | Sujets |
|--------|--------|
| **CPP00** | Namespaces, classes, fonctions membres, `iostream`, `std::string`, `const`, `static` |
| **CPP01** | `new`/`delete`, pointeurs sur membres, références, `switch` |
| **CPP02** | Surcharge d'opérateurs, forme canonique orthodoxe, nombres en virgule fixe |
| **CPP03** | Héritage, classes de base/dérivées, chaînage des constructeurs |
| **CPP04** | Fonctions virtuelles, virtuelles pures (classes abstraites), interfaces |
| **CPP05** | Exceptions : `try`/`catch`/`throw` |
| **CPP06** | Casts : `static_cast`, `dynamic_cast`, `reinterpret_cast`, `const_cast` |
| **CPP07** | Templates (templates de fonctions et de classes) |
| **CPP08** | Conteneurs et itérateurs de la STL |
| **CPP09** | Algorithmes de la STL, plus de conteneurs |

---

## 15. Conseils pratiques pour les modules CPP de 42

### Sépare toujours en `.hpp` et `.cpp`

N'écris jamais de corps de fonction dans le header (sauf pour de courts getters ou des templates).

```
PhoneBook.hpp  — class declaration
PhoneBook.cpp  — method definitions
Contact.hpp    — class declaration
Contact.cpp    — method definitions
main.cpp       — main()
```

### Écris d'abord l'OCF, puis remplis la logique

À chaque nouvelle classe :
1. Écris les quatre fonctions OCF sous forme de coquilles vides
2. Fais compiler
3. Puis ajoute la vraie fonctionnalité

Ça évite le bug « j'ai oublié le constructeur de copie » à la fin.

### Lis l'erreur depuis le haut

```
error: no matching function for call to 'PhoneBook::PhoneBook()'
```
Ça veut dire que tu as défini un constructeur non par défaut et que le C++ cherche `PhoneBook()` sans argument. Soit tu en ajoutes un, soit tu corriges le code qui construit un PhoneBook sans arguments.

### `this` — pointeur vers l'objet courant

Dans toute fonction membre non statique, `this` est un pointeur vers l'objet sur lequel on l'appelle :

```cpp
Contact& Contact::operator=(const Contact& other) {
    if (this != &other)   // self-assignment guard: am I trying to assign to myself?
        _name = other._name;
    return *this;         // return a reference to myself
}
```

### Séparer les responsabilités : getters/setters

Données privées, accesseurs publics :

```cpp
// Header
std::string getFirstName() const;       // getter
void        setFirstName(const std::string& name); // setter

// Implementation
std::string Contact::getFirstName() const { return _firstName; }
void Contact::setFirstName(const std::string& name) { _firstName = name; }
```

### Quand quelque chose ne compile pas

1. Lis seulement la **première** erreur — les suivantes sont souvent des cascades de la première.
2. Vérifie : `#include` manquant, `;` manquant après le `}` d'une classe, incompatibilité de types.
3. La const-correction est la source d'erreurs la plus fréquente : appeler une méthode non const sur un objet `const`, ou oublier un `const` sur un getter.

### Mémoire : un `new` = un `delete`

Suis chaque `new` à la main dans ton destructeur. Si une classe alloue avec `new`, elle doit faire `delete` dans `~MyClass()`. Si elle alloue un tableau avec `new[]`, elle doit faire `delete[]`.

```cpp
// BAD
MyClass::~MyClass() { delete _arr; }    // _arr was new int[10] — UB

// GOOD
MyClass::~MyClass() { delete[] _arr; }
```

---

## 16. L'instruction `switch`

`switch` compare un entier (ou un `char`) à une liste de valeurs constantes. Comme en C — rien ne change en C++.

```cpp
int cmd = 2;

switch (cmd) {
    case 1:
        std::cout << "one\n";
        break;
    case 2:
        std::cout << "two\n";
        break;
    case 3:
        std::cout << "three\n";
        break;
    default:
        std::cout << "unknown\n";
        break;
}
// prints: two
```

### `break` est obligatoire — sinon on « tombe » dans le cas suivant

Sans `break`, l'exécution **continue** dans le cas suivant (fallthrough) :

```cpp
switch (cmd) {
    case 1:
        std::cout << "one\n";   // no break!
    case 2:
        std::cout << "two\n";   // runs even if cmd == 1
        break;
    case 3:
        std::cout << "three\n";
        break;
}
// if cmd == 1: prints "one" then "two"
// if cmd == 2: prints "two"
```

Le fallthrough est parfois voulu (pour regrouper des cas), mais écris-le toujours explicitement :

```cpp
switch (cmd) {
    case 1:
    case 2:
        std::cout << "one or two\n"; // both cases do the same thing
        break;
    case 3:
        std::cout << "three\n";
        break;
}
```

### `switch` ne marche que sur les entiers et les chars

```cpp
switch (42)    { ... }  // int — ok
switch ('A')   { ... }  // char — ok
switch (3.14)  { ... }  // double — ERROR
switch ("ADD") { ... }  // std::string — ERROR
```

Pour `std::string` (comme les commandes de ton répertoire), tu dois utiliser `if`/`else if` :

```cpp
std::string input;
std::cin >> input;

if (input == "ADD")
    addContact();
else if (input == "SEARCH")
    searchContact();
else if (input == "EXIT")
    return 0;
```

### `default` est le repli

S'exécute quand aucun `case` ne correspond. Ajoute-le toujours — c'est le `else` d'un `switch`.

---

## 17. Erreurs courantes quand on vient du C

| Habitude du C | Équivalent C++ |
|---|---|
| `char *str = malloc(...)` | `std::string str` ou `new char[n]` + `delete[]` |
| `printf("%d", n)` | `std::cout << n` |
| `strcmp(a, b) == 0` | `a == b` (comparaison de std::string) |
| `struct` avec des pointeurs de fonction | `class` avec des fonctions virtuelles |
| `NULL` | `NULL` marche toujours, préfère `0` en C++98 ou `nullptr` en C++11 |
| `typedef struct {...} t_name` | Simplement `class Name` ou `struct Name` |
| `void *` pour la généricité | Templates |
| `#include <string.h>` | `#include <cstring>` (versions C++ des headers C) |

---

## 17. Fiche de référence rapide

```cpp
// Class skeleton (copy-paste for every new class)
#ifndef MYCLASS_HPP
# define MYCLASS_HPP

class MyClass {
private:
    int _value;

public:
    MyClass();                               // default constructor
    MyClass(const MyClass& other);           // copy constructor
    MyClass& operator=(const MyClass& other); // copy assignment
    ~MyClass();                              // destructor

    int  getValue() const;
    void setValue(int value);
};

#endif
```

```cpp
// .cpp skeleton
#include "MyClass.hpp"
#include <iostream>

MyClass::MyClass() : _value(0) {
    std::cout << "MyClass default constructor called\n";
}

MyClass::MyClass(const MyClass& other) : _value(other._value) {
    std::cout << "MyClass copy constructor called\n";
}

MyClass& MyClass::operator=(const MyClass& other) {
    std::cout << "MyClass copy assignment operator called\n";
    if (this != &other)
        _value = other._value;
    return *this;
}

MyClass::~MyClass() {
    std::cout << "MyClass destructor called\n";
}

int  MyClass::getValue() const  { return _value; }
void MyClass::setValue(int v)   { _value = v; }
```

Les appels à `std::cout` dans le constructeur/destructeur sont une pratique standard à 42 pour montrer le cycle de vie des objets pendant l'évaluation.
