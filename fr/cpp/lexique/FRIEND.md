# `friend` — une trappe à travers le contrôle d'accès

> 🇬🇧 [English version](../../../en/cpp/lexique/FRIEND.md)

> **En bref.** Les déclarations `friend` accordent à une fonction ou une classe précise l'accès à tes membres `private` et `protected`. L'amitié n'est **pas transitive**, **pas héritée** et **pas symétrique**. À utiliser avec parcimonie — typiquement pour les surcharges d'opérateurs non membres.

Voir aussi : [`PUBLIC_PRIVATE_PROTECTED.md`](PUBLIC_PRIVATE_PROTECTED.md) · [`OPERATOR_OVERLOADING.md`](../notions/oop/OPERATOR_OVERLOADING.md) · [`CLASS.md`](CLASS.md)

---

## 1. La motivation — `operator<<`

```cpp
class Account {
    int _balance;
public:
    Account(int b) : _balance(b) {}
};

std::ostream& operator<<(std::ostream& os, const Account& a) {
    os << "Balance: " << a._balance;        // ERROR — _balance is private
    return os;
}
```

`operator<<` ne peut pas être une fonction membre d'`Account` (l'opérande de gauche est `std::ostream`, pas `Account`). Ce doit être une fonction libre. Mais les fonctions libres ne voient pas `_balance`.

La correction :

```cpp
class Account {
    int _balance;
    friend std::ostream& operator<<(std::ostream&, const Account&);
public:
    Account(int b) : _balance(b) {}
};

std::ostream& operator<<(std::ostream& os, const Account& a) {
    return os << "Balance: " << a._balance;     // now legal
}
```

`friend` dit : « cette fonction peut nommer mes membres privés ». Ni plus, ni moins.

---

## 2. Trois formes

### 2.1 Fonction amie — déclarée dans la classe

```cpp
class Account {
    int _balance;
    friend std::ostream& operator<<(std::ostream&, const Account&);
};
```

La fonction n'est **pas** membre d'`Account`. C'est une fonction libre qui a la permission de regarder à l'intérieur.

### 2.2 Classe amie

```cpp
class Account {
    int _balance;
    friend class Bank;       // every member function of Bank can access Account's privates
};

class Bank {
public:
    void audit(const Account& a) {
        std::cout << a._balance;     // OK
    }
};
```

C'est un marteau plus lourd — *chaque* méthode de `Bank` obtient un accès complet. Utilise-le quand deux classes sont étroitement couplées (typiquement une classe et son itérateur).

### 2.3 Fonction membre amie

```cpp
class Account;                      // forward decl

class Bank {
public:
    void audit(const Account& a);
};

class Account {
    int _balance;
    friend void Bank::audit(const Account&);    // only this one method of Bank
};
```

L'option la plus chirurgicale. Accorde l'accès à une méthode précise d'une classe précise.

---

## 3. Les quatre faits sur `friend`

```
              ┌─────────────────────────────────────────────┐
              │ 1. NOT a member.                             │
              │    A friend function isn't a member of      │
              │    the granting class. No 'this' pointer.   │
              ├─────────────────────────────────────────────┤
              │ 2. NOT transitive.                           │
              │    A's friend B does not become a friend     │
              │    of B's other friends.                     │
              ├─────────────────────────────────────────────┤
              │ 3. NOT symmetric.                            │
              │    A says "B is my friend" — that's one-way.│
              │    B does not get to read A's privates      │
              │    unless A says so.                        │
              ├─────────────────────────────────────────────┤
              │ 4. NOT inherited.                            │
              │    Subclasses of A do not inherit A's       │
              │    friendships (and vice versa).            │
              └─────────────────────────────────────────────┘
```

Ces règles existent parce que l'amitié est censée être une exception délibérée et étroite — pas une porte dérobée pour un accès général.

---

## 4. Vue matérielle/compilateur

`friend` est purement un **mécanisme du système de types**, comme `private`. Le compilateur :

- Enregistre l'amitié à l'analyse.
- Saute les vérifications d'accès quand un ami nomme un membre privé/protégé.
- Ne génère **aucun code supplémentaire, aucune métadonnée, aucun coût à l'exécution**.

