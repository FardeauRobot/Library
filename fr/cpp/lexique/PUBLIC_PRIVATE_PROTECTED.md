# `public` / `private` / `protected` — le contrôle d'accès

> 🇬🇧 [English version](../../../en/cpp/lexique/PUBLIC_PRIVATE_PROTECTED.md)

> **En bref.** Trois mots-clés qui étiquettent des sections d'une classe. Ils contrôlent **qui peut voir les noms des membres** à la compilation. Aucune vérification à l'exécution, aucun stockage supplémentaire, aucun ralentissement — juste une promesse côté compilateur sur qui a le droit de toucher à quoi.

Voir aussi : [`CLASS.md`](CLASS.md) · [`STRUCT.md`](STRUCT.md) · [`FRIEND.md`](FRIEND.md) · [`INHERITANCE.md`](../notions/oop/INHERITANCE.md) · [`GETTERS_SETTERS.md`](../notions/oop/GETTERS_SETTERS.md)

---

## 1. Les trois étiquettes

```cpp
class C {
public:                          // visible to everyone
    int  publicData;
    void publicFn();

protected:                       // visible to C and to derived classes
    int  protectedData;
    void protectedFn();

private:                         // visible only inside C itself
    int  privateData;
    void privateFn();
};
```

Chaque étiquette change l'accès de **tout ce qui suit** jusqu'à l'étiquette suivante. Tu peux avoir autant d'étiquettes que tu veux, dans n'importe quel ordre.

---

## 2. La matrice d'accès

```
                 │   accessed by    │ accessed by      │ accessed by
                 │   the class      │ a derived class  │ outside code
                 │   itself         │ (its subclass)   │ (a stranger)
─────────────────┼──────────────────┼──────────────────┼─────────────────
  public         │   yes            │   yes            │   yes
─────────────────┼──────────────────┼──────────────────┼─────────────────
  protected      │   yes            │   yes            │   no
─────────────────┼──────────────────┼──────────────────┼─────────────────
  private        │   yes            │   no             │   no
```

Mémorise ce tableau. Chaque erreur d'accès déroutante que tu rencontreras correspond à une de ses lignes.

---

## 3. Exemple commenté

```cpp
class Animal {
public:
    void speak() const { _doSound(); }

protected:
    virtual void _doSound() const = 0;          // pure virtual

private:
    int _hunger;                                 // base's own state
};

class Dog : public Animal {
protected:
    void _doSound() const { /* bark */ }         // OK: protected → accessible in subclass
    // can also touch... well, not _hunger (private to Animal).
};

void someoneOutside(const Animal &a) {
    a.speak();          // OK   — public
    // a._doSound();    // ERROR — protected
    // a._hunger;       // ERROR — private
}
```

---

## 4. Seulement à la compilation — ce n'est pas une frontière de sécurité

Le contrôle d'accès est appliqué **uniquement par le compilateur**. Les octets d'un membre privé sont à un décalage connu, sur la même page mémoire que tout le reste.

```cpp
class Box {
private:
    int _secret;
};

Box b;
int *p = (int*)&b;
*p = 42;            // perfectly legal; b._secret is now 42 (UB strictly speaking, but
                    //                                       portable on real compilers)
```

Donc `private` n'est **pas** une fonctionnalité de sécurité. C'est une fonctionnalité de **conception** — elle te dit « le mainteneur ne voulait pas que tu touches à ça ; si tu y mets les mains, les conséquences sont pour toi ».

```
   compile time              runtime
   ────────────              ───────
   class Box {               memory of a Box object:
     int _secret;            ┌─────────────┐
   };                        │  _secret    │   ← regular int, regular memory,
                             └─────────────┘     regular addressable.
   compiler:                                     no checks at runtime.
     "_secret" is private.
     reject any code that
     tries to name it from
     outside Box.
```

---

## 5. L'organisation d'une classe selon la norme 42

L'ordre conventionnel dans la norme 42 :

