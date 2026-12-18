# `explicit` — « ne convertis pas dans mon dos »

> 🇬🇧 [English version](../../../en/cpp/lexique/EXPLICIT.md)

> **En bref.** Un constructeur à un argument agit comme un **opérateur de conversion implicite** sauf si tu le marques `explicit`. Presque tous les constructeurs à un seul argument devraient être `explicit`.

Voir aussi : [`CASTS.md`](CASTS.md) · [`OPERATOR_OVERLOADING.md`](../notions/oop/OPERATOR_OVERLOADING.md) · [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

---

## 1. Le problème

```cpp
class Fixed {
    int _raw;
public:
    Fixed(int v) : _raw(v << 8) {}     // not marked explicit
};

void process(Fixed f);

process(42);                            // ← what?
```

Ce qui s'est passé : le compilateur a vu que `process` veut un `Fixed`, tu lui as donné un `int`, et il existe un constructeur à un argument `Fixed(int)`. Le compilateur a discrètement fait `Fixed(42)` pour toi — une **conversion implicite**.

Parfois c'est ce que tu veux. Souvent c'est un bug :

```cpp
std::string s(5);                       // s = ??? — actually a string of 5 NUL chars
//                                        because std::string(size_t) exists
```

---

## 2. La correction

```cpp
class Fixed {
    int _raw;
public:
    explicit Fixed(int v) : _raw(v << 8) {}
};

process(42);          // ERROR — no implicit conversion
process(Fixed(42));   // OK — explicit conversion
```

`explicit` dit : *« pour fabriquer un `Fixed` à partir d'un `int`, l'appelant doit l'écrire en toutes lettres. »*

---

## 3. Quand la conversion implicite se déclenche-t-elle ?

Partout où le compilateur peut appeler ton constructeur à un argument pour satisfaire un type :

```cpp
class S {
public:
    S(const char *);    // not explicit
};

void f(S s);

f("hi");                 // implicit: f(S("hi"))

S a = "hi";              // implicit (copy-init) — calls S(const char*)
S b("hi");               // explicit syntax (direct-init)
S c = S("hi");           // also explicit (direct-init via temporary)
```

Si le constructeur était `explicit` :

```cpp
class S {
public:
    explicit S(const char *);
};

S a = "hi";              // ERROR — copy-init forbidden
S b("hi");               // OK    — direct-init still allowed
S c = S("hi");           // OK    — direct-init via temporary
f("hi");                 // ERROR
f(S("hi"));              // OK
```

Moyen mnémotechnique : **`explicit` bloque la forme `=`, autorise la forme `()`.**

---

## 4. La chaîne de conversions

Le compilateur a le droit d'insérer **au plus une** conversion définie par l'utilisateur dans une même séquence de conversion :

```cpp
class A { public: A(int); };
class B { public: B(A); };

B b = 42;        // 42 → A → B  ?
                 // NO — that's two user-defined conversions. Rejected.

B b = A(42);     // OK — one user-defined: A → B
```

Marquer `A(int)` `explicit` empêche le premier maillon de la chaîne. Marquer `B(A)` `explicit` empêche le second.

---

## 5. La règle empirique

> **En C++98, les constructeurs à un argument devraient être `explicit` par défaut.** Retire `explicit` seulement quand la conversion implicite est l'*interface voulue*.

Cas où l'implicite *est* voulu :
- `std::string(const char *)` — tout code compte sur le fait que `"hello"` devienne une `std::string`.
- Les types enveloppes / pointeurs intelligents dont toute la raison d'être est de se comporter comme la chose enveloppée.
- Les types numériques qui imitent un type intégré (par ex. un `Fixed` qui doit se comporter comme un `float`).

Pour ta classe de module 42 moyenne ? **Toujours `explicit`.**

---

## 6. Vue matérielle et compilateur

`explicit` est purement une **indication du système de types**. Aucun coût à l'exécution, aucune métadonnée, aucune différence de code machine entre `explicit` et non explicit. Le compilateur change simplement ses règles de résolution de surcharge :

```
   call site                    overload resolution
   ─────────                    ───────────────────
   process(42);                 candidate: process(Fixed)
                                  needs:   int → Fixed
                                  source:  Fixed(int) ctor
                                  is it explicit?
                                       ┌───── yes ──→ reject this candidate
                                       └───── no  ──→ accept (cost = 1 user-defined conv)
```

Si aucun candidat ne survit → erreur de compilation. L'optimiseur ne voit jamais `explicit` ; il a disparu avant la génération de code.

---

## 7. Note C++11+ (pour le contexte, 42 utilise le C++98)

Le C++11 a étendu `explicit` aux **opérateurs de conversion** :

```cpp
class Smart {
public:
    explicit operator bool() const { return _ptr != 0; }
};

Smart s;
if (s) {}              // OK — bool conversion in a "boolean context"
bool b = s;            // ERROR
bool b = bool(s);      // OK
```

En C++98, les opérateurs de conversion (`operator T()`) ne peuvent pas être marqués explicit. C'est pourquoi la norme 42 est de les éviter ou d'utiliser l'idiome safe-bool.

---

## 8. Constructeurs à plusieurs arguments et sans argument

```cpp
class P {
public:
    P();                     // default ctor — explicit is allowed but pointless in C++98
    P(int);                  // single-arg — should be explicit
    P(int, int);             // two-arg in C++98 — never converts implicitly
                             // (but in C++11 with brace-init it CAN: P p = {1, 2};
                             //  → marking it explicit blocks copy-list-init)
};
```

En C++98, seuls les constructeurs à un argument font des conversions implicites, donc eux seuls ont besoin d'`explicit`. Un constructeur avec deux paramètres **obligatoires** ne peut pas se déclencher à partir d'une seule valeur source.

Un constructeur avec un paramètre obligatoire et les autres par défaut **compte comme un constructeur à un argument** :

```cpp
class Q {
public:
    Q(int x, int y = 0);    // can convert from int — should be explicit
};
```

---

## 9. Astuces et techniques

### 9.1 Mets `explicit` d'abord ; retire-le seulement avec une raison

Quand tu écris un nouveau constructeur à un argument, colle-lui `explicit`. Si un appelant se heurte à « no implicit conversion », vérifie s'il ne devrait pas de toute façon écrire `T(x)` explicitement — en général, si.

### 9.2 Lis le code des bibliothèques avec cette grille

```cpp
std::vector<int> v(10);          // 10 default-constructed ints — explicit ctor
std::vector<int> v = 10;         // ERROR — vector<T>(size_t) is explicit
```

La bibliothèque standard utilise `explicit` abondamment. Note où, et pourquoi.

### 9.3 Combine-le avec un paramètre référence `const`

```cpp
class Buffer {
public:
    explicit Buffer(const std::string& filename);
};

void load(const Buffer& b);

load("data.txt");                // ERROR — would need implicit string→Buffer conversion
load(Buffer("data.txt"));        // OK
```

### 9.4 Constructeur de copie explicit — presque jamais utile

```cpp
class X {
public:
    explicit X(const X&);    // legal but unusual
};

X a;
X b = a;                     // ERROR — copy-init forbidden
X c(a);                      // OK
```

Ça casse le passage par valeur et beaucoup de schémas idiomatiques. Ne le fais pas sans une raison solide.

### 9.5 Méfie-toi de `BankAccount(double)`

```cpp
class BankAccount {
public:
    BankAccount(double initialBalance);
};

void transfer(BankAccount from, BankAccount to);

transfer(100.0, account);    // implicit creates a NEW account with $100 — wrong account!
```

Ajouter `explicit` l'aurait attrapé.

---

## 10. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `conversion from 'int' to non-scalar type 'X' requested` | Tu as utilisé la forme `=` avec un constructeur `explicit` | Utilise l'initialisation directe : `X x(42);` |
| Surcharge choisie de façon surprenante | Conversion implicite via un constructeur à un argument non explicit | Marque le constructeur `explicit` |
| `more than one conversion required` | Tentative d'enchaîner deux conversions définies par l'utilisateur | Insère une conversion explicite au milieu |

---

## 11. Résumé visuel

```
              ┌───────────────────────────────────────┐
              │   class T { T(U); }     not explicit  │
              │       ▲                               │
              │       │                               │
              │   U value     ───── compiler may ──►  │
              │                       silently        │
              │                       construct T     │
              └───────────────────────────────────────┘
                              │
                              │  add 'explicit' →
                              ▼
              ┌───────────────────────────────────────┐
              │   class T { explicit T(U); }          │
              │       ▲                               │
              │       │                               │
              │   U value  ─────  compiler refuses    │
              │                   unless caller       │
              │                   writes T(value)     │
              └───────────────────────────────────────┘
```

---

## 12. Entraînement

1. Pourquoi `std::string s = "hello";` marche-t-il alors que `std::vector<int> v = 5;` échoue ? *(`std::string(const char*)` est implicite ; `std::vector<T>(size_t)` est `explicit`.)*
2. `explicit` est-il vérifié à la compilation ou à l'exécution ? *(À la compilation seulement ; `explicit` ne produit aucun code.)*
3. Pourquoi la règle empirique est-elle « rendre explicit chaque constructeur à un argument » ? *(La plupart des conversions accidentelles sont des bugs ; écrire `T(x)` au site d'appel coûte très peu ; déboguer une conversion implicite coûte cher.)*