```
   class Account {
     int _balance;
     friend f();
   };
   void f(Account &a) { a._balance = 100; }

   compiler:
     "f names a._balance. Is f a member? no.
      Is _balance accessible to f? yes — f is a friend.
      Allow."
   
   emitted machine code: identical to a public member access.
```

---

## 5. Les deux usages corrects

### 5.1 Surcharges d'opérateurs non membres

Le cas classique :

```cpp
class Vec3 {
    float _x, _y, _z;
public:
    Vec3(float x, float y, float z) : _x(x), _y(y), _z(z) {}

    friend Vec3 operator+(const Vec3& a, const Vec3& b);
    friend std::ostream& operator<<(std::ostream& os, const Vec3& v);
};

Vec3 operator+(const Vec3& a, const Vec3& b) {
    return Vec3(a._x + b._x, a._y + b._y, a._z + b._z);
}

std::ostream& operator<<(std::ostream& os, const Vec3& v) {
    return os << '(' << v._x << ", " << v._y << ", " << v._z << ')';
}
```

Pourquoi une fonction libre ? Pour que `2.0f * vec` puisse marcher — l'opérande de gauche doit être celui qui peut être converti. Les opérateurs membres ne peuvent pas être souples sur leur opérande de gauche.

### 5.2 Types étroitement couplés — le schéma de l'itérateur

```cpp
class List {
    struct Node { int value; Node *next; };
    Node *_head;
    friend class Iterator;
public:
    class Iterator {
        Node *_node;
    public:
        Iterator(Node *n) : _node(n) {}
        int value() const { return _node->value; }
        Iterator& operator++() { _node = _node->next; return *this; }
    };

    Iterator begin() { return Iterator(_head); }
};
```

`Iterator` doit parcourir des `Node*` — qui sont privés à `List`. Faire d'`Iterator` un ami (ou, ce qui revient au même, une classe imbriquée — les types imbriqués ont automatiquement accès aux membres privés de la classe englobante) est la norme.

---

## 6. Les mauvais usages (à éviter)

### 6.1 « Je veux juste que cette fonction accède aux privés »

Si une fonction libre a régulièrement besoin de voir l'état privé, demande-toi si elle ne devrait pas être une fonction membre. `friend` est pour les cas où elle *ne peut pas* l'être (opérateurs du mauvais côté, couplage entre deux classes) — pas parce qu'écrire un accesseur semble demander trop de frappe.

### 6.2 « Rendre ami tout mon namespace »

Tu ne peux pas, et tu ne devrais pas le vouloir. L'amitié se donne nom par nom.

### 6.3 Les amitiés en masse

```cpp
class A {
    friend class B;
    friend class C;
    friend class D;        // smell
    friend class E;
    friend class F;
};
```

Si cinq classes ont besoin des entrailles, ton encapsulation est mauvaise. Refactorise — une interface partagée, une vue publique en lecture seule, etc.

---

## 7. Déclarations anticipées et amis

Si tu rends amie une classe, la classe qui accorde n'a pas besoin de connaître sa définition complète :

```cpp
class Bank;                          // forward decl is enough

class Account {
    int _balance;
    friend class Bank;
};
```

Si tu rends amie une fonction membre précise, il te faut d'abord la définition complète de la classe de ce membre :

```cpp
class Bank;                          // forward decl insufficient
void Bank::audit(const Account&);    // needs Bank's definition
```

En pratique, déclare les classes dans l'ordre des dépendances ou utilise les déclarations anticipées avec soin.

---

## 8. `friend` dans un template

```cpp
template <typename T>
class Box {
    T _value;
    friend std::ostream& operator<<(std::ostream& os, const Box<T>& b) {
        return os << b._value;       // defined inline, needs no separate forward decl
    }
};
```

C'est un schéma courant : définir l'`operator<<` ami *à l'intérieur* du corps du template. Chaque instanciation du template obtient son propre ami.

Si tu veux déclarer l'ami séparément, il faut une machinerie de templates qui devient vite compliquée — pour les modules 42, la forme inline ci-dessus suffit.

---

## 9. Astuces et techniques

### 9.1 Par défaut, pas d'ami

Chaque fois que tu dégaines `friend`, demande-toi : « est-ce que ça pourrait plutôt être un membre public ? ». Souvent, oui.

### 9.2 Les déclarations `friend` ignorent les étiquettes d'accès

```cpp
class A {
private:
    friend class B;            // works
public:
    friend class C;            // also works — same effect
};
```

