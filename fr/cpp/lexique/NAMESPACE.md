# `namespace` — des boîtes logiques pour les noms

> 🇬🇧 [English version](../../../en/cpp/lexique/NAMESPACE.md)

> **En bref.** Un namespace est une portée nommée. Tout ce qui est déclaré dedans doit être qualifié avec `Name::` depuis l'extérieur, ce qui évite les collisions entre bibliothèques qui utilisent par hasard les mêmes identifiants. Les namespaces s'imbriquent, se renomment et fusionnent entre fichiers.

Voir aussi : [`USING.md`](USING.md) · [`BASICS.md`](../notions/fundamentals/BASICS.md#6.3%20Les%20namespaces) · [`EXTERN.md`](EXTERN.md)

---

## 1. Le problème que résout `namespace`

```cpp
// libA.hpp
int log(int x);

// libB.hpp
double log(double x);

// main.cpp
#include "libA.hpp"
#include "libB.hpp"
log(2.0);     // ambiguous? collision? → headache
```

Deux bibliothèques qui partagent un nom entrent en conflit. Les namespaces donnent à chaque bibliothèque sa propre portée :

```cpp
namespace mathA { int    log(int);    }
namespace mathB { double log(double); }

mathA::log(2);
mathB::log(2.0);
```

Pas de collision. Les noms complets sont `mathA::log` et `mathB::log` — des symboles différents.

---

## 2. Déclarer et utiliser

```cpp
// declaration
namespace ft {
    int max(int a, int b) { return a > b ? a : b; }

    class Container {
        // ...
    };
}

// use — three ways
ft::max(1, 2);             // explicit qualification — preferred in headers

using ft::max;             // bring one name into scope
max(1, 2);

using namespace ft;        // bring everything into scope (avoid in headers)
max(1, 2);
Container c;
```

La bibliothèque standard vit dans `std::`. `std::cout`, `std::string`, `std::cin`, `std::vector<int>`.

---

## 3. Vue du compilateur/de l'éditeur de liens

Un namespace ajoute son nom au **symbole décoré** de tout ce qu'il contient.

```cpp
namespace ft { void f(); }
namespace gh { void f(); }
```

```
   mangled (Itanium ABI):
   ft::f()  →  _ZN2ft1fEv
   gh::f()  →  _ZN2gh1fEv
```

Deux symboles distincts, aucune collision à l'édition de liens. Pour inspecter :

```bash
$ nm prog | grep ' f'
0000000000401120 T _ZN2ft1fEv
0000000000401140 T _ZN2gh1fEv
```

Sans namespaces, les deux seraient décorés en `_Z1fv` et l'éditeur de liens refuserait.

---

## 4. Namespaces imbriqués

```cpp
namespace lib {
    namespace internal {
        int helper();
    }
    int  api();
}

lib::internal::helper();      // explicit
lib::api();
```

La syntaxe C++98 impose l'imbrication explicite (un `namespace` par niveau). Le C++17 autorise `namespace lib::internal { ... }`. Pas à 42.

---

## 5. Les directives `using`

### 5.1 Ciblée — importer un seul nom

```cpp
using std::cout;
cout << "hello\n";        // unqualified
```

C'est acceptable dans les `.cpp` quand c'est utilisé avec discernement.

### 5.2 En bloc — importer tous les noms

```cpp
using namespace std;       // dump everything from std into the current scope
cout << "hello\n";
string s;
vector<int> v;
```

**Ne mets jamais `using namespace std;` dans un header.** Chaque UT qui inclut le header hérite de tout le paquet → collisions, masquages de noms surprenants, casse quand la bibliothèque standard ajoute de nouveaux noms.

Préférence de la norme 42 : écrire `std::` explicitement. Trois caractères de plus, des heures de débogage en moins.

```cpp
// 42-style:
std::cout << contact.getName() << '\n';
```

### 5.3 Dans les fonctions, `using` ne pose pas de problème

```cpp
void process() {
    using std::cout;
    cout << "...";        // local scope; no global pollution
}
```

---

## 6. Alias de namespace

```cpp
namespace longLibraryName {
    int doStuff();
}

namespace ll = longLibraryName;
ll::doStuff();
```

Un alias court garde les qualifications lisibles sans tout importer dans la portée.

---

## 7. Le namespace anonyme — portée locale au fichier

```cpp
namespace {
    int helper() { return 42; }      // visible only in this TU
    int counter = 0;
}
```

Équivalent à `static` pour les fonctions libres et les variables — liaison interne. L'alternative idiomatique du C++ au `static` au niveau fichier.

```
   namespace ___unnamed_<TU-id> { … }
                ↑
       compiler invents a unique name per TU,
       then implicitly does 'using namespace ___unnamed_<TU-id>;'
```

Contrairement à `static`, les namespaces anonymes marchent aussi pour les **types** (tu peux y mettre une classe pour la rendre privée à l'UT).

---

## 8. Les namespaces sont ouverts — tu peux y ajouter des choses

```cpp
// in math.hpp
namespace ft {
    int abs(int);
}

// in another header, math_extra.hpp
namespace ft {
    int gcd(int, int);
}
```

Les deux contribuent à `ft`. Le compilateur les fusionne. Ça permet à une bibliothèque de répartir ses symboles sur plusieurs fichiers sans t'obliger à tout mettre dans un seul bloc `namespace { ... }`.

```
   header1: namespace ft { abs }
   header2: namespace ft { gcd }
   
   final ft = { abs, gcd }
```

---

## 9. La recherche dépendante des arguments (ADL)

Une fonctionnalité subtile mais utile : si tu appelles une fonction avec des arguments dont les types sont dans le namespace N, le compilateur cherche aussi dans N des surcharges correspondantes.

```cpp
namespace ft {
    struct Vec { int x, y; };
    std::ostream& operator<<(std::ostream&, const Vec&);
}

int main() {
    ft::Vec v;
    std::cout << v;       // works — ADL finds ft::operator<<
}
```

L'ADL est la raison pour laquelle `std::cout << "string"` marche — `operator<<(std::ostream&, const char*)` vit dans `std`, et le type de `std::cout` déclenche la recherche. Sans ADL, tu écrirais `std::operator<<(std::cout, "string")` partout.

---

## 10. Astuces et techniques

### 10.1 Préfixe toujours par `std::` selon la norme 42

```cpp
std::cout << "..." << std::endl;
std::string s;
std::vector<int> v;
```

Oui, c'est verbeux. Oui, ça rend le code facile à grep et sans ambiguïté.

### 10.2 Utilise un namespace de projet

Pour les projets plus gros, enveloppe ton code dans ton propre namespace :

```cpp
namespace mylib {
    class Foo { /* ... */ };
    void do_thing();
}
```

Ça te donne une barrière nette vis-à-vis des bibliothèques tierces.

### 10.3 N'imbrique pas trop

```cpp
namespace company { namespace product { namespace module { namespace impl {
    /* deeply nested code */
}}}}
```

Trois niveaux suffisent largement. Au-delà, les qualifications deviennent illisibles.

### 10.4 Namespace anonyme > `static` au niveau fichier pour du code non trivial

```cpp
// modern C++ way:
namespace { void helper(); }

// old C way:
static void helper();
```

Les deux marchent ; le namespace anonyme est préféré et marche aussi pour les types.

### 10.5 Des alias pour les longues instanciations de templates

```cpp
namespace utils {
    typedef std::map<std::string, std::vector<int> > NamedSeries;
}

utils::NamedSeries data;
```

Note l'espace dans `> >` — obligatoire en C++98 (sinon `>>` est lu comme l'opérateur de décalage à droite). Le C++11+ supprime cette contrainte.

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `'foo' was not declared in this scope` | `namespace::` ou `using` oublié | Qualifie : `ns::foo()` ou ajoute `using ns::foo;` |
| Surcharge ambiguë | Plusieurs `using namespace` ont importé le même nom | Utilise plutôt un `using` ciblé |
| Pollution du header | `using namespace std;` dans un header | Sors-le ; qualifie explicitement |
| Surprise de l'ADL — mauvais `operator<<` choisi | Plusieurs namespaces définissent le même opérateur | Ancre correctement les types ; envisage une qualification explicite |

---

## 12. Résumé visuel

```
                ┌────────────────────────────────────────┐
                │  namespace ns { … }                     │
                │                                          │
                │  named scope. names inside need ns::    │
                │  qualification from outside.            │
                └────────────────────┬─────────────────────┘
                                     │
            ┌────────────────────────┼────────────────────────┐
            ▼                        ▼                        ▼
       explicit use            using ns::name           using namespace ns
       ns::foo()                bring one name in        bring all names in
       (preferred,              (ok in .cpp,             (NEVER in headers;
        especially in           targeted)                 sparingly even
        headers)                                          in .cpp)

       open: many files contribute to one namespace.
       nested: namespace a::b — write 'a::b::name'.
       alias: namespace short = long;
       anonymous: file-local — replaces 'static' for symbols.

       std::  is the standard library namespace.
       ADL:   compiler also searches an argument's namespace
              for matching overloads.
```

---

## 13. Entraînement

1. Pourquoi `using namespace std;` dans un header est-il une mauvaise idée ? *(Il pollue chaque UT qui inclut le header ; peut entrer en collision avec les noms de l'utilisateur ; peut casser quand std ajoute de nouveaux noms.)*
2. Quelle différence entre une fonction `static` au niveau fichier et une fonction dans un namespace anonyme ? *(Fonctionnellement équivalentes ; le namespace anonyme est l'idiome C++ et marche aussi pour les types.)*
3. Qu'est-ce que l'ADL ? *(La recherche dépendante des arguments — quand tu appelles `f(x)` avec `x` d'un type du namespace N, le compilateur cherche aussi `f` dans N.)*
4. Pourquoi `std::vector<std::vector<int>>` est-il invalide en C++98 alors que `std::vector<std::vector<int> >` (avec l'espace) est valide ? *(Le C++98 lit `>>` comme l'opérateur de décalage à droite ; l'espace lève l'ambiguïté. Le C++11 corrige l'analyseur.)*
