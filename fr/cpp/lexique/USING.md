# `using` — trois rôles différents pour un seul mot-clé

> 🇬🇧 [English version](../../../en/cpp/lexique/USING.md)

> **En bref.** `using` fait **trois** choses sans rapport : (1) importer un seul nom d'un namespace dans la portée courante ; (2) importer *tout* le contenu d'un namespace (`using namespace`) ; (3) ré-exposer un membre hérité de la base dans une classe dérivée. Le `using` façon typedef du C++11 est un quatrième rôle (indisponible dans le C++98 de 42).

Voir aussi : [`NAMESPACE.md`](NAMESPACE.md) · [`TYPEDEF.md`](TYPEDEF.md) · [`INHERITANCE.md`](../notions/oop/INHERITANCE.md)

---

## 1. Rôle n°1 — la déclaration `using` (un seul nom)

```cpp
using std::cout;
using std::endl;

cout << "hello" << endl;     // unqualified now
```

Importe `std::cout` dans la portée courante. Après la ligne `using`, `cout` et `std::cout` désignent la même chose.

```
  before:                     after:
  ─────────                   ──────
  cout         → not found    cout       → std::cout
  std::cout    → found
```

### Quand l'utiliser

- Dans un `.cpp`, pour un ou deux noms très utilisés (`cout`, `endl`, `string`).
- Dans le corps d'une fonction, pour un confort local.

### Quand NE PAS l'utiliser

- Dans un header. Chaque `.cpp` qui inclut le header hérite de l'import, ce qui pollue sa portée.
- Pour des noms qui entrent en conflit avec le code local (`std::min`, `std::distance` — pièges courants).

---

## 2. Rôle n°2 — la directive `using` (namespace entier)

```cpp
using namespace std;

cout << "hi";
string s;
vector<int> v;
```

Importe **tout** `std` dans la portée courante. Rapide à taper, lent à déboguer. Les noms sont désormais tirés d'un réservoir beaucoup plus grand, et les ambiguïtés arrivent vite.

### Conseil strict pour 42

**Jamais de `using namespace std;` dans un header.** Chaque UT qui inclut le header reçoit tout le paquet.

Dans les `.cpp`, certaines normes le tolèrent, d'autres le désapprouvent. L'habitude la plus sûre : écrire `std::` explicitement.

```cpp
// 42-clean
std::cout << "..." << std::endl;
std::string s;
std::vector<int> v;
```

---

## 3. Rôle n°3 — ré-exposer un membre hérité

```cpp
class Base {
public:
    void f(int);
};

class Derived : public Base {
public:
    void f(double);    // hides Base::f(int) by name
};

Derived d;
d.f(1.0);              // OK
d.f(42);               // calls f(double), with int → double conversion
                        // does NOT call Base::f(int) anymore — it's hidden by name
```

Ajouter `using` ramène `Base::f(int)` dans la portée de Derived :

```cpp
class Derived : public Base {
public:
    using Base::f;     // pull Base::f into Derived's namespace
    void f(double);
};

Derived d;
d.f(42);               // now calls Base::f(int)
d.f(1.0);              // calls Derived::f(double)
```

C'est de la **recherche de noms**, pas de l'accès. La fonction membre resterait inaccessible si elle était `private` — `using` n'accorde pas l'accès, il amène le nom dans la portée pour que la résolution de noms le trouve.

### Cas d'usage : changer l'accès d'un membre hérité

```cpp
class Base {
public:
    void publicFn();
};

class Derived : private Base {
public:
    using Base::publicFn;     // re-promote to public in Derived
};

Derived d;
d.publicFn();                  // OK — publicFn is public in Derived now
```

C'est l'astuce classique des manuels pour exposer sélectivement des parties d'une base héritée en privé.

---

## 4. Rôle n°4 — `using` comme alternative à `typedef` (C++11+, PAS dans le C++98 de 42)

```cpp
using FnPtr  = int (*)(int);                  // C++11 — same as typedef
using IntVec = std::vector<int>;

template <typename T>                         // alias templates — typedef can't do this
using Vec = std::vector<T>;
```

Plus propre que `typedef` pour les pointeurs de fonction, et compatible avec les templates. En C++98 à 42 tu ne l'as pas ; utilise `typedef`.

---

## 5. Vue du compilateur — `using` n'est que de la recherche de noms

Les déclarations et directives `using` **ne génèrent aucun code**. Elles modifient les tables de recherche de noms du compilateur pour la portée courante :

