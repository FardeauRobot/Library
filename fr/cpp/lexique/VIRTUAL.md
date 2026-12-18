# `virtual` — le mot-clé qui fait marcher le polymorphisme

> 🇬🇧 [English version](../../../en/cpp/lexique/VIRTUAL.md)

> **En bref.** `virtual` active l'**aiguillage dynamique** : la fonction appelée dépend du type de l'objet à l'exécution, pas du type statique de la variable. Le mécanisme est la **vtable** — un tableau de pointeurs de fonctions par classe, chaque objet polymorphe portant un vptr caché.

Voir aussi : [`POLYMORPHISM.md`](../notions/oop/POLYMORPHISM.md) · [`INHERITANCE.md`](../notions/oop/INHERITANCE.md) · [`CASTS.md`](CASTS.md) · [`CPP04.md`](../projets/modules/CPP04.md)

---

## 1. Le problème que résout `virtual`

```cpp
class Animal {
public:
    void sound() const { std::cout << "generic noise\n"; }
};

class Dog : public Animal {
public:
    void sound() const { std::cout << "woof\n"; }      // hides Animal::sound
};

void make(const Animal& a) { a.sound(); }              // what does this call?

Dog d;
make(d);            // prints "generic noise" — WRONG
```

Sans `virtual`, l'appel `a.sound()` est aiguillé **selon le type statique de `a`** — c'est-à-dire `Animal&`. Le compilateur émet un appel direct à `Animal::sound`. Même si l'objet réel est un `Dog`, la redéfinition est ignorée.

Ajoute un mot-clé :

```cpp
class Animal {
public:
    virtual void sound() const { std::cout << "generic noise\n"; }
};

Dog d;
make(d);            // prints "woof" — CORRECT
```

Maintenant l'appel est aiguillé **à l'exécution** selon le type dynamique de `*a`.

---

## 2. Le mécanisme — vtable + vptr

### 2.1 Une vtable par classe

Pour chaque classe ayant au moins une fonction virtuelle, le compilateur construit une **vtable** — un tableau de pointeurs de fonctions, un par fonction virtuelle :

```
   Animal's vtable:
   ┌────────────────────────────────────┐
   │  [0] &Animal::sound                │
   │  [1] &Animal::~Animal              │
   └────────────────────────────────────┘

   Dog's vtable (inherits from Animal):
   ┌────────────────────────────────────┐
   │  [0] &Dog::sound          ← overrides
   │  [1] &Dog::~Dog           ← overrides
   └────────────────────────────────────┘
```

L'ordre des cases est le même dans la dérivée et dans la base — c'est ce qui permet un aiguillage en O(1).

### 2.2 Un vptr par objet

Chaque objet d'une classe polymorphe porte un pointeur caché vers la vtable de sa classe. En général, ce sont les **8 premiers octets** (en 64 bits) de l'objet :

```
   Animal a;                  Dog d;
   ┌──────────────────┐       ┌──────────────────────────┐
   │ vptr → Animal vt │       │ vptr → Dog vt            │
   ├──────────────────┤       ├──────────────────────────┤
   │ (Animal members) │       │ (Animal members)         │
   └──────────────────┘       │ (Dog members)            │
                              └──────────────────────────┘
```

```cpp
sizeof(Animal);        // 8 (vptr) + members
sizeof(Dog);           // 8 (vptr) + Animal members + Dog members
```

Une classe sans aucune virtuelle n'a **pas de vptr** — `sizeof` ne reflète que les données membres.

### 2.3 La séquence d'aiguillage

```cpp
Animal *p = new Dog();
p->sound();
```

Ce qu'émet le compilateur, conceptuellement :

```asm
   mov rax, [p]            ; load object pointer
   mov rbx, [rax]          ; load vptr (first 8 bytes of object)
   mov rcx, [rbx + 0]      ; load slot 0 of vtable (sound)
   call rcx
```

```
   p              object       vtable           function
   ───            ──────       ──────           ────────
   ptr ──► [vptr | ...] ──► [sound, ~Dog] ──► Dog::sound  ── runs
```

