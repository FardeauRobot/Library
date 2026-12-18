# `this` — le pointeur caché que reçoit chaque fonction membre

> 🇬🇧 [English version](../../../en/cpp/lexique/THIS.md)

> **En bref.** `this` est un pointeur vers l'objet courant, disponible dans chaque fonction membre non statique. Le compilateur le passe comme premier argument invisible. Il est de type `T*` dans les membres normaux, `const T*` dans les membres `const`, et n'existe pas dans les membres `static`.

Voir aussi : [`CLASS.md`](CLASS.md) · [`CONST.md`](CONST.md) · [`OPERATOR_OVERLOADING.md`](../notions/oop/OPERATOR_OVERLOADING.md) · [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

---

## 1. Le modèle

Une fonction membre ressemble à une méthode, mais sous le capot c'est une fonction ordinaire qui prend l'objet par pointeur :

```cpp
class Point {
    int _x, _y;
public:
    void translate(int dx, int dy) { _x += dx; _y += dy; }
};

Point p(3, 4);
p.translate(1, 1);
```

Le compilateur réécrit en fait l'appel ainsi :

```cpp
Point__translate(&p, 1, 1);
```

Dans `translate`, `this` est le nom de ce premier paramètre caché :

```cpp
void Point::translate(int dx, int dy) {
    this->_x += dx;        // explicit — same as below
    _y += dy;              // implicit — compiler inserts this->
}
```

```
                caller                          callee
              ┌────────────┐               ┌──────────────────────┐
              │ Point p    │               │ translate(this, dx, dy)
              │  _x = 3    │ ── &p ──►    │   this points at p
              │  _y = 4    │               │   dx = 1, dy = 1
              └────────────┘               │   *this._x += dx
                                            │   *this._y += dy
                                            └──────────────────────┘
```

Après l'appel : `p._x == 4`, `p._y == 5`.

---

## 2. Le type de `this`

Dans `class T` :

| Fonction membre déclarée comme… | Type de `this` |
|---|---|
| `void f()`                  | `T *` |
| `void f() const`            | `const T *` |
| `void f() volatile`         | `volatile T *` |
| `void f() const volatile`   | `const volatile T *` |
| `static void f()`           | `this` n'existe pas |

Le `const` placé après la liste des paramètres d'une fonction membre s'applique à `*this`, et à rien d'autre.

```cpp
class Box {
    int _value;
public:
    int get() const { return _value; }   // this is const Box*
    void set(int v) { _value = v; }      // this is Box*
};
```

```cpp
const Box b;
b.get();          // OK — get is const, this is const Box*
b.set(1);         // ERROR — set's this is Box*, can't bind to a const Box
```

---

## 3. Quand `this` est indispensable

### 3.1 La garde contre l'auto-affectation

```cpp
MyClass& MyClass::operator=(const MyClass& other) {
    if (this != &other) {        // are we assigning to ourselves?
        delete _data;
        _data = new int[other._size];
        std::memcpy(_data, other._data, other._size * sizeof(int));
    }
    return *this;
}
```

Sans la garde, `a = a;` ferait `delete _data` puis essaierait de copier depuis une mémoire déjà libérée — comportement indéfini.

### 3.2 Renvoyer `*this` pour enchaîner

```cpp
class Builder {
    std::string _s;
public:
    Builder& add(const std::string& part) { _s += part; return *this; }
};

Builder b;
b.add("hello").add(", ").add("world");
```

`*this` déréférence le pointeur et renvoie une référence vers l'objet lui-même. Renvoyer par référence (pas par valeur !) est indispensable pour l'enchaînement.

### 3.3 Distinguer un membre d'un paramètre

```cpp
class C {
    int x;
public:
    C(int x) : x(x) {}              // OK in initializer list
    void set(int x) {
        x = x;                      // BUG! both are the parameter
        this->x = x;                // OK
    }
};
```

La convention 42 du tiret bas (`_x` pour les membres) contourne entièrement le problème :

```cpp
void set(int x) { _x = x; }         // unambiguous
```

### 3.4 Passer l'objet à une fonction libre

```cpp
class Logger {
    void log() const {
        write(std::cout, *this);    // pass yourself by reference
    }
};
```

---

## 4. Vue matérielle — `this` au niveau de l'assembleur

L'ABI System V x86_64 passe le premier argument entier/pointeur dans `rdi`. Pour une fonction membre non statique, c'est `this` :

```asm
Point::translate(int, int):
        ; rdi = this (pointer to Point)
        ; esi = dx
        ; edx = dy
        mov     eax, dword ptr [rdi]        ; load this->_x
        add     eax, esi                    ; += dx
        mov     dword ptr [rdi], eax        ; store back
        mov     eax, dword ptr [rdi + 4]    ; load this->_y
        add     eax, edx                    ; += dy
        mov     dword ptr [rdi + 4], eax    ; store back
        ret
```

Le pointeur n'est qu'un registre. Il n'y a **aucun surcoût** à utiliser des fonctions membres plutôt que des fonctions libres prenant un `T*` en premier argument.

L'ABI x64 de Microsoft fait pareil avec `rcx`. L'ABI ARM64 utilise `x0`. Le schéma — le premier argument est `this` — est universel.

---

## 5. Accès aux membres via `this` — implicite vs explicite

```cpp
class C {
    int _x;
    int _y;
public:
    int sum() const {
        return _x + _y;             // implicit
        // identical to:
        // return this->_x + this->_y;
    }
};
```

Utilise `this->` explicitement quand :

- Tu dois lever l'ambiguïté avec un paramètre (`this->x = x`).
- Tu veux faire ressortir les accès aux membres dans une longue fonction (choix de style).
- Tu es dans un template qui hérite d'un autre template, et le nom dépendant a besoin de `this->` pour être trouvé (avancé — voir [`TEMPLATES.md`](../notions/advanced/TEMPLATES.md)).

Sinon, omets-le par concision.

---

## 6. `this` dans un constructeur et un destructeur

```cpp
class C {
    int _x;
public:
    C() : _x(0) {
        // this points at the partially-constructed object
        // member initialization has happened (via the init list);
        // we're now in the body
    }
    ~C() {
        // this points at the still-fully-constructed object
        // members are alive; destruction begins after the body
    }
};
```

Un piège subtil : dans le constructeur d'une classe de base, `this` *est* de type `Base*`, même si l'objet final est un `Derived*`. Appeler une fonction virtuelle depuis un constructeur ou un destructeur aiguille vers la version de la **base** — parce que la partie dérivée n'est pas encore (ou plus) construite. Voir [`POLYMORPHISM.md`](../notions/oop/POLYMORPHISM.md).

```cpp
class Animal {
public:
    Animal() { sound(); }                  // calls Animal::sound, even if 'new Dog()'
    virtual void sound() = 0;
};

class Dog : public Animal {
public:
    void sound() { /* bark */ }
};

new Dog();      // calls Animal() → Animal::sound() → undefined behavior (pure virtual)
```

La correction : ne jamais appeler de virtuelles depuis les constructeurs/destructeurs.

---

## 7. `*this` renvoie l'objet ; `this` renvoie le pointeur

```cpp
class C {
public:
    C&        ref()     { return *this; }   // by reference
    C*        ptr()     { return  this; }   // by pointer
    C         copy()    { return *this; }   // by VALUE — a copy is made!
};
```

Le troisième est un nid à bugs subtil : il renvoie une copie, pas l'original. Si tu voulais « rends-moi cet objet », tu veux presque toujours une référence (`return *this;` et un type de retour `C&`).

---

## 8. `this` ne peut pas être réaffecté

```cpp
void C::f() {
    this = something;       // ERROR — this is not an lvalue
}
```

`this` est une **prvalue pure** — une valeur, pas une variable. Tu peux l'utiliser (`this->x`, `*this`, `&*this`), mais tu ne peux pas changer ce vers quoi il pointe.

---

## 9. `this` n'existe pas dans les membres statiques

```cpp
class C {
public:
    static void s() {
        // this here     — ERROR: 'this' is unavailable for static member functions
    }
};
```

Les fonctions membres statiques ne reçoivent pas de `this` implicite. Elles agissent sur la classe, pas sur une instance.

---

## 10. Astuces et techniques

### 10.1 Renvoie toujours `*this` (pas `this`) depuis les opérateurs composés

```cpp
class C {
public:
    C& operator+=(int n) { _x += n; return *this; }
};
```

`return this` ne compilerait que si le type de retour était `C*` — et ça casse l'idiome d'enchaînement `(a += 1) += 2`.

### 10.2 Le schéma « delete this » — existe, ne t'en sers presque jamais

```cpp
class Refcounted {
    int _refs;
public:
    void release() {
        if (--_refs == 0) delete this;     // legal — but careful
    }
};
```

Après `delete this;`, la fonction ne doit plus toucher aucun membre ni appeler aucune virtuelle. Utilisé dans COM, dans certains mécanismes internes de pointeurs intelligents — jamais dans les modules 42.

### 10.3 Ne stocke pas `this` dans une structure de données à longue durée de vie

```cpp
class Logger {
public:
    Logger() { register_logger(this); }  // dangerous if Logger is on the stack —
                                          // the registry now points at a soon-to-die object
};

void f() {
    Logger l;
    do_work();    // do_work logs through 'l'
}                  // l destructed — registry now has a dangling pointer
```

### 10.4 Comparer `this` aux paramètres

```cpp
operator==(const C& other) const {
    if (this == &other) return true;       // same object → trivially equal
    return _x == other._x && _y == other._y;
}
```

Le test d'identité (`this == &other`) est peu coûteux et évite une comparaison profonde.

### 10.5 Dans les templates, `this->` peut être obligatoire

```cpp
template <typename T>
class Base {
protected:
    int _value;
};

template <typename T>
class Derived : public Base<T> {
public:
    int get() {
        return _value;          // ERROR — _value is a "dependent name"
        return this->_value;    // OK
    }
};
```

C'est l'un des rares cas où `this->` explicite est obligatoire en C++98. Voir [`TEMPLATES.md`](../notions/advanced/TEMPLATES.md).

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `'this' was not declared in this scope` | Utilisé dans un membre statique ou une fonction libre | Passe l'objet explicitement |
| `passing 'const C' as 'this' argument discards qualifiers` | Appel d'une fonction membre non const sur un objet const | Marque la fonction membre `const` |
| `cannot bind 'C' lvalue to 'C&&' rvalue reference` | Renvoi par valeur depuis `operator=` (C++11+) | Renvoie `*this` par référence, type de retour `C&` |
| Récursion infinie dans `operator=` | `*this = other` écrit dans `operator=` | Copie membre par membre, puis renvoie `*this` |

---

## 12. Résumé visuel

```
              ┌────────────────────────────────────────────────────┐
              │   p.translate(1, 2);                                │
              │                                                     │
              │      ▼  compiler rewrites as                        │
              │                                                     │
              │   Point::translate(&p, 1, 2);                       │
              │                                                     │
              │           ▲                                          │
              │           │ this                                     │
              │           │                                          │
              │       ┌───┴───┐                                      │
              │       │ Point │                                      │
              │       │ _x _y │ ← regular memory                     │
              │       └───────┘                                      │
              │                                                     │
              │   inside translate:                                 │
              │       this  is a regular pointer (rdi)              │
              │       *this is the object                           │
              │       this->_x is just a member load                │
              └────────────────────────────────────────────────────┘
```

---

## 13. Entraînement

1. Quel est le type de `this` dans `void C::f() const` ? *(`const C*`.)*
2. Pourquoi `return *this;` (avec un type de retour `C&`) est-il préféré à `return this;` pour l'enchaînement ? *(L'enchaînement exige que les expressions soient des lvalues ; une référence fonctionne, un pointeur imposerait partout la syntaxe `(b.add(...))->add(...)`.)*
3. Pourquoi appeler une fonction virtuelle depuis un constructeur pose-t-il problème ? *(`this` a le type statique de la classe du constructeur, donc les virtuelles aiguillent vers la base, pas vers la dérivée. Éventuellement UB si elle est virtuelle pure.)*
4. Peut-on appeler une fonction membre statique via `this->` ? *(Oui — `this->staticMember()` est légal. `Class::staticMember()` est préféré pour la clarté.)*