```
   before 'using std::cout;':
       lookup 'cout'  → not found
       lookup 'std::cout' → found

   after 'using std::cout;':
       lookup 'cout'  → resolves via the using-decl to std::cout
       lookup 'std::cout' → still found
```

Le symbole réel dans le binaire ne change pas. Aucun alias au niveau de l'éditeur de liens — les deux noms pointent vers le même symbole `_ZSt4cout`.

---

## 6. Astuces et techniques

### 6.1 Hygiène des headers

Ne mets jamais de déclarations ou directives `using` au niveau namespace dans un header. Mets-les toujours dans des fonctions ou des classes — ou qualifie simplement les noms explicitement.

### 6.2 Ciblé > directive

```cpp
// preferred
using std::cout;
using std::endl;

// avoid
using namespace std;
```

Tu choisis les noms que tu utilises vraiment ; les surprises sont minimisées.

### 6.3 Dans les templates, préfère la qualification

```cpp
template <typename T>
void f(T value) {
    std::cout << value;          // explicit — no surprise from a using somewhere upstream
}
```

Les templates sont instanciés dans l'UT de l'utilisateur ; les déclarations `using` présentes au moment de l'instanciation peuvent influencer la recherche. Sois explicite.

### 6.4 Ré-exposer des opérateurs

```cpp
class Base {
public:
    Base& operator=(const Base&);
};

class Derived : public Base {
public:
    using Base::operator=;
    Derived& operator=(const Derived&);
};
```

Sans `using Base::operator=`, l'`operator=` de la classe dérivée masquerait entièrement celui hérité. Parfois tu veux les deux — `using` les ré-expose.

### 6.5 Héritage sur plusieurs niveaux

Tu peux faire un `using` d'un membre de base à travers plusieurs niveaux :

```cpp
class A { public: void f(); };
class B : public A {};
class C : public B {
public:
    using A::f;          // legal, even though f comes from grandparent
};
```

### 6.6 Pas de `using namespace` dans une classe

```cpp
class C {
    using namespace std;     // ERROR — directives are not allowed at class scope
};
```

`using namespace` ne va qu'au niveau namespace ou fonction. `using std::cout;` (une *déclaration* using, pas une directive) est autorisé au niveau classe.

---

## 7. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `'cout' was not declared in this scope` | Ni `using` ni préfixe `std::` | Soit `using std::cout;` soit `std::cout` |
| Surcharge ambiguë après `using namespace std;` | Des fonctions de std entrent en collision avec ton code | `using` ciblé ou qualification explicite |
| Fonction de la base introuvable dans Derived | Masquée par une redéfinition du même nom | `using Base::name;` pour la ré-exposer |
| `'using namespace' allowed only at namespace and function scope` | Tentative dans une classe | Passe à la forme `using std::name;` |

---

## 8. Résumé visuel

```
              ┌──────────────────────────────────────────────┐
              │   keyword: using                              │
              └────────────────────┬─────────────────────────┘
                                   │
        ┌─────────────────┬────────┴────────┬────────────────┐
        ▼                 ▼                 ▼                ▼
   using ns::name     using namespace ns   using Base::fn    using A = T;
   (declaration)      (directive)          (re-expose        (C++11 alias)
                                            inherited)
   ─────────────────  ─────────────────    ─────────────     ──────────────
   bring one name     bring all names      undo name         alternative to
   from a namespace   from a namespace     hiding when a     typedef. supports
   into scope.        into scope.          derived class     template aliases.
   targeted —         broad — avoid in     overrides only    not in C++98.
   safer.             headers.             one overload.

   using is name-lookup only. zero runtime cost. zero new symbols.
```

---

## 9. Entraînement

1. Pourquoi `using namespace std;` dans un header est-il dangereux ? *(Chaque UT qui inclut le header hérite de tout le paquet → collisions de noms, surcharges surprenantes.)*
2. Que fait `using Base::f;` dans une classe `Derived` qui définit son propre `f` ? *(Il ré-expose les surcharges de la base ; sans lui, le `f` dérivé masque le `f` de la base par son nom.)*
3. `using` est-il résolu à l'exécution ? *(Non — c'est purement de la recherche de noms à la compilation.)*
4. En C++98, peux-tu créer un alias de `std::vector<int>` avec `using` ? *(Non — c'est la syntaxe d'alias du C++11. Utilise `typedef std::vector<int> IntVec;`.)*
