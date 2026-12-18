# `typeid` — demander à l'exécution : « quel est le type de cet objet ? »

> 🇬🇧 [English version](../../../en/cpp/lexique/TYPEID.md)

> **En bref.** `typeid(expr)` renvoie une référence vers un `std::type_info` qui identifie le type. Pour les types polymorphes accédés via un pointeur/une référence de base, la réponse est le **type dynamique**. Pour tout le reste, c'est le **type statique** calculé à la compilation.

Voir aussi : [`VIRTUAL.md`](VIRTUAL.md) · [`CASTS.md`](CASTS.md) · [`POLYMORPHISM.md`](../notions/oop/POLYMORPHISM.md)

---

## 1. La forme

```cpp
#include <typeinfo>

int x = 0;
const std::type_info& ti = typeid(x);
std::cout << ti.name();              // implementation-defined string, e.g. "i" for int

std::cout << (typeid(x) == typeid(int));     // 1 (true)
std::cout << (typeid(x) == typeid(double));  // 0 (false)
```

Toujours `#include <typeinfo>`. Le résultat est une référence vers un objet `std::type_info` — comparable, mais ni copiable ni constructible.

---

## 2. Type statique vs type dynamique

```cpp
class Animal { public: virtual ~Animal() {} };
class Dog : public Animal {};

Animal *p = new Dog();
typeid(*p);                  // typeid of Dog — DYNAMIC type, because Animal is polymorphic
typeid(p);                   // typeid of Animal* — STATIC type of the pointer

Animal a;
typeid(a);                   // typeid of Animal — DYNAMIC == STATIC

Animal &r = *p;
typeid(r);                   // typeid of Dog — DYNAMIC for polymorphic ref
```

Règle :

```
   if expr is a glvalue (lvalue or non-temporary) of polymorphic class type
       → dynamic type (looks at vptr at runtime)
   else
       → static type (computed at compile time)
```

**Classe polymorphe** = une classe avec au moins une fonction virtuelle. Si ta classe n'a pas de virtuelles, `typeid` donne toujours le type statique.

---

## 3. Exemple commenté

```cpp
class Shape {
public:
    virtual ~Shape() {}
};
class Circle    : public Shape {};
class Square    : public Shape {};

Shape *shapes[3];
shapes[0] = new Circle();
shapes[1] = new Square();
shapes[2] = new Shape();

for (int i = 0; i < 3; i++) {
    if      (typeid(*shapes[i]) == typeid(Circle))  std::cout << "circle\n";
    else if (typeid(*shapes[i]) == typeid(Square))  std::cout << "square\n";
    else                                             std::cout << "shape\n";
}
```

Sortie :
```
circle
square
shape
```

`typeid(*shapes[i])` passe par le vptr pour trouver le type dynamique. Avec une Shape non polymorphe, les trois afficheraient « shape ».

---

## 4. Vue matérielle/exécution — la vtable transporte le `type_info`

Pour les classes polymorphes, le compilateur attache *à la vtable* un pointeur vers le `std::type_info` du type :

```
   Circle's vtable:
   ┌──────────────────────────┐
   │  &Circle's type_info     │  ← typeid(circle) reads this
   │  &Circle::~Circle        │
   │  &Circle::draw           │
   │  ...                     │
   └──────────────────────────┘

   Square's vtable:
   ┌──────────────────────────┐
   │  &Square's type_info     │
   │  &Square::~Square        │
   │  ...                     │
   └──────────────────────────┘
```

Donc `typeid(*p)` pour un `p` polymorphe fait :

```
   1. Load vptr from *p (one memory read).
   2. Read the type_info pointer from the vtable (one memory read).
   3. Return reference to the type_info.
```

Pour les types non polymorphes, `typeid(x)` est purement de la compilation — le compilateur connaît le type statique et insère une référence vers un objet `type_info` fixe.

L'objet `type_info` lui-même est une globale, construite au démarrage du programme, avec une adresse unique par type. C'est pourquoi `==` entre deux références `type_info` n'est qu'une comparaison de pointeurs — rapide.

---

## 5. `name()` — dépendant de l'implémentation

```cpp
typeid(int).name();              // "i" (gcc/clang Itanium ABI), "int" (MSVC)
typeid(std::string).name();      // a long mangled string on gcc
```

`name()` renvoie un `const char*` choisi par l'implémentation — typiquement le nom décoré. Pour une forme lisible sur gcc/clang, utilise `c++filt` :

```bash
$ ./prog | c++filt -t
```

Ou `abi::__cxa_demangle` dans le programme. Ni portable, ni standardisé.

Utilise `name()` pour le débogage seulement. Pour comparer des types, utilise `operator==` :

```cpp
if (typeid(x) == typeid(int)) { ... }
```

---

## 6. `typeid` et les exceptions

`typeid` peut lancer deux exceptions :

### 6.1 `std::bad_typeid` — déréférencement d'un pointeur nul

```cpp
Shape *p = 0;
typeid(*p);              // throws std::bad_typeid (only when *p is polymorphic)
```

