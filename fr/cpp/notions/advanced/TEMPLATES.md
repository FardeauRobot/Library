# Les templates — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/advanced/TEMPLATES.md)

> **Zoom sur les mots-clés :** [`TEMPLATE`](../../lexique/TEMPLATE.md) · [`TYPENAME`](../../lexique/TYPENAME.md)

Les templates sont la réponse du C++ à : « comment écrire du code qui marche pour n'importe quel type, sans renoncer à la sûreté des types ? »

```cpp
template <typename T>
T max(T a, T b) { return a > b ? a : b; }

max(3, 5);                   // T = int         → 5
max(3.14, 2.71);             // T = double      → 3.14
max(std::string("a"), std::string("b"));    // T = std::string → "b"
```

Une seule source ; trois vraies fonctions dans le binaire final, chacune générée par le compilateur au site d'appel.

---

## Table des matières

1. [Pourquoi les templates existent](#1.%20Pourquoi%20les%20templates%20existent)
2. [Templates de fonctions](#2.%20Templates%20de%20fonctions)
3. [Templates de classes](#3.%20Templates%20de%20classes)
4. [Arguments de template — trois variétés](#4.%20Arguments%20de%20template%20%E2%80%94%20trois%20variétés)
5. [`typename` vs `class`](#5.%20typename%20vs%20class)
6. [Déduction des arguments de template](#6.%20Déduction%20des%20arguments%20de%20template)
7. [Spécialisation](#7.%20Spécialisation)
8. [Pourquoi les templates vivent dans les headers](#8.%20Pourquoi%20les%20templates%20vivent%20dans%20les%20headers)
9. [Templates de fonctions membres](#9.%20Templates%20de%20fonctions%20membres)
10. [Templates et héritage](#10.%20Templates%20et%20héritage)
11. [Dans CPP07 — Whatever & Array](#11.%20Dans%20CPP07%20%E2%80%94%20Whatever%20%26%20Array)
12. [Templates vs l'état d'esprit STL](#12.%20Templates%20vs%20l'état%20d'esprit%20STL)
13. [Règles empiriques](#13.%20Règles%20empiriques)
14. [Pièges](#14.%20Pièges)

---

## 1. Pourquoi les templates existent

Sans templates, « écrire une fonction qui marche pour n'importe quel type » offre trois mauvaises options en C :

```c
// 1. Duplicate for every type — maintenance hell
int    max_int(int a, int b);
double max_dbl(double a, double b);

// 2. Use void* and size_t — loses type safety, needs runtime dispatch
void max_generic(void* a, void* b, void* out, size_t sz, int (*cmp)(void*,void*));

// 3. Macro — no type checking, horror with expressions
#define MAX(a, b) ((a) > (b) ? (a) : (b))
```

Les templates te donnent la vitesse et la sûreté de l'option 1 avec la flexibilité de l'option 3, et *entièrement vérifiés à la compilation*. Le compilateur génère une fonction sur mesure pour chaque type utilisé — donc `max<int>` est aussi rapide qu'un `max_int` écrit à la main.

---

## 2. Templates de fonctions

### Déclaration

```cpp
template <typename T>
T max(T a, T b) {
    return a > b ? a : b;
}
```

- `template <typename T>` — « ce qui suit est paramétré par un type appelé `T` ».
- Dans la fonction, `T` tient la place du type que l'appelant choisit.

### Appel

En général le compilateur **déduit** `T` à partir des arguments — tu n'as pas besoin de l'écrire :

```cpp
max(3, 5);           // int
max(3.14, 2.71);     // double
max<int>(3, 5);      // explicit — also legal, rarely needed
```

### Plusieurs paramètres de template

```cpp
template <typename T, typename U>
void iter(T* array, size_t len, U fn) {
    for (size_t i = 0; i < len; ++i)
        fn(array[i]);
}
```

`U` peut être un pointeur de fonction, un foncteur (classe avec `operator()`), n'importe quoi. C'est CPP07 ex01.

---

## 3. Templates de classes

Une **classe entière** paramétrée par un type :

```cpp
template <typename T>
class Array {
    T*     _data;
    size_t _size;
public:
    Array() : _data(NULL), _size(0) {}
    Array(size_t n) : _data(new T[n]()), _size(n) {}
    ~Array() { delete[] _data; }

    T&       operator[](size_t i)       { return _data[i]; }
    const T& operator[](size_t i) const { return _data[i]; }
    size_t   size() const               { return _size; }
};

Array<int>           ints(10);
Array<std::string>   names(5);
Array<Dog*>          dogs(3);
```

`Array<int>` et `Array<std::string>` sont des *classes complètement séparées* — deux jeux complets de méthodes compilés indépendamment.

### Point de syntaxe clé

Quand tu mentionnes la classe par son nom **hors de sa propre définition**, tu inclus les paramètres de template :

```cpp
template <typename T>
Array<T>::Array(size_t n) : _data(new T[n]()), _size(n) {}
//    ^^^
//    NOT just "Array"
```

---

## 4. Arguments de template — trois variétés

Les paramètres de template peuvent être :

### 1. Des paramètres de type — le cas normal

```cpp
template <typename T>    class Vec;
template <class T>       class Vec;    // synonym — see §5
```

### 2. Des paramètres non-types — une *valeur* connue à la compilation

Entiers, pointeurs vers des globales, enums :

```cpp
template <typename T, size_t N>
class FixedArray {
    T _data[N];
public:
    size_t size() const { return N; }
};

FixedArray<int, 10> arr;        // N = 10 is baked into the type
FixedArray<int, 20> arr2;       // DIFFERENT type from arr
```

La valeur doit être une constante de compilation. Passer une variable ne marchera pas.

### 3. Des paramètres template template — un *template* comme paramètre

Rare ; utilisé par du code de conteneurs sophistiqué :

```cpp
template <typename T, template <typename> class Container>
class Stack {
    Container<T> _data;
};

Stack<int, std::vector> s;      // Container = std::vector (as a template itself)
```

Tu n'y toucheras pas à 42. Ils ne sont mentionnés que pour que tu les reconnaisses dans la nature.

---

## 5. `typename` vs `class`

Dans une liste de paramètres de template, `typename` et `class` sont **synonymes** :

```cpp
template <typename T> void f(T);
template <class    T> void f(T);        // identical
```

Convention : `typename` pour « n'importe quel type », `class` quand tu sais que ce sera un type classe. Les deux sont corrects ; `typename` se lit mieux quand `T` peut être `int` ou `double`.

Ailleurs, `typename` a un autre rôle : lever l'ambiguïté sur les **types dépendants** dans un template :

```cpp
template <typename T>
void f() {
    typename T::iterator it;    // "T::iterator IS a type" — tells the compiler
}
```

Sans `typename`, le compilateur ne peut pas savoir si `T::iterator` est un type ou une valeur (il ne sait pas encore ce qu'est `T`). C'est une bizarrerie du C++98 sur laquelle tu tomberas dans du code proche de la STL.

---

## 6. Déduction des arguments de template

Le compilateur détermine `T` à partir de l'appel :

```cpp
template <typename T> void f(T x);

f(42);             // T = int
f(3.14);           // T = double
f("hello");        // T = const char*
```

Il fait correspondre les types des arguments au motif du paramètre. Si le motif est `T`, `T` devient le type de l'argument. Si c'est `T&` ou `const T&`, le compilateur retire la référence pour la déduction.

### Quand la déduction échoue

- Les types de retour ne sont **pas déductibles** à partir de l'appel — seulement à partir des arguments :
  ```cpp
  template <typename T> T zero();
  int n = zero<int>();            // must specify T explicitly
  ```
- Déductions contradictoires :
  ```cpp
  template <typename T> void f(T a, T b);
  f(3, 3.14);                     // ERROR — T can't be both int and double
  ```

---

## 7. Spécialisation

Parfois, « taille unique » ne convient pas. Tu veux une implémentation sur mesure pour un type précis.

### Spécialisation complète

```cpp
template <typename T>
void print(T x) { std::cout << x << '\n'; }

// Specialization for bool
template <>
void print<bool>(bool x) { std::cout << (x ? "true" : "false") << '\n'; }

print(42);        // "42"
print(true);      // "true"  — specialized version
```

Le `template <>` dit « pas de nouveau paramètre de template — c'est une version concrète pour `bool` ».

### Spécialisation partielle (classes uniquement)

Tu peux spécialiser une partie de la liste de paramètres :

```cpp
template <typename T>          class Box;                 // primary
template <typename T>          class Box<T*> { /* ... */ };   // for any pointer type
template <typename T, size_t N> class Box<T[N]>;          // for arrays

Box<int>    b1;       // primary
Box<int*>   b2;       // pointer specialization
```

**Les templates de fonctions ne peuvent pas être partiellement spécialisés** — on les surcharge à la place.

---

## 8. Pourquoi les templates vivent dans les headers

Quand tu instancies `max<int>` dans `main.cpp`, le compilateur a besoin de la **source complète de `max`** à cet endroit pour générer la version int. Si le corps de `max` était dans `utils.cpp`, le compilateur, dans `main.cpp`, ne peut pas le voir.

```
              NOT THIS:                        THIS:

utils.hpp:    template<typename T>            template<typename T>
              T max(T a, T b);                T max(T a, T b) { return ... }
utils.cpp:    template<typename T>
              T max(T a, T b) { return ... }  (nothing — header has it all)

main.cpp:     uses max<int>                    uses max<int>
              ↓                                ↓
              compiler can't see body          compiler sees body — generates int version
              → link error                     → works
```

**Conventions :**

1. Tout mettre dans le `.hpp` / `.h`. Simple.
2. Mettre les déclarations dans le `.hpp`, les définitions dans un `.tpp` (ou `.ipp`) séparé inclus en bas du `.hpp`. Plus propre à l'œil :
   ```cpp
   // Array.hpp
   template <typename T>
   class Array { /* decls */ };

   #include "Array.tpp"   // at the bottom
   ```

Les deux marchent. À 42, choisis celle que préfèrent le sujet ou ton instinct ; beaucoup d'étudiants passent à l'option 2 une fois qu'ils la connaissent.

---

## 9. Templates de fonctions membres

Tu peux mettre un template sur une seule méthode d'une classe (template ou non) :

```cpp
class Logger {
public:
    template <typename T>
    void log(const T& value) {
        std::cout << "[log] " << value << '\n';
    }
};

Logger l;
l.log(42);
l.log("hello");
l.log(std::string("oui"));
```

Chaque appel génère une nouvelle instanciation. La classe elle-même n'est pas un template ; seule la méthode l'est.

Dans une classe template :

```cpp
template <typename T>
class Array {
    T* _data;
public:
    template <typename U>        // inner template
    U getAs(size_t i) const { return static_cast<U>(_data[i]); }
};

Array<int> a(5);
double d = a.getAs<double>(0);
```

---

## 10. Templates et héritage

Les templates peuvent être des classes de base :

```cpp
template <typename T>
class Container {
public:
    virtual ~Container() {}
    virtual void add(const T&) = 0;
};

class IntList : public Container<int> {
public:
    void add(const int& v) { /* ... */ }
};
```

Et tu peux faire de la classe dérivée un template :

```cpp
template <typename T>
class MyList : public Container<T> {
public:
    void add(const T& v) { /* ... */ }
};
```

Attention : **quand tu hérites d'une base dépendante, tu dois qualifier explicitement les membres de la base.**

```cpp
template <typename T>
class Derived : public Base<T> {
public:
    void f() {
        // method();             // ERROR — compiler doesn't know it's there
        this->method();          // OK — delay lookup to instantiation time
        Base<T>::method();       // also OK
    }
};
```

C'est la règle de « recherche de noms en deux phases » du C++98. Rarement nécessaire, mais surprenante.

---

## 11. Dans CPP07 — Whatever & Array

CPP07 te fait parcourir les templates du plus simple au plus utile.

### ex00 — `whatever.hpp` — templates de fonctions

Trois templates de fonctions libres :
```cpp
template <typename T> void   swap(T& a, T& b);
template <typename T> T      min(const T& a, const T& b);
template <typename T> T      max(const T& a, const T& b);
```
Ils doivent marcher pour tout type qui supporte `<` / `>` et l'affectation. Le `const T&` sur `min` et `max` est important — il évite de copier des types coûteux.

### ex01 — `iter.hpp` — template de fonction d'ordre supérieur

```cpp
template <typename T, typename F>
void iter(T* array, size_t len, F fn) {
    for (size_t i = 0; i < len; ++i)
        fn(array[i]);
}
```

`F` peut être un pointeur de fonction, un foncteur, ou — si tu es passé au C++11 — une lambda. L'idée : les templates ne se limitent pas à des paramètres de type qui décrivent des *données* ; ils décrivent aussi des *opérations*.

### ex02 — `Array.hpp` — template de classe

Construis un conteneur générique qui :
- Se construit par défaut avec `size() == 0`.
- Prend un `unsigned int n` pour créer un tableau de `n` `T` construits par défaut.
- A un constructeur de copie et un `operator=` qui marchent (copie profonde — OCF !).
- A un `operator[]` avec **vérification des bornes** qui lance `std::exception` (ou une sous-classe).
- Fournit `size()`.

C'est là que tu assembles : templates, OCF, exceptions, et le bon usage de `new T[n]()` (initialisation par valeur, donc les ints valent zéro) vs `new T[n]` (initialisation par défaut seulement).

---

## 12. Templates vs l'état d'esprit STL

Toute la STL est construite sur des templates. Quand tu comprends les templates, la STL cesse de paraître magique :

- `std::vector<T>` est *littéralement* un template de classe que tu aurais pu écrire.
- `std::sort(begin, end, cmp)` est un template de fonction qui accepte n'importe quel itérateur et n'importe quel comparateur.
- Les itérateurs marchent parce que les templates ne « voient » jamais le vrai type de l'itérateur — ils appellent juste `++it`, `*it`, `!=`, et quoi que fournisse le type, le compilateur le lie à l'instanciation.

Ce style s'appelle le **duck typing à la compilation** : si `T` supporte les opérations qu'utilise le template, ça marche. Pas d'héritage requis. Pas d'interface à implémenter.

Voir [STL.md](STL.md) une fois que tu as construit toi-même un template de classe.

---

## 13. Règles empiriques

- **Commence par le template principal. Ne spécialise que si nécessaire.**
- **Utilise `const T&` pour les paramètres que tu ne modifies pas** — évite des copies coûteuses quand `T` est lourd.
- **Initialise par défaut avec `T()`** quand il te faut un « zéro » de type inconnu. Marche pour tous les types natifs et toute classe avec un constructeur par défaut.
- **Les membres des templates doivent être visibles à l'instanciation** — c'est pour ça qu'ils vont dans les headers ou le `.tpp`.
- **Préfère les templates de fonctions à `void*` + pointeurs de fonction.** À chaque fois.
- **Si un non-template fait l'affaire, utilise un non-template.** Les templates sont plus lents à compiler et produisent des binaires plus gros.

---

## 14. Pièges

- **Définitions dans le .cpp → erreurs d'édition de liens.** Si le compilateur ne voit pas le corps au site d'appel, il ne peut pas instancier. Déplace-le dans le header (ou le `.tpp`).
- **`typename T::something` est obligatoire** quand `something` peut être un type à l'intérieur d'un paramètre de template. Sinon le compilateur suppose que c'est une valeur.
- **Recherche en deux phases** : les noms qui dépendent de `T` ne sont pas recherchés avant l'instanciation. `this->method()` ou `Base<T>::method()`, c'est comme ça que tu dis au compilateur « fais-moi confiance, il sera là ».
- **Les messages d'erreur de templates sont réputés affreux.** Une petite erreur peut produire des centaines de lignes. Lis la *première* erreur — tout ce qui suit en découle.
- **La déduction des arguments de template ignore les conversions.** `max(3, 3.14)` échoue parce que `T` ne peut pas être à la fois `int` et `double` ; `max<double>(3, 3.14)` explicitement marche.
- **`new T[n]` vs `new T[n]()`** — les parenthèses comptent. `new int[5]` donne des ints non initialisés ; `new int[5]()` les initialise à zéro. Pour les types classes avec des constructeurs écrits par l'utilisateur, c'est équivalent. Ça mord dans CPP07 ex02.
- **La spécialisation complète des templates de fonctions membres doit se faire hors de la classe.** La spécialisation complète dans la classe n'est pas légale en C++98.
- **Gonflement du code** : chaque instanciation distincte est une fonction compilée séparément. `Array<int>` et `Array<long>` sur un système 64 bits ont l'air identiques mais te coûtent deux fois le code.
