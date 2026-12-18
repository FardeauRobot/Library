# `new` — allouer de la mémoire **et** y construire un objet

> 🇬🇧 [English version](../../../en/cpp/lexique/NEW.md)

> **En bref.** `new` fait **deux** choses : il demande de la mémoire brute au runtime, puis il exécute le constructeur sur cette mémoire. `malloc` ne fait que la première moitié. Chaque `new` doit être associé à un `delete` correspondant (ou `delete[]` pour `new[]`).

Voir aussi : [`DELETE.md`](DELETE.md) · [`MEMORY.md`](../notions/fundamentals/MEMORY.md) · [`BASICS.md`](../notions/fundamentals/BASICS.md#6.1%20new%20%2F%20delete%20au%20lieu%20de%20malloc%20%2F%20free)

---

## 1. Le modèle en deux étapes

```cpp
MyClass *p = new MyClass(42);
```

Ce qui se passe réellement, dans l'ordre :

```
   step 1: ::operator new(sizeof(MyClass))  → raw bytes from the heap
   step 2: placement-construct: MyClass(42) at that address
   step 3: return a typed pointer to it
```

Comparé au C :

```c
MyClass *p = malloc(sizeof(*p));   // step 1 only — bytes are uninitialized
                                    // (and there's no constructor in C anyway)
```

En C++, après `new MyClass(42)` :
- La mémoire est allouée.
- L'objet est entièrement construit — les invariants tiennent, les membres sont initialisés.
- Le pointeur de table virtuelle est positionné (le cas échéant).
- Tu obtiens un pointeur typé ; le compilateur sait ce qu'il y a là.

---

## 2. Vue matérielle/exécution — ce qu'est le tas

```
   process address space
   ┌─────────────────┐ high
   │      stack      │   ← function locals; managed by the CPU (rsp register)
   ├─────────────────┤
   │       …         │
   ├─────────────────┤
   │      heap       │   ← grown via brk()/mmap(); managed by the malloc allocator
   ├─────────────────┤
   │     globals     │
   ├─────────────────┤
   │      code       │
   └─────────────────┘ low
```

`new` appelle `::operator new(size_t)` qui (typiquement) appelle en dessous le `malloc` de la bibliothèque C, qui (finalement) fait un appel système `brk` ou `mmap` pour obtenir des pages du noyau. Ton premier `new` peut prendre des microsecondes ; les suivants réutilisent la mémoire des listes libres de l'allocateur et prennent des nanosecondes.

```
   first new:    program → libc malloc → maybe a syscall → kernel allocates pages
   later new:    program → libc malloc → free list pop → return cached chunk
```

Ce que tu récupères est une adresse alignée sur au moins `alignof(std::max_align_t)` (généralement 16 octets sur x86_64). L'allocateur stocke ses propres métadonnées dans un en-tête caché juste avant ton bloc — c'est pourquoi « écrire un octet avant le pointeur » corrompt le tas.

---

## 3. Cinq formes de `new`

### 3.1 Objet unique

```cpp
MyClass *p = new MyClass();           // calls default ctor
MyClass *q = new MyClass(1, 2);       // calls matching ctor
delete p;
delete q;
```

### 3.2 Tableau

```cpp
int *arr = new int[10];                // 10 ints, default-initialized (uninitialized for built-ins)
MyClass *objs = new MyClass[5];        // 5 default-constructed MyClass objects
delete[] arr;
delete[] objs;
```

En C++98, tu ne peux pas passer d'arguments aux constructeurs des éléments avec `new[]`. Chaque élément reçoit le constructeur par défaut.

### 3.3 Disposition de `new[]` — le cookie

Quand tu fais un `new[]` d'objets à destructeur non trivial, le runtime stocke le nombre d'éléments juste avant ton pointeur :

```
       hidden cookie     your pointer
       ─────────────     ────────────
            ▼                ▼
            ┌─────┬─────┬─────┬─────┬─────┬─────┐
            │  N  │ obj │ obj │ obj │ obj │ obj │
            └─────┴─────┴─────┴─────┴─────┴─────┘
```

C'est ainsi que `delete[]` sait combien de destructeurs exécuter. Mélanger `new[]` et `delete` (sans crochets) → il ignore le cookie, appelle un seul destructeur et libère une mauvaise adresse. Comportement indéfini, souvent un plantage.

```cpp
int *arr = new int[10];
delete arr;              // BUG — should be delete[]
```

### 3.4 `new` sans exception (nothrow)

```cpp
#include <new>
int *p = new (std::nothrow) int[1000000000];
if (p == 0) {
    // allocation failed — gracefully handle
}
```

Le `new` par défaut **lance `std::bad_alloc`** en cas d'échec. `new (std::nothrow)` renvoie un pointeur nul à la place. La norme 42 l'utilise rarement — les exceptions sont la façon C++ de signaler un échec d'allocation.

### 3.5 `new` de placement — construire dans une mémoire existante

```cpp
#include <new>

char buffer[sizeof(MyClass)];
MyClass *p = new (buffer) MyClass(42);     // construct in 'buffer'

p->~MyClass();                             // destructor must be called manually
                                            // do NOT 'delete p' — buffer wasn't malloc'd
```

Utilisé par les implémentations de conteneurs (par ex. le schéma `reserve`+`push_back` de `std::vector`) pour séparer l'allocation de la construction. Avancé ; tu l'éviteras la plupart du temps.

---

## 4. Ce que `new` ne fait PAS

- Il ne met **pas** la mémoire à zéro, sauf si le type a un constructeur qui le fait.
- Il ne vérifie **pas** la validité du pointeur ensuite — une fois que tu as un pointeur, le runtime l'oublie ; un `delete` incohérent, c'est ton problème.
- Il ne suit **pas** la propriété. Deux pointeurs vers le même bloc `new`, deux `delete` — double libération, plantage.

```cpp
int *a = new int(5);
int *b = a;
delete a;
delete b;             // BUG — double free, undefined behavior
```

---

## 5. Échec du constructeur — `new` nettoie sa propre allocation

Si le constructeur lance une exception, `new` libère la mémoire :

```cpp
class C { public: C() { throw std::runtime_error("nope"); } };

try {
    C *p = new C();          // memory allocated, ctor throws
                              // 'new' deallocates the memory before propagating
}
catch (...) {
    // p was never assigned to — and the memory is gone.
}
```

Cette garantie, c'est le « `new` sûr face aux exceptions » : tu ne fuis pas de mémoire sur un constructeur qui lance. (Les sous-objets membres déjà construits sont aussi détruits dans l'ordre inverse — voir la sûreté face aux exceptions.)

