# `delete` — exécuter le destructeur **et** libérer la mémoire

> 🇬🇧 [English version](../../../en/cpp/lexique/DELETE.md)

> **En bref.** `delete` est l'inverse de `new` : il exécute le destructeur (qui démonte les invariants jusqu'à zéro) puis rend la mémoire à l'allocateur. La forme correspondante (`delete` vs `delete[]`) doit être la bonne, sinon c'est un comportement indéfini — en général un plantage, parfois une corruption silencieuse.

Voir aussi : [`NEW.md`](NEW.md) · [`MEMORY.md`](../notions/fundamentals/MEMORY.md) · [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

---

## 1. Le modèle en deux étapes

```cpp
delete p;
```

Ce qui se passe réellement, dans l'ordre :

```
   step 1: run p->~T()                       — destructor cleans up the object
   step 2: ::operator delete(p, sizeof(T))   — return the bytes to the allocator
```

Pour `new[]` :

```cpp
delete[] arr;
```

```
   step 1: read the cookie at arr-N         — find the element count N
   step 2: run ~T() for each of the N       — in REVERSE order (N-1, N-2, ..., 0)
   step 3: ::operator delete[](arr, …)      — return the bytes to the allocator
```

Comparé au C :

```c
free(p);     // step 2 only — no destructors
```

En C, le tas ne sait pas qu'il contient des objets dotés d'une logique de nettoyage. En C++, `delete` le comprend.

---

## 2. La règle de correspondance des formes

| Allocation | Libération |
|---|---|
| `new T(...)`            | `delete p`              |
| `new T[n]`              | `delete[] p`            |
| `new (buf) T(...)`      | `p->~T()` seulement — pas de delete (la mémoire ne vient pas de `new`) |
| `new (std::nothrow) T`  | `delete p`              |
| `malloc(...)`           | `free(...)` — jamais `delete` |

Une incohérence est un **comportement indéfini**. Formes courantes du bug :

```cpp
int *arr = new int[10];
delete arr;            // BUG — should be delete[]

int *p = new int(5);
delete[] p;            // BUG — should be delete

char *m = (char*)std::malloc(10);
delete[] m;            // BUG — should be std::free
```

Le compilateur ne peut pas toujours l'attraper. Certains cas, comme `delete[]` sur un objet unique, explosent à l'exécution. D'autres corrompent le tas en silence.

---

## 3. Vue matérielle/exécution

L'allocateur stocke des métadonnées dans un en-tête caché avant chaque bloc :

```
   what new returns to you:
                    ▼
   ┌─────────────┬─────────────────────────────────┐
   │  metadata   │     YOUR OBJECT (size bytes)    │
   │ (size etc.) │                                  │
   └─────────────┴─────────────────────────────────┘
```

Pour un `new[]` d'objets à destructeur non trivial, un cookie supplémentaire au début enregistre le nombre d'éléments :

```
   what new[] returns to you:
                          ▼
   ┌─────────────┬─────┬─────────────────────────────────┐
   │  alloc meta │  N  │  obj | obj | obj | ... | obj    │
   └─────────────┴─────┴─────────────────────────────────┘
                          ↑
                          arr (the pointer you got)
```

Quand tu appelles `delete[] arr`, le runtime lit `N` à `arr-sizeof(N)`, exécute `~T()` `N` fois dans l'ordre inverse, puis libère le bloc.

Si tu appelles `delete arr` (sans crochets) là-dessus :

- Il essaie d'appeler `~T()` exactement une fois sur `*arr`.
- Il appelle ensuite `::operator delete(arr, ...)` — mais le *vrai* en-tête d'allocation est à `arr - cookie - alloc_meta`. L'allocateur reçoit un mauvais pointeur à libérer → corruption ou plantage.

Problème inverse : `delete[]` sur un objet unique alloué par `new` lit « N » dans une mémoire qui n'est pas un cookie → `N` aberrant → tente de détruire N octets aléatoires → plantage.

C'est pourquoi la forme doit correspondre. Le runtime ne peut pas deviner.

---

## 4. Ce que fait le destructeur

```cpp
class Buffer {
    int *_data;
public:
    Buffer(int n) : _data(new int[n]) {}
    ~Buffer() { delete[] _data; }     // free what we owned
};
```

```cpp
Buffer *b = new Buffer(100);
delete b;
```

Séquence :

```
   delete b
       │
       ├── Buffer::~Buffer() runs
       │       │
       │       └── delete[] _data
       │              │
       │              └── frees the int[100] block
       │
       └── ::operator delete(b)
              │
              └── frees the Buffer block
```

Deux `new`, deux `delete` — équilibré. Le RAII rend ça automatique pour l'utilisateur de `Buffer` : il fait juste `delete b;` et tout est nettoyé.

---

## 5. `delete` sur un pointeur nul est sans danger

```cpp
int *p = 0;
delete p;           // no-op, no crash, no UB
delete[] p;         // also safe
```

Le standard le garantit. Donc du code défensif comme :

```cpp
if (p) delete p;
```

est inutile. `delete p;` suffit.

Après le delete, remets le pointeur à 0 si tu vas réutiliser la variable :

```cpp
delete p;
p = 0;              // optional but defensive — accidental reuse will be a clean nullptr deref
```

---

## 6. La double libération est une catastrophe

```cpp
int *p = new int(5);
delete p;
delete p;           // UB — block already freed; allocator metadata corrupted
```

Après `delete p`, le bloc retourne dans la liste libre de l'allocateur. Un second `delete` trouve les métadonnées dans un état inattendu et peut :

- Planter immédiatement (le meilleur cas).
- Corrompre la liste libre (puis un `new` ultérieur renvoie un mauvais pointeur).
- Casser silencieusement une autre allocation quelconque des heures plus tard.

Remets le pointeur à 0 pour éviter les doubles libérations accidentelles, ou conçois la propriété pour rendre la double libération structurellement impossible.

---

## 7. L'utilisation après libération est aussi une catastrophe

```cpp
int *p = new int(5);
delete p;
*p = 10;            // UB — memory may be reused, may belong to something else now
```

Après le delete, les octets sont encore là *une microseconde* — le mappage de l'espace d'adressage ne change pas. Une utilisation après libération peut donc « marcher » dans de petits tests et corrompre la mémoire en production. Invalide toujours les pointeurs après un delete.

---

## 8. Sûreté face aux exceptions dans les destructeurs

Un destructeur ne doit **pas lancer**. S'il le fait alors qu'une autre exception est déjà en vol (par ex. le destructeur s'exécutait pendant le déroulement de la pile), le programme appelle `std::terminate`.

```cpp
class C {
public:
    ~C() {
        if (problem()) throw std::runtime_error("bad");    // DON'T do this
    }
};
```

À la place, journalise et avale l'erreur, ou signale-la par un autre canal.

---

## 9. `operator delete` personnalisé

Le miroir de `operator new` :

```cpp
class C {
public:
    static void operator delete(void *p, std::size_t size) {
        std::cout << "C::operator delete(" << size << ")\n";
        std::free(p);
    }
};
```

Si tu fournis un `operator new` personnalisé, tu dois fournir un `operator delete` correspondant. Sinon le `delete` par défaut (qui appelle `::operator delete`) ne s'accordera pas avec l'allocateur de ton `new` personnalisé.

---

## 10. Astuces et techniques

### 10.1 Remets le pointeur à 0 après delete (dans les classes à longue durée de vie)

```cpp
class Owner {
    Resource *_r;
public:
    ~Owner() { delete _r; _r = 0; }   // optional, but defensive
};
```

La classe disparaît, donc `_r = 0` est techniquement superflu. L'idée : si un destructeur est non trivial et pourrait être ré-entré (gestionnaires de signaux, flot étrange), mettre à nul évite des accidents.

### 10.2 La « règle de trois » — voir la forme canonique

Si ta classe a un destructeur non trivial (c.-à-d. qu'elle fait des `delete`), tu as presque certainement aussi besoin d'un constructeur de copie et d'une affectation par copie personnalisés. Sinon les copies par défaut partageront le pointeur, et les deux objets tenteront de le supprimer.

```cpp
// BAD: rule-of-three violated
class Buffer {
    int *_data;
public:
    Buffer()  : _data(new int[100]) {}
    ~Buffer() { delete[] _data; }
};

void demo() {
    Buffer a;
    Buffer b = a;       // default copy ctor copies the pointer
}                       // a destructs → frees _data
                        // b destructs → tries to free same _data → crash
```

Voir [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md).

### 10.3 Le RAII rend le delete manuel rare

Dans un destructeur de classe, `delete` est normal. En dehors du code des classes, un `delete` manuel est un mauvais signe — il devrait généralement se trouver dans le destructeur d'une classe propriétaire.

### 10.4 Conventions de propriété

- *Pointeur brut* : « je ne fais que regarder, je ne possède pas ça ». Ne le supprime pas.
- *Pointeur en membre avec `delete` dans le destructeur* : « je possède ça ; rien d'autre ne doit le supprimer ».

En C++11+, les pointeurs intelligents (`std::unique_ptr`, `std::shared_ptr`) rendent la propriété explicite. Pas dans le C++98 de 42 — tu l'exprimes par le nommage et la convention.

### 10.5 Pas de `delete this` à la légère

Légal mais traître :

```cpp
void C::release() {
    if (--_refs == 0) delete this;
}
```

Après `delete this`, la fonction ne doit plus toucher `*this` et l'appelant ne doit plus utiliser le pointeur. Utilisé dans certaines conceptions à comptage de références ; presque jamais approprié dans les modules 42.

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| Plantage au `delete` | Formes incohérentes (`delete` vs `delete[]`) | Fais correspondre : `new T[]` ↔ `delete[]`, `new T` ↔ `delete` |
| `double free or corruption` | Même pointeur supprimé deux fois | Mets à nul après delete ; clarifie la propriété |
| Heap-use-after-free (asan) | Pointeur utilisé après `delete` | Ne le réutilise pas ; ou mets-le à nul et vérifie |
| Fuite mémoire | `delete` manquant | Suis la propriété ; pour chaque `new`, trouve le `delete` |
| `terminate called recursively` | Un destructeur a lancé pendant le déroulement de la pile | Ne lance pas depuis un destructeur |
| Double delete pendant une exception | Nettoyage manuel + membre RAII qui nettoie la même chose | Choisis — laisse le RAII en être propriétaire |

---

## 12. Résumé visuel

```
              ┌──────────────────────────────────────────┐
              │   delete p;                              │
              └─────────────────────┬────────────────────┘
                                    │
                         ┌──────────┴──────────┐
                         ▼                     ▼
                  step 1: destruct      step 2: deallocate
                  ────────────────      ──────────────────
                  p->~T() runs.         ::operator delete(p)
                  members destructed.   returns bytes to the
                  base destructors      allocator's free list.
                  run after derived
                  in derived hierarchies.

              ┌──────────────────────────────────────────┐
              │   delete[] arr;                          │
              └─────────────────────┬────────────────────┘
                                    │
                                    ▼
                  read cookie → N. run ~T() N times in reverse.
                  ::operator delete[](arr) returns the block.

              must match new with delete:
                 new T            → delete p
                 new T[n]         → delete[] arr
                 placement new    → p->~T()  (no delete)
                 malloc           → free     (never delete)

              after delete, the pointer is dangling.
              don't read, don't write, don't delete again.
```

---

## 13. Entraînement

1. Pourquoi `delete arr;` après `int *arr = new int[10];` est-il un comportement indéfini même s'il peut ne pas planter ? *(`delete[]` regarde un cookie avant le pointeur ; sans lui, l'allocateur reçoit un mauvais pointeur / un mauvais nombre de destructions → une corruption qui peut ne pas se manifester tout de suite.)*
2. Pourquoi `delete 0;` (pointeur nul) est-il sans danger ? *(Le standard garantit qu'un `delete` sur un pointeur nul ne fait rien.)*
3. Pourquoi un destructeur qui lance provoque-t-il `terminate` ? *(Si un déroulement est déjà en cours pour une autre exception, le runtime ne peut pas gérer deux exceptions simultanées et termine.)*
4. Après `delete p; p = 0;`, pourquoi la seconde instruction est-elle défensive mais pas strictement nécessaire ? *(Strictement, tu « ne devrais pas réutiliser » `p` de toute façon. Le mettre à 0 garantit qu'une réutilisation accidentelle échoue bruyamment plutôt que de corrompre la mémoire en silence.)*