```cpp
class MyClass {
private:
    // member variables (state)
    std::string _name;
    int         _age;

public:
    // constructors / destructor first
    MyClass();
    MyClass(const std::string& name, int age);
    MyClass(const MyClass& other);
    MyClass& operator=(const MyClass& other);
    ~MyClass();

    // accessors next
    const std::string& getName() const;
    int                getAge() const;
    void               setName(const std::string& name);
    void               setAge(int age);

    // other public behavior last
    void greet() const;
};
```

Certaines bases de code l'inversent (public d'abord, private en dernier). Les deux conviennent. Choisis-en un et sois cohérent.

---

## 6. `protected` — la porte de l'héritage

`protected` est le *moins courant* des trois. Utilise-le quand une classe dérivée doit lire ou modifier directement une partie de l'état de la base :

```cpp
class Animal {
protected:
    std::string _type;          // the type identifier — set by subclass

public:
    Animal() : _type("Animal") {}
    virtual ~Animal() {}
    const std::string& getType() const { return _type; }
};

class Dog : public Animal {
public:
    Dog() { _type = "Dog"; }    // protected access — OK
};
```

Si `_type` était privé, `Dog` aurait besoin d'un mutateur sur `Animal` — parfois c'est la bonne réponse, parfois c'est du travail pour rien. Décide au cas par cas.

### Règle empirique

- `private` d'abord. La plupart des membres.
- `protected` seulement quand une sous-classe en a clairement besoin.
- `public` pour le contrat de la classe.

Une classe où tout est `protected` est suspecte ; tu as rendu l'interface d'héritage aussi large que l'interface publique.

---

## 7. Accès à l'héritage — `class D : public B` vs `class D : private B`

Il y a un **second** axe où apparaissent ces mots-clés : le spécificateur d'héritage.

```cpp
class B { public: void f(); protected: void g(); private: void h(); };

class Pub  : public    B { /* … */ };       // standard "is-a" inheritance
class Prot : protected B { /* … */ };       // rare
class Priv : private   B { /* … */ };       // "implemented in terms of"
```

Ce qui change pour **la classe dérivée elle-même** : rien — les membres `private` de `B` restent inaccessibles depuis `Pub`, `Prot` ou `Priv`.

Ce qui change pour **le reste du monde qui regarde la classe dérivée** :

| Héritage | `B::f` (public) devient… | `B::g` (protected) devient… | `B::h` (private) devient… |
|---|---|---|---|
| `: public B`    | public dans la dérivée    | protected dans la dérivée    | inaccessible |
| `: protected B` | protected dans la dérivée | protected dans la dérivée    | inaccessible |
| `: private B`   | private dans la dérivée   | private dans la dérivée      | inaccessible |

L'héritage `public` est le **seul** qui modélise « est-un ». Utilise-le pour le polymorphisme ; les autres sont avancés/inhabituels.

Les modules 42 utilisent presque exclusivement `: public Base`. Fais pareil.

---

## 8. `friend` passe outre l'accès (en bref)

Une déclaration `friend` dans la classe A dit : « cette fonction ou classe peut accéder à mes membres privés/protégés ». Voir [`FRIEND.md`](FRIEND.md).

```cpp
class Account {
    int _balance;
    friend std::ostream& operator<<(std::ostream&, const Account&);
};
```

`friend` est le seul moyen légal de donner à un nom extérieur l'accès à un état privé.

---

## 9. Vue matérielle/compilateur — ce que ces mots-clés génèrent vraiment

Rien.

```
   class A { public:    int x; };
   class B { private:   int x; };

   sizeof(A) == sizeof(B) == 4
   the layout, alignment, and code generated for A and B are identical.
   the compiler simply REFUSES to compile certain access expressions
   for B that it ACCEPTS for A.
```

Aucune métadonnée par objet, aucun champ supplémentaire, aucune vérification à l'exécution. Application pure par le système de types.

---

## 10. Astuces et techniques

### 10.1 `private` par défaut

Rends les membres privés ; expose-les via des fonctions membres `public` si besoin. C'est l'encapsulation en une phrase. Ajouter de l'accès plus tard ne coûte rien ; en retirer est un changement cassant.