---

## 6. `new` vs `malloc` — les différences en un tableau

| | `malloc(sizeof(T))` | `new T()` |
|---|---|---|
| Alloue la mémoire | oui | oui |
| Appelle le constructeur | **non** | **oui** |
| Initialise | laisse des déchets | exécute le constructeur ; les types intégrés peuvent rester non initialisés |
| Typé | renvoie `void*`, exige un cast | renvoie `T*` |
| En cas d'échec | renvoie NULL | lance `std::bad_alloc` (ou renvoie NULL avec `nothrow`) |
| S'associe à | `free` | `delete` |
| Respecte l'alignement | jusqu'à `alignof(max_align_t)` | oui |
| Personnalisable par classe | non | oui — surcharge `operator new` |

Dans les modules CPP de 42 : **utilise toujours `new`/`delete`**, jamais `malloc`/`free`.

---

## 7. `operator new` personnalisé (par classe)

Une classe peut définir sa propre allocation :

```cpp
class C {
public:
    static void *operator new(std::size_t size) {
        std::cout << "C::operator new(" << size << ")\n";
        void *p = std::malloc(size);
        if (!p) throw std::bad_alloc();
        return p;
    }
    static void operator delete(void *p) {
        std::cout << "C::operator delete\n";
        std::free(p);
    }
};

C *c = new C();         // calls C::operator new
delete c;               // calls C::operator delete
```

Utilisé pour les pools d'objets, les allocateurs personnalisés, l'optimisation des performances. Hors du périmètre de la norme 42, mais utile à reconnaître.

---

## 8. Astuces et techniques

### 8.1 Le choix de l'initialiseur

```cpp
int *a = new int;             // uninitialized (built-in types)
int *b = new int();           // value-initialized to 0  ← prefer this
int *c = new int(42);         // initialized to 42
```

Pour les types intégrés, `new int()` initialise à zéro. `new int` non. C'est un piège sournois.

### 8.2 Associe toujours la bonne forme

| Allocation     | Libération |
|----------------|--------------|
| `new T`        | `delete p` |
| `new T[n]`     | `delete[] p` |
| `new (buf) T`  | `p->~T();` (pas de delete !) |

Une incohérence est un comportement indéfini.

### 8.3 N'utilise jamais `new` pour ce qui n'en a pas besoin

```cpp
int *p = new int(5);   // don't
int  v = 5;             // do
```