Trois chargements de pointeurs + un appel indirect. Dans les micro-benchmarks, c'est quelques cycles plus lent qu'un appel direct. Dans du vrai code, la différence est généralement noyée dans tout le reste (défauts de cache, prédiction de branchement, le travail réel).

---

## 3. Le constructeur positionne le vptr — c'est pourquoi les virtuelles ne s'aiguillent pas dans les constructeurs

Quand tu fais `new Dog()` :

```
   1. Memory is allocated.
   2. Animal's constructor runs. The vptr is set to Animal's vtable.
      ← if you call a virtual now, it dispatches to Animal's version
   3. Dog's constructor runs. The vptr is updated to Dog's vtable.
      ← from this point on, virtual calls dispatch to Dog's overrides
   4. Construction complete.
```

Donc dans le constructeur d'`Animal`, `this->sound()` va vers `Animal::sound`, **pas** `Dog::sound`. Le Dog n'est pas encore construit — appeler sa méthode accéderait à un état de Dog non initialisé.

Pareil dans les destructeurs, en ordre inverse : quand `~Dog` se termine et que `~Animal` commence, le vptr est remis sur celui d'`Animal` — les appels virtuels vont vers `Animal`.

Règle : **n'appelle jamais de virtuelles depuis les constructeurs ou les destructeurs.**

---

## 4. La virtuelle pure — les classes abstraites

```cpp
class Shape {
public:
    virtual double area() const = 0;     // pure virtual: no implementation here
    virtual ~Shape() {}                  // virtual dtor — important!
};
```

Le `= 0` fait de `Shape` une **classe abstraite**. Tu ne peux pas l'instancier directement :

```cpp
Shape s;             // ERROR — cannot allocate an object of abstract type
Shape *p = ...;      // OK — pointer to abstract is fine
Shape& r = ...;      // OK
```

Les sous-classes doivent redéfinir la virtuelle pure pour devenir concrètes :

```cpp
class Circle : public Shape {
    double _r;
public:
    Circle(double r) : _r(r) {}
    double area() const { return 3.14159 * _r * _r; }    // override
};

Circle c(5);          // OK — Circle is concrete
Shape *p = new Circle(5);
p->area();            // dispatched to Circle::area
delete p;             // calls Shape::~Shape virtually → Circle::~Circle first
```

Une virtuelle pure *peut* avoir une implémentation :

```cpp
class Shape {
public:
    virtual double area() const = 0;
};
double Shape::area() const { return 0; }    // legal — but still pure virtual

class FlatShape : public Shape {
public:
    double area() const { return Shape::area(); }    // can call the base impl
};
```

Rare mais utile pour un comportement par défaut partagé.

---

## 5. Le destructeur virtuel — non négociable pour les bases polymorphes

```cpp
class Base {
public:
    ~Base() {}        // NOT virtual
};

class Derived : public Base {
    int *_data;
public:
    Derived() : _data(new int[100]) {}
    ~Derived() { delete[] _data; }
};

Base *p = new Derived();
delete p;             // calls only Base::~Base — Derived::~Derived skipped
                      // _data leaks. UB strictly.
```

Rends toujours le destructeur virtuel dans toute classe destinée à être héritée de façon polymorphe :

```cpp
class Base {
public:
    virtual ~Base() {}
};

delete p;             // dispatches via vtable: ~Derived runs, then ~Base. OK.
```

Si une classe a la moindre fonction virtuelle, donne-lui un destructeur virtuel. Le coût est le même vptr que tu as déjà.

---

## 6. Les mots-clés `override` et `final` (C++11+, pas dans le C++98 de 42)

Le C++11 les a ajoutés pour la sûreté. Indisponibles en mode C++98 à 42, mais bons à connaître pour la suite :

```cpp
class Dog : public Animal {
public:
    void sound() const override;          // compiler verifies it actually overrides
    void sound() final;                   // no further overrides allowed in subclasses
};
```

En C++98, tu n'as pas cette détection de fautes de frappe. Fais attention aux signatures (un `const` mal placé crée une *nouvelle* virtuelle au lieu de redéfinir).

---

## 7. La décision aiguillage statique vs dynamique