Si l'opérande est le déréférencement polymorphe d'un pointeur nul, tu obtiens `std::bad_typeid`. Pour les types non polymorphes, `typeid(*p)` ne déréférence pas vraiment (c'est une recherche statique) — mais le standard dit quand même que le comportement est indéfini ; en pratique, la plupart des compilateurs ne lancent rien.

### 6.2 `std::bad_cast`

Pas directement de `typeid` — de `dynamic_cast`. Voir [`CASTS.md`](CASTS.md).

---

## 7. `typeid` vs `dynamic_cast`

```cpp
Animal *p = ...;
if (typeid(*p) == typeid(Dog)) {
    // it IS exactly a Dog
    Dog *d = static_cast<Dog*>(p);
}

if (Dog *d = dynamic_cast<Dog*>(p)) {
    // it IS a Dog or something derived from Dog
}
```

- `typeid` vérifie l'égalité **exacte** des types.
- `dynamic_cast` vérifie la **convertibilité** (marche aussi pour les classes dérivées).

Utilise `dynamic_cast` pour demander « est-ce un Dog ou quelque chose qui dérive de Dog ? ». Utilise `typeid` pour demander « est-ce *exactement* un Dog ? ».

En pratique : `dynamic_cast` est l'outil préféré. `typeid` pour identifier un type est plus rare.

---

## 8. Astuces et techniques

### 8.1 Inclus toujours `<typeinfo>`

Oublier l'include est la cause n°1 des erreurs « `type_info` is not a member of `std` ».

### 8.2 Utilise-le pour déboguer, pas pour le flot de contrôle

```cpp
// debugging:
std::cout << "got a: " << typeid(*ptr).name() << '\n';

// control flow:
if (typeid(*ptr) == typeid(Dog)) { ... }     // brittle — adds new types and you forget to update
```

Si tu aiguilles selon le type, demande-toi si une fonction virtuelle ne ferait pas mieux le travail.

### 8.3 Le RTTI peut être désactivé — sache-le

g++ a `-fno-rtti` pour ne pas émettre de type_info. Certaines bases de code embarquées le font pour gagner de la place. Si le RTTI est désactivé, `typeid` et `dynamic_cast` peuvent ne pas marcher ou donner des infos limitées. Les builds standard de 42 gardent le RTTI activé.

### 8.4 Comparer entre unités de traduction

Les objets `type_info` sont uniques par type **au sein d'un programme** — mais si ton programme charge des bibliothèques dynamiques (.so, .dll), chaque bibliothèque peut avoir sa propre copie du même `type_info`. Comparer par pointeur peut donner de faux négatifs. Le standard fournit `before()` pour l'ordonnancement et recommande de comparer via `==`/`!=`, que l'implémentation doit faire marcher entre bibliothèques sur la plupart des plateformes.

Pour les modules 42 (un seul binaire, pas de dlopen), c'est sans objet.

### 8.5 type_info n'est pas copiable

```cpp
std::type_info ti = typeid(int);    // ERROR
std::type_info &ref = typeid(int);  // OK — bind a reference
```

Stocke-le toujours par référence (ou pointeur vers const), jamais par valeur.

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `'type_info' is not a member of 'std'` | `#include <typeinfo>` manquant | Ajoute l'include |
| `typeid(*p)` a renvoyé le type statique | La classe n'a pas de fonction virtuelle | Ajoute un destructeur virtuel (ou n'importe quelle fonction virtuelle) — nécessaire pour la rendre polymorphe |
| `name()` surprenant, comme `"i"` au lieu de `"int"` | Dépend de l'implémentation ; gcc/clang utilisent des noms décorés | Décode seulement pour l'affichage ; utilise `==` pour comparer |
| `bad_typeid` lancée | Pointeur nul déréférencé dans un typeid polymorphe | Vérifie d'abord la nullité |

---

## 10. Résumé visuel

```
              ┌──────────────────────────────────────────────┐
              │    typeid(expr)                              │
              │      → const std::type_info&                  │
              │                                                │
              │    polymorphic glvalue → dynamic type         │
              │    everything else      → static type         │
              └────────────────────┬───────────────────────┘
                                   │
              ┌────────────────────┼─────────────────────────┐
              ▼                    ▼                         ▼
       == comparison           .name()                   storage
       ─────────────           ────────                   ───────
       fast pointer            implementation-           type_info objects
       comparison.             defined string            live in static memory
       use to ask "is          (mangled on gcc).         per type. vtable
       this exactly type X?"   for debugging only.       carries the pointer
                                                          for polymorphic types.

       must #include <typeinfo>.
       compare pointers via reference: const std::type_info&.
       throws bad_typeid on null polymorphic deref.
```

---

## 11. Entraînement

1. Pourquoi `typeid(*p)` pour `Animal *p = new Dog();` vaut-il Dog quand Animal a un destructeur virtuel, et Animal sinon ? *(Les types polymorphes utilisent le vptr pour trouver le type dynamique à l'exécution ; les non polymorphes utilisent le type statique connu à la compilation.)*
2. Que renvoie `typeid(int).name()` ? *(Dépend de l'implémentation — sur gcc/clang c'est `"i"` ; sur MSVC c'est `"int"`. Ne compte pas sur le format.)*
3. Quand `typeid` est-il moins utile que `dynamic_cast` ? *(Quand tu veux savoir « est-ce un Dog *ou une sous-classe de Dog* » plutôt que « est-ce exactement un Dog ».)*
4. Pourquoi le résultat de `typeid` est-il renvoyé par *référence* ? *(`std::type_info` n'est pas copiable ; un seul objet `type_info` existe par type et il est référencé depuis plusieurs endroits.)*
