# `sizeof` — une question posée à la compilation sur la disposition d'un type

> 🇬🇧 [English version](../../../en/cpp/lexique/SIZEOF.md)

> **En bref.** `sizeof(expr)` renvoie le nombre d'octets qu'occupe en mémoire un objet du type de `expr`. C'est un opérateur **de compilation** (l'expression n'est pas évaluée, seul son type compte), et le résultat est un `std::size_t` (un type entier non signé assez large pour adresser le plus gros objet de la plateforme).

Voir aussi : [`CLASS.md`](CLASS.md) · [`STRUCT.md`](STRUCT.md) · [`MEMORY.md`](../notions/fundamentals/MEMORY.md)

---

## 1. Les deux formes

```cpp
sizeof(int);             // operand is a TYPE — parens required
sizeof(myVar);           // operand is an EXPRESSION — parens optional but conventional
sizeof  myVar;           // legal; rare
sizeof(arr) / sizeof(arr[0]);   // common idiom: number of array elements
```

Le type du résultat est `std::size_t` (un entier non signé de `<cstddef>` ou de n'importe quel header standard).

---

## 2. L'évaluation à la compilation

```cpp
sizeof(crash())          // crash() is NEVER called!
                         // sizeof asks the compiler "what type does crash() return?"
                         // and reports its size. The expression is not executed.
```

C'est fondamental : `sizeof` travaille sur le **type statique**, calculé à la compilation. Pas d'appel à l'exécution, pas de surcoût — juste une constante insérée dans le code.

```
   source:  int n = sizeof(int);

   compiler sees: int (4 bytes on this platform)

   emitted asm:  mov dword [n], 4         ; just an immediate constant
```

C'est pourquoi `sizeof` marche même sur des fonctions qui planteraient si on les appelait, sur des types incomplets déclarés mais non définis, etc. — *tant que le type est connu à l'endroit de l'utilisation*.

---

## 3. Ce que mesure `sizeof`

Pour les types intégrés : la taille du stockage en octets.

```
   sizeof(char)     == 1   (always — by definition)
   sizeof(bool)     == 1   (typical, but implementation-defined; could be larger)
   sizeof(short)    >= 2
   sizeof(int)      >= 2   (4 on most modern systems)
   sizeof(long)     >= 4   (8 on x86_64 Linux/macOS, 4 on Windows)
   sizeof(long long)>= 8
   sizeof(float)    == 4   (typically; IEEE 754 single)
   sizeof(double)   == 8   (typically; IEEE 754 double)
   sizeof(void*)    == 8   on x86_64; 4 on x86; varies on embedded
```

Le standard garantit : `sizeof(char) == 1` et `sizeof(short) <= sizeof(int) <= sizeof(long)`. Au-delà, c'est la plateforme qui décide.

Pour les tableaux : le total en octets (nombre d'éléments × taille d'un élément) :

```cpp
int arr[10];
sizeof(arr);                      // 40   (10 * sizeof(int) = 10 * 4)
sizeof(arr) / sizeof(arr[0]);     // 10   (number of elements idiom)
```

Pour les structs/classes : les octets de la disposition (membres + bourrage) :

```cpp
struct Mixed { char c; int i; };
sizeof(Mixed);                    // 8   (1 + 3 padding + 4)
```

Pour les pointeurs : la taille du pointeur, **pas** celle de ce qu'il pointe :

```cpp
int  arr[10];
int *p = arr;
sizeof(p);                        // 8 on x86_64 — pointer size
sizeof(*p);                       // 4 — int size
```

### sizeof(classe vide) >= 1

```cpp
class Empty {};
sizeof(Empty);                    // 1 — never zero
```

Pour que des objets vides distincts aient des adresses distinctes. L'optimisation de la base vide peut supprimer cet octet dans l'héritage.

---

## 4. Bourrage et alignement — `sizeof` en tient compte

```cpp
struct A {
    char  c;        // 1
    int   i;        // 4
};                   // sizeof == 8 (1 + 3 padding + 4)

struct B {
    int   i;        // 4
    char  c;        // 1
};                   // sizeof == 8 (4 + 1 + 3 tail padding)
```

```
   address →    0    1    2    3    4    5    6    7
   A:          ┌────┬────┬────┬────┬────┬────┬────┬────┐
               │ c  │ pd │ pd │ pd │ i.0│ i.1│ i.2│ i.3│
               └────┴────┴────┴────┴────┴────┴────┴────┘
   B:          ┌────┬────┬────┬────┬────┬────┬────┬────┐
               │ i.0│ i.1│ i.2│ i.3│ c  │ pd │ pd │ pd │
               └────┴────┴────┴────┴────┴────┴────┴────┘
```

Le bourrage final garantit que les tableaux de la struct fonctionnent — chaque élément commence au bon alignement.

---

## 5. `sizeof` et les pointeurs — le piège de la dégradation des tableaux

```cpp
int  arr[10];

void f(int parr[10]) {           // parr looks like an array but it's a pointer!
    sizeof(parr);                 // 8 — pointer size, NOT the array
}

sizeof(arr);                      // 40 in the function that owns the array
```

Quand tu passes un tableau à une fonction, il **se dégrade en pointeur**. Le `sizeof` que tu vois dans la fonction est la taille du pointeur, pas celle du tableau. C'est l'un des plus vieux pièges du C/C++.

Pour connaître la taille dans une fonction, passe-la explicitement :

```cpp
void f(int *p, std::size_t n) { ... }
```

En C++, passe un `std::vector<int>&` et demande `.size()`.

---

## 6. `sizeof` ne marche pas sur les types incomplets

```cpp
class Forward;            // forward declaration
sizeof(Forward);          // ERROR — class size unknown
```

Les déclarations anticipées sont utiles pour les pointeurs/références, mais pas quand tu as besoin de la taille.

```cpp
extern int huge[];        // size unknown here
sizeof(huge);             // ERROR
```

Si la taille du tableau est fixée ailleurs, il faut la connaître localement :

```cpp
extern int huge[100];
sizeof(huge);             // 400 — size is known
```

---

## 7. `sizeof` sur une expression — le type seulement, pas d'évaluation

```cpp
int *p = 0;
sizeof(*p);               // 4 — even though *p would dereference null!
                          //     no actual deref happens, only type is examined.

int a;
sizeof(a++);              // 4 — a is NOT incremented.
```

`sizeof` regarde le type de l'expression et rapporte sa taille. L'expression elle-même est **jetée** — pas d'effets de bord, pas d'appels de fonction, pas d'accès réel.

Ça rend `sizeof` sûr à utiliser sur n'importe quelle expression bien typée, même une qui ne s'exécuterait pas.

---

## 8. `sizeof...` (templates variadiques) — C++11+, pas à 42

En C++11 :

```cpp
template <typename... Ts>
void f(Ts... args) {
    std::cout << sizeof...(args);     // count of arguments
}
```

Un opérateur différent (note les points). Pas en C++98.

---

## 9. Vue matérielle/génération de code

```
   sizeof is folded by the compiler into a constant.
   no runtime cost. no symbol references.

   source:    char buf[sizeof(int) * 10];
   asm:       sub rsp, 40                 ; just a stack reservation
                                          ; the compiler computed 40 at compile time
```

La taille dépend de l'**architecture cible**. Compiler pour ARM, de l'embarqué ou du 32 bits donne des valeurs de `sizeof` différentes. Du code qui suppose en dur `sizeof(int) == 4` peut casser sur les plateformes où ce n'est pas vrai.

---

## 10. Astuces et techniques

### 10.1 Nombre d'éléments d'un tableau

```cpp
#define ARRAY_SIZE(a) (sizeof(a) / sizeof((a)[0]))

int arr[10];
ARRAY_SIZE(arr);          // 10
```

Attention : ne marche que sur des **tableaux**, pas sur des pointeurs. Dans une fonction avec un paramètre pointeur, ça donne une mauvaise réponse (1 ou 2 selon la taille des éléments).

En C++ moderne, utilise `std::size(arr)` (C++17) ou `std::extent` pour les tableaux.

### 10.2 Calculer la disposition d'une struct pour la sérialisation

```cpp
struct PacketHeader {
    uint8_t  version;
    uint32_t length;
};

std::cout << "header bytes: " << sizeof(PacketHeader);   // padding-included size
```

Si tu envoies des octets sur le réseau, `sizeof` inclut un bourrage dépendant de la plateforme — en général tu veux définir explicitement une disposition compacte (voir [`STRUCT.md`](STRUCT.md)).

### 10.3 Allocation mémoire générique

```cpp
T *p = new T[n];                          // C++ way — uses sizeof(T) internally
T *q = (T*)std::malloc(n * sizeof(T));    // C-style; rare in C++
```

### 10.4 N'utilise jamais `sizeof` pour compter les caractères d'une chaîne

```cpp
const char *s = "hello";
sizeof(s);                // 8 — pointer size
sizeof("hello");          // 6 — array size: 'h','e','l','l','o','\0'
strlen(s);                // 5 — characters until NUL
```

Pour la longueur d'une chaîne, utilise `std::strlen` (chaîne C) ou `.length()` (`std::string`).

### 10.5 L'astuce du tampon dimensionné par `sizeof`

```cpp
char arr[sizeof(MyClass)];        // a buffer big enough for one MyClass
new (arr) MyClass();              // placement new
```

Schéma utilisé dans les types optionnels, les optimisations de petit tampon, etc. De niche mais puissant.

### 10.6 sizeof sur les champs de bits — interdit directement

```cpp
struct Flags {
    unsigned int a : 1;
    unsigned int b : 1;
};

sizeof(Flags);            // 4 — width of the underlying int
sizeof(Flags::a);         // ERROR — can't take sizeof of a bitfield
```

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `sizeof` d'un tableau passé en paramètre donne 8 (taille de pointeur) | Le tableau se dégrade en pointeur au passage | Passe la taille séparément, ou utilise un vector / std::array |
| `sizeof(incomplete type)` | Utilisé sur une classe déclarée à l'avance | Inclus la définition complète |
| Mauvais nombre d'octets d'une plateforme à l'autre | `sizeof(int)` diffère sur les cibles 16/32/64 bits | Utilise les types de `<cstdint>` : `int32_t`, `int64_t`, etc. |
| `sizeof(void)` | `void` n'a pas de taille | Impossible — `sizeof(void)` est illégal en C++ standard |

---

## 12. Résumé visuel

```
              ┌────────────────────────────────────────────┐
              │   sizeof(type)   or   sizeof(expression)    │
              │                                              │
              │   compile-time. result: std::size_t.        │
              │   no evaluation; expression's TYPE is read. │
              └────────────────────┬───────────────────────┘
                                   │
              ┌────────────────────┼───────────────────────┐
              ▼                    ▼                       ▼
        scalar types            arrays                  user types
        ─────────────────       ──────────────          ──────────
        sizeof(int)   ≈ 4       sizeof(int[10])         layout-driven:
        sizeof(double)≈ 8       = 40                    members + padding
        sizeof(void*) ≈ 8       sizeof(arr)/            polymorphic classes
                                sizeof(arr[0])          add 8 (vptr)

        gotchas:
        - array decays to pointer when passed → sizeof(arg) == 8
        - empty class sizeof >= 1
        - cannot take sizeof of incomplete type
        - cannot take sizeof of bitfield
```

---

## 13. Entraînement

1. Pourquoi `sizeof(crash())` est-il légal alors qu'appeler `crash()` terminerait le programme ? *(`sizeof` n'évalue pas l'opérande ; il ne regarde que le type.)*
2. Pourquoi `sizeof(arr)` dans une fonction (avec un paramètre `int arr[]`) renvoie-t-il la taille d'un pointeur plutôt que celle du tableau ? *(Dégradation tableau → pointeur au passage du paramètre.)*
3. Pourquoi `sizeof(class C{})` donne-t-il 1 plutôt que 0 ? *(Pour que des objets vides distincts aient des adresses distinctes.)*
4. Pourquoi la disposition de `struct {char c; int i;}` donne-t-elle 8 octets et pas 5 ? *(Bourrage pour l'alignement : 1 octet pour `c`, 3 de bourrage, 4 pour `i`. Un bourrage final peut aussi s'appliquer.)*