Le compilateur traite les déclarations `friend` de la même façon quelle que soit la section où elles se trouvent. La convention est de les mettre en haut de la définition de la classe ou juste à côté des membres concernés, selon le style.

### 9.3 L'amitié ne s'hérite pas — dans aucun sens

```cpp
class Base { friend class Buddy; };
class Derived : public Base {};

class Buddy {
    void f(Derived &d) {
        // can access Base's privates inherited by Derived (since Buddy is Base's friend)
        // CANNOT access Derived's own privates — Derived didn't grant friendship
    }
};
```

Et :

```cpp
class A { int x; friend class B; };
class B {};
class C : public B {};               // C is NOT a friend of A
```

### 9.4 Le schéma de l'opérateur de flux à 42

```cpp
// Account.hpp
class Account {
    int _balance;
public:
    Account(int b);

    int  getBalance() const;       // public getter
};

std::ostream& operator<<(std::ostream& os, const Account& a);  // free function decl
```

```cpp
// Account.cpp
std::ostream& operator<<(std::ostream& os, const Account& a) {
    return os << "Balance: " << a.getBalance();    // uses the public getter — no friend needed
}
```

Si tu as un accesseur public, tu n'as pas besoin de `friend`. Certains évaluateurs 42 préfèrent ça — pas d'amitié, l'opérateur passe par l'interface publique.

Si tu n'as pas d'accesseur (et que tu n'en veux pas), utilise `friend`.

### 9.5 Les fonctions amies définies dans la classe restent des fonctions libres

```cpp
class Box {
    int _v;
public:
    friend bool operator==(const Box& a, const Box& b) {     // body inline
        return a._v == b._v;
    }
};
```

`operator==` n'est **pas** membre de `Box` même s'il est défini ici. Il n'est **trouvé** que par la recherche dépendante des arguments quand au moins un opérande est une `Box`. C'est correct et idiomatique.

---

## 10. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `'_x' is private` dans `operator<<` | Déclaration `friend` manquante ou mal orthographiée | Ajoute la déclaration `friend` dans la classe |
| `friend declaration ... not a member of any class` | `friend void f();` écrit hors d'une classe | L'amitié ne peut être accordée que dans une définition de classe |
| L'héritage n'accorde pas l'amitié | Tentative d'accéder aux privés de la base depuis une sous-classe qui croyait hériter de l'amitié | L'amitié ne s'hérite pas ; refactorise |
| Erreur d'édition de liens sur une fonction amie | L'ami a été déclaré mais jamais défini | Fournis la définition dans un `.cpp` (ou inline dans la classe) |

---

## 11. Résumé visuel

```
                  ┌────────────────────────────────────────┐
                  │     class Granter {                     │
                  │         int _secret;                    │
                  │                                         │
                  │         friend class Receiver;          │  ─── permission
                  │         friend void f(...);             │
                  │     };                                  │
                  └─────────────────────┬───────────────────┘
                                        │
                                        ▼
                  ┌────────────────────────────────────────┐
                  │     class Receiver {                    │
                  │         void f(Granter& g) {            │
                  │             g._secret = 42;             │  ✓ allowed
                  │         }                               │
                  │     };                                  │
                  └────────────────────────────────────────┘

                  ✗ NOT inherited      ✗ NOT transitive
                  ✗ NOT symmetric     ✗ NOT a member
```

---

## 12. Entraînement

1. Pourquoi `operator<<` pour une classe personnalisée doit-il être une fonction libre (typiquement amie) ? *(Son opérande de gauche est `std::ostream` ; la fonction ne peut pas être membre de la classe de l'utilisateur parce que `*this` serait un flux.)*
2. Si `class A { friend class B; }; class A2 : public A {};` — `A2` accorde-t-il l'amitié à `B` ? *(Non — l'amitié ne s'hérite pas.)*
3. Si `friend bool operator==(const Box&, const Box&) { ... }` est défini dans `Box`, est-il membre de `Box` ? *(Non — c'est une fonction libre. Simplement définie dans le corps de Box par commodité.)*
4. Quand un accesseur public pourrait-il éliminer le besoin de `friend` ? *(Chaque fois que la fonction amie n'a besoin que d'un accès en lecture. Accesseur public + fonction libre = pas besoin d'amitié.)*