L'allocation sur le tas est toujours plus lente que la pile. Utilise `new` quand tu as besoin :
- D'une durée de vie qui dépasse la portée courante.
- De polymorphisme (il te faut un pointeur vers une classe de base).
- De tailles connues seulement à l'exécution.

### 8.4 Le RAII enveloppe `new`/`delete`

La façon 42 : mettre le `new` dans un constructeur et le `delete` dans le destructeur :

```cpp
class Buffer {
    int *_data;
    int  _size;
public:
    Buffer(int n) : _data(new int[n]), _size(n) {}
    ~Buffer()    { delete[] _data; }
private:
    Buffer(const Buffer&);              // disabled — copying would double-free
    Buffer& operator=(const Buffer&);   // disabled
};
```

Ou implémente correctement la forme canonique pour permettre la copie. Voir [`MEMORY.md`](../notions/fundamentals/MEMORY.md) et [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md).

### 8.5 Suis chaque allocation dans ton destructeur

Si ta classe alloue avec `new` dans son constructeur, compte les allocations. Ton destructeur doit en libérer exactement autant, avec la forme de `delete` correspondante.

### 8.6 Vérifie avec valgrind

```bash
$ valgrind --leak-check=full ./prog
==== LEAK SUMMARY:
====    definitely lost: 0 bytes in 0 blocks
====    indirectly lost: 0 bytes in 0 blocks
```

Si tu vois « definitely lost », tu as un `new` sans `delete` correspondant. Voir [`MEMORY.md`](../notions/fundamentals/MEMORY.md).

### 8.7 `nullptr` est du C++11 — en C++98, utilise `0` ou `NULL`

```cpp
int *p = 0;          // C++98 idiom
int *q = NULL;       // also fine
int *r = nullptr;    // C++11+ — won't compile under -std=c++98
```

`delete p; p = 0;` est une habitude défensive — elle met le pointeur à une valeur invalide connue, pour qu'une réutilisation accidentelle ait plus de chances de planter visiblement.

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| Fuite mémoire | `delete` manquant pour un `new` | Associe chaque `new` à un `delete` (de préférence via le RAII) |
| `pointer being freed was not allocated` | `new[]`/`delete` incohérents, ou libération d'un pointeur de pile | `delete[]` pour les tableaux ; jamais `delete &localVar` |
| `double free or corruption` | Deux `delete` pour la même allocation | Mets le pointeur à 0 après delete ; conçois clairement la propriété |
| `std::bad_alloc` lancée | Plus de mémoire (ou taille démente) | Vérifie les tailles ; envisage `new (std::nothrow)` si tu peux récupérer |
| Plantage dans le constructeur → fuite (s'il n'est pas sûr face aux exceptions) | Le constructeur alloue des membres à la main avant de lancer | Utilise des objets membres qui possèdent leurs ressources (membres RAII) |

---

## 10. Résumé visuel

```
              ┌──────────────────────────────────────────┐
              │   T *p = new T(args);                    │
              └─────────────────────┬────────────────────┘
                                    │
                         ┌──────────┴──────────┐
                         ▼                     ▼
                  step 1: alloc         step 2: construct
                  ─────────────         ──────────────────
                  ::operator new        T::T(args) runs in
                  (size = sizeof(T))    that memory.
                  returns aligned       vptr set if needed.
                  raw bytes from heap.  invariants now hold.

              ┌──────────────────────────────────────────┐
              │   forms                                   │
              ├──────────────────────────────────────────┤
              │   new T            ←→  delete p          │
              │   new T[n]         ←→  delete[] p        │
              │   new (buf) T      ←→  p->~T(); (no del) │
              │   new (nothrow) T  ←→  delete p (after   │
              │                        null check)        │
              └──────────────────────────────────────────┘

              every new has exactly one matching delete,
              with the matching form — or you have UB.
```

---

## 11. Entraînement

1. Pourquoi `new int` laisse-t-il l'int non initialisé alors que `new int()` l'initialise à zéro ? *(Initialisation par défaut vs par valeur. Les parenthèses déclenchent l'initialisation par valeur pour les types intégrés.)*
2. Qu'est-ce qui est stocké dans le « cookie » avant un tableau `new[]` ? *(Le nombre d'éléments, utilisé par `delete[]` pour savoir combien de destructeurs exécuter.)*
3. Pourquoi `delete[]` est-il obligatoire pour les tableaux ? *(Les destructeurs de chaque élément doivent s'exécuter ; la forme tableau lit le cookie pour savoir combien.)*
4. Qu'advient-il de la mémoire si un constructeur lance dans un `new` ? *(`new` la libère avant de propager l'exception. Pas de fuite — à condition que les membres soient correctement RAII.)*