### 10.2 Garde une surface publique réduite

Une classe est plus facile à maintenir quand ses méthodes publiques sont peu nombreuses et bien nommées. Si tu te retrouves à écrire `getX/setX` pour chaque membre, demande-toi si les données ne devraient pas être enveloppées autrement — passer une struct, renvoyer une copie, etc. (Voir [`GETTERS_SETTERS.md`](../notions/oop/GETTERS_SETTERS.md).)

### 10.3 Les sections peuvent se répéter

```cpp
class C {
public:    void f();
private:   int  _a;
public:    void g();           // legal — but readers prefer one section each
private:   int  _b;
};
```

Évite ça selon la norme 42. Une section `private:`, une section `public:`, dans un ordre cohérent.

### 10.4 Le `public:` est implicite pour une `struct`

```cpp
struct S {
    int x;            // public — no label needed
};
```

Tu peux quand même ajouter `private:` et `protected:` dans une struct si tu veux un état caché.

### 10.5 Les classes déclarées à l'avance n'ont pas d'info d'accès

```cpp
class C;            // forward decl
C *p;               // OK
p->member;          // ERROR — type is incomplete; can't check access
```

Il te faut la définition complète avant que les vérifications d'accès s'appliquent.

### 10.6 La « loi de Déméter » — ne traverse pas les accesseurs

```cpp
// C++ smell:
phonebook.getContact(0).getAddress().getZip();   // exposing chains of internals

// better:
phonebook.zipOfContact(0);                       // a single intent-revealing method
```

Quand une méthode n'existe que pour alimenter une autre méthode, demande-toi si la chaîne ne peut pas se réduire à une seule opération.

### 10.7 Les bugs de contrôle d'accès sont souvent des bugs de conception

Si tu es tenté d'écrire `friend` pour une fonction de *ton propre* code (pas pour `operator<<` etc.), prends du recul : la fonction devrait peut-être être membre, ou les données exposées via une autre abstraction.

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `'x' is private within this context` | Accès à un membre privé depuis l'extérieur | Ajoute un accesseur/mutateur ou un `friend` |
| `'x' is protected within this context` | Accès à un membre protégé depuis l'extérieur (appelant non dérivé) | Si l'accès est nécessaire, demande-toi pourquoi ; sinon ajoute un accesseur |
| Surprise du découpage : les champs propres à la dérivée disparaissent après copie vers la base | (Pas lié à l'accès, mais voisin) | Passe par référence, ou utilise un clonage virtuel |
| `cannot access private member declared in base class` après `class D : private B` | Les membres de B ne sont pas exposés via l'interface publique de D | Utilise `: public B`, ou écris dans D des fonctions publiques qui relaient |

---

## 12. Résumé visuel

```
                ┌──────────────────────────────────────────┐
                │  class C {                                │
                │     private:    /* internal only */       │
                │                                            │
                │     protected:  /* + subclasses */        │
                │                                            │
                │     public:     /* + everyone */          │
                │  };                                        │
                └─────────────────────┬──────────────────────┘
                                      │
                ┌─────────────────────┼─────────────────────┐
                ▼                     ▼                     ▼
            visibility            inheritance         no runtime
            of members            mode                cost
            ──────────            ──────────          ──────────
            who can name          how members         enforced at
            X::y in code          look from           compile time
                                  outside the         only.
                                  derived class       memory layout
                                                      is unchanged.
```

---

## 13. Entraînement

1. Pourquoi `private` n'est-il pas une frontière de sécurité ? *(Il est appliqué à la compilation ; les octets restent en mémoire ordinaire et accessibles via des casts.)*
2. Quel mode d'héritage correspond à « est-un » ? *(Public.)*
3. Pourquoi changer `class C` en `struct C` modifie-t-il le sens du code qui utilise les membres de `C` ? *(L'accès par défaut change — ce qui était `private` dans une `class` devient `public` dans une `struct`.)*
4. Peux-tu avoir `private:` puis `public:` puis `private:` à nouveau ? *(Légal, mais mauvais style.)*