```cpp
Animal a;
Dog d;
Animal *p = &d;
Animal &r = d;
Animal v = d;            // SLICED — copies only the Animal part

a.sound();          // static: Animal::sound (a is Animal)
d.sound();          // static: Dog::sound (compile-time resolves to derived)
p->sound();         // dynamic: Dog::sound (vtable lookup)
r.sound();          // dynamic: Dog::sound (vtable lookup)
v.sound();          // static: Animal::sound (v is a sliced Animal)
```

**Le polymorphisme ne passe que par les pointeurs et les références.** Le passage par valeur d'un type de base tranche la partie dérivée — le vptr est écrasé par celui de la base pendant la copie, et l'aiguillage aboutit à la base.

```
   Dog d;                 Animal v = d;
   ┌──────────────┐       ┌────────────────┐
   │ vptr → Dog   │       │ vptr → Animal  │  ← overwritten during copy
   │ animalState  │       │ animalState    │
   │ dogState     │       └────────────────┘
   └──────────────┘       (dogState dropped)
```

C'est le **tranchage** (slicing). Presque toujours un bug. Passe les objets polymorphes par `*` ou `&`.

---

## 8. Plusieurs virtuelles — disposition de la vtable

```cpp
class Shape {
public:
    virtual void draw() const;
    virtual double area() const;
    virtual void scale(double f);
    virtual ~Shape();
};

class Circle : public Shape { /* overrides all three */ };
```

```
   Shape's vtable:                      Circle's vtable:
   ┌─────────────────────┐              ┌─────────────────────┐
   │ [0] Shape::draw     │              │ [0] Circle::draw    │
   │ [1] Shape::area     │              │ [1] Circle::area    │
   │ [2] Shape::scale    │              │ [2] Circle::scale   │
   │ [3] Shape::~Shape   │              │ [3] Circle::~Circle │
   └─────────────────────┘              └─────────────────────┘
```

L'ordre des cases est conservé dans toute la hiérarchie — c'est ainsi qu'un `Shape*` peut faire une recherche en O(1) quelle que soit la classe dérivée réelle.

---

## 9. Héritage multiple et diamant — les vtables se compliquent

Quand une classe hérite de deux bases ayant chacune leur vtable, elle a **plusieurs vptr** — un par sous-objet de base. L'aiguillage devient plus complexe (thunks, « ajustements de this »). Le problème du diamant (une classe qui hérite indirectement deux fois de la même base) fait intervenir l'héritage `virtual` — un autre usage du mot-clé. Voir [`INHERITANCE.md`](../notions/oop/INHERITANCE.md).

Pour les hiérarchies à héritage simple de 42, tu n'as pas à t'en soucier. Mais sache que « virtual » a un *second* sens quand il s'applique à une classe de base :

```cpp
class A {};
class B : virtual public A {};       // 'virtual' inheritance: A is shared in diamonds
class C : virtual public A {};
class D : public B, public C {};     // only ONE A in D, not two
```

C'est une fonctionnalité différente des fonctions virtuelles, malgré le mot-clé partagé.

---

## 10. Astuces et techniques

### 10.1 Le mot-clé `virtual` n'est nécessaire qu'une fois — dans la base

```cpp
class A {
public: virtual void f();
};
class B : public A {
public: void f();              // automatically virtual — override
};
class C : public B {
public: void f();              // automatically virtual — override
};
```

Tu peux répéter `virtual` sur les redéfinitions pour la clarté, c'est sans danger. En C++11+, `override` rend l'intention évidente.

### 10.2 Ne rends pas toutes les fonctions virtuelles

`virtual` a des coûts :
- La vtable + le vptr.
- Un appel indirect (impossible à insérer en ligne sauf si le compilateur prouve le type dynamique).
- Un défaut de cache au premier chargement de la vtable.

Rends une fonction virtuelle quand on *s'attend* à ce que les sous-classes la redéfinissent. Sinon, laisse-la concrète.

### 10.3 Appeler la version de la base

```cpp
class Dog : public Animal {
public:
    void sound() const {
        Animal::sound();             // explicit base call
        std::cout << " — and woof!\n";
    }
};
```

Utile pour empiler des comportements (chaînes de constructeurs, enrichir une implémentation de base).

### 10.4 Le destructeur virtuel pur — le cas inhabituel

```cpp
class Base {
public:
    virtual ~Base() = 0;          // pure virtual destructor
};
Base::~Base() {}                  // STILL needs a body!
```

Pourquoi un corps ? Parce que le destructeur dérivé appellera le destructeur de la base, qui doit exister. `= 0` ne fait que marquer Base comme abstraite ; le corps reste nécessaire.

C'est l'astuce standard pour rendre une classe abstraite sans lui donner de fonction membre abstraite.

### 10.5 Attention aux signatures qui ne correspondent pas

```cpp
class Animal {
public:
    virtual void sound() const;
};

class Dog : public Animal {
public:
    void sound();                 // NOT an override — missing const!
};                                 // creates a new virtual function in Dog,
                                   // doesn't override Animal::sound
```

En C++11, utilise `override` ; en C++98, sois juste prudent. Une signature mal tapée est un bug silencieux.

### 10.6 Inspecter une vtable

Pas de façon *standard*, mais des outils aident :

```bash
$ g++ -fdump-class-hierarchy a.cpp
```

Ça affiche la disposition, contenu de la vtable compris. Sers-t'en pour apprendre ce que fait vraiment ton compilateur.

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| Tranchage — les méthodes dérivées ne sont pas appelées | Passé/copié par valeur | Passe par référence ou par pointeur |
| Fuite mémoire — destructeur dérivé sauté | Destructeur de la base non virtuel | Rends `~Base()` virtuel |
| `cannot allocate object of abstract class type` | Tentative d'instancier une classe aux virtuelles pures non implémentées | Redéfinis chaque virtuelle pure, ou utilise une sous-classe concrète |
| `pure virtual method called` (à l'exécution) | Virtuelle appelée depuis un constructeur/destructeur | N'appelle pas de virtuelles depuis le constructeur/destructeur |
| Non-redéfinition subtile : la « redéfinition » dérivée ne se déclenche pas | Signature différente (const, paramètres, type de retour) | Compare soigneusement les déclarations de la base et de la dérivée |

---

## 12. Résumé visuel

```
                  ┌──────────────────────────────────────┐
                  │   keyword: virtual                    │
                  └─────────────────┬────────────────────┘
                                    │
            ┌───────────────────────┼───────────────────────┐
            ▼                       ▼                       ▼
       virtual function        pure virtual           virtual base
       (dynamic dispatch)      (= 0, abstract)        (diamond resolution
                                                       in multiple inheritance)
            │                       │                       │
            ▼                       ▼                       ▼
       vtable + vptr           class is abstract:      shared base subobject
       per-class table         cannot instantiate;     in multi-inheritance
       per-object pointer      subclasses must         hierarchies. one of A,
                              implement to be          not two.
                              concrete.

    Object memory:
       ┌──────────────────────────────┐
       │  vptr  ──► class vtable      │  ← 8 bytes overhead per polymorphic object
       │  data members (in order)     │
       └──────────────────────────────┘

    Always:
       virtual base destructor when designing for inheritance.
       no virtual calls from ctor/dtor.
       pass polymorphic objects by ref/ptr (no slicing).
```

---

## 13. Entraînement

1. Pourquoi `Animal a = dog;` affiche-t-il « generic noise » même quand `Dog::sound` est virtuelle ? *(Tranchage — `a` est un nouvel objet Animal avec le vptr d'Animal.)*
2. Quel est le coût d'un appel de fonction virtuelle par rapport à un appel non virtuel ? *(Un chargement mémoire de plus (recherche dans la vtable) + un appel indirect. Généralement négligeable ; peut empêcher l'insertion en ligne.)*
3. Pourquoi une classe de base polymorphe doit-elle avoir un destructeur virtuel ? *(Sinon `delete base_ptr` sauterait le destructeur dérivé → fuite/UB.)*
4. Pourquoi un appel virtuel depuis un constructeur ne s'aiguille-t-il pas vers la classe dérivée ? *(Le vptr pointe sur la table de la classe de base pendant la construction de la base ; la partie dérivée n'est pas encore construite.)*
