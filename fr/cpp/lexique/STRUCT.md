# `struct` — une `class` qui laisse la fenêtre ouverte

> 🇬🇧 [English version](../../../en/cpp/lexique/STRUCT.md)

> **En bref.** En C++, `struct` et `class` créent le même genre de type. Les **seules** différences : les membres sont `public` par défaut dans une `struct`, `private` dans une `class` ; l'héritage est `public` par défaut dans une `struct`, `private` dans une `class`. Prends `struct` pour des données simples ; prends `class` quand tu veux de l'encapsulation.

Voir aussi : [`CLASS.md`](CLASS.md) · [`PUBLIC_PRIVATE_PROTECTED.md`](PUBLIC_PRIVATE_PROTECTED.md) · [`INHERITANCE.md`](../notions/oop/INHERITANCE.md)

---

## 1. Le résumé en deux lignes

```cpp
class A {
    int x;            // private (default for class)
};

struct B {
    int x;            // public (default for struct)
};
```

C'est la seule différence au niveau du langage. Les deux peuvent avoir des constructeurs, des destructeurs, des fonctions virtuelles, des fonctions membres, des spécificateurs d'accès, de l'héritage — tout.

```cpp
struct Counter {
    int  count;
    Counter() : count(0) {}
    void inc() { ++count; }
    virtual ~Counter() {}     // yes, virtual destructors work in struct too
};
```

---

## 2. La convention (quand utiliser lequel)

Par **convention** en C++ moderne :

| Utilise `struct` quand… | Utilise `class` quand… |
|---|---|
| Toutes les données sont publiques | Les données sont privées ; accès via des méthodes |
| Ce sont des données pures (façon POD) | Il y a des invariants à maintenir |
| C'est un agrégat simple (`Point{x,y}`) | Il y a du comportement, pas juste des données |
| C'est un type étiquette / des traits de type | Il y a un constructeur de copie / une forme canonique |

Cette convention est appliquée par les lecteurs, pas par le compilateur. Le compilateur les traite à l'identique (à la règle d'accès par défaut près).

```cpp
struct Point { int x, y; };                          // simple data

class  PhoneBook {                                   // has invariants
    Contact _contacts[8];
    int     _count;
public:
    void add(const Contact&);
    Contact get(int idx) const;
};
```

---

## 3. L'héritage par défaut

L'autre endroit où le mot-clé compte :

```cpp
class  Derived1 : Base { … };       // private inheritance (default for class)
struct Derived2 : Base { … };       // public inheritance (default for struct)

class  Derived3 : public Base { … };       // explicit — preferred for clarity
struct Derived4 : public Base { … };       // explicit — explicit even though redundant
```

**Écris toujours le spécificateur d'accès explicitement** quand tu hérites. Ne compte pas sur le défaut du mot-clé — il te mord dès que tu changes `class` en `struct` ou l'inverse.

Voir [`INHERITANCE.md`](../notions/oop/INHERITANCE.md).

---

## 4. Compatibilité C — le super-pouvoir de `struct`

Une `struct` qui ne contient que des membres **triviaux** (pas de constructeurs, pas de virtuelles, pas de spécificateurs d'accès sur les membres, pas d'héritage) est un **type à disposition standard** — elle a la même disposition en mémoire que la struct C équivalente. Tu peux :

- La passer à une bibliothèque C par pointeur.
- La `memcpy`/`memmove` librement.
- La lire/l'écrire depuis un fichier binaire.

```cpp
// In C
struct sockaddr_in { ... };

// In C++
extern "C" {
    #include <netinet/in.h>
}

sockaddr_in addr;        // identical layout
bind(fd, (sockaddr*)&addr, sizeof(addr));
```

Dès que tu ajoutes un constructeur, une fonction virtuelle ou un membre non par défaut, tu peux casser la compatibilité C — le compilateur est libre de réordonner des choses ou d'insérer un pointeur de vtable.

---

## 5. POD (Plain Old Data) — la frontière de la compatibilité C

En C++98, un **POD** est un type qui :

- N'a pas de constructeurs, destructeur ou affectation par copie déclarés par l'utilisateur.
- N'a pas de fonctions virtuelles.
- N'a pas de classes de base virtuelles.
- N'a que des membres non statiques POD.
- N'a pas de membres non statiques privés/protégés.
- N'a pas de références comme membres.

```cpp
struct PodPoint {
    int x;
    int y;
};                        // POD — safe to memcpy, fread/fwrite, etc.

struct NonPodPoint {
    int x, y;
    NonPodPoint() : x(0), y(0) {}    // user ctor → not POD anymore
};
```

Pour les POD, tout ceci est garanti :
- `memcpy` entre deux d'entre eux fonctionne.
- Les valeurs construites par défaut sont *non initialisées* (pas de mise à zéro implicite).
- La disposition correspond à une struct C avec les mêmes membres.

Les non-POD peuvent quand même être copiés sans danger — mais seulement via le constructeur de copie, pas `memcpy`.

En C++11+, ça a été affiné en « trivialement copiable » et « disposition standard » — mais pour le C++98/42, c'est le terme POD que tu verras.

---

## 6. Disposition en mémoire — la même que `class`

Une `struct` dispose ses membres dans l'ordre de déclaration avec un bourrage d'alignement, exactement comme une [`class`](CLASS.md) :

```cpp
struct Pixel {
    unsigned char r;     // 1
    unsigned char g;     // 1
    unsigned char b;     // 1
    unsigned char a;     // 1
};                        // sizeof = 4 — perfectly packed
```

```
   address →   0    1    2    3
              ┌────┬────┬────┬────┐
              │ r  │ g  │ b  │ a  │
              └────┴────┴────┴────┘
   no padding because all members are 1-byte aligned
```

Compare avec une struct aux alignements mélangés :

```cpp
struct Mixed {
    char  flag;          // 1
    int   value;         // 4 (must align to 4)
};                        // sizeof = 8 (1 + 3 pad + 4)
```

```
   address →   0    1    2    3    4    5    6    7
              ┌────┬────┬────┬────┬────┬────┬────┬────┐
              │flag│ pd │ pd │ pd │  value (32-bit)   │
              └────┴────┴────┴────┴───────────────────┘
```

Réordonner pour la taille :

```cpp
struct Mixed2 {
    int   value;         // 4
    char  flag;          // 1
};                        // sizeof = 8 (4 + 1 + 3 tail pad — same total here)
```

Le bourrage final arrondit à l'alignement du membre le plus exigeant, donc `sizeof` est un multiple de cet alignement. Ça permet aux tableaux de la struct de fonctionner sans bourrage par élément.

### Inspecter le bourrage

```cpp
#include <cstddef>      // for offsetof
struct S { char a; int b; };
std::cout << offsetof(S, a);      // 0
std::cout << offsetof(S, b);      // 4
std::cout << sizeof(S);           // 8
```

### `#pragma pack` — enfreindre les règles d'alignement

Pour analyser un protocole réseau, il te faut parfois une struct sans bourrage :

```cpp
#pragma pack(push, 1)
struct PacketHeader {
    char     version;
    uint32_t length;     // unaligned!
};
#pragma pack(pop)
```

La struct fait maintenant 5 octets (pas de bourrage). Lire `length` peut être lent sur du matériel qui gère mal les accès non alignés (certains cœurs ARM), et peut être un UB sur certaines plateformes. Ne le fais pas sans une vraie raison protocolaire.

---

## 7. Agrégats et initialisation par accolades

Une `struct` (ou `class`) sans constructeur déclaré par l'utilisateur, sans membres non statiques privés/protégés et sans classe de base est un **agrégat** — et peut être initialisée par accolades :

```cpp
struct Point { int x; int y; };
Point p = {3, 4};                  // OK — aggregate init
Point q = {3};                     // OK — y default-initialized to 0
```

Dès que tu ajoutes un constructeur défini par l'utilisateur, ça ne marche plus :

```cpp
struct PointC { int x, y; PointC() : x(0), y(0) {} };
PointC p = {3, 4};                 // ERROR in C++98
PointC p(3, 4);                    // requires a matching ctor
```

L'initialisation d'agrégat est un schéma utile pour les structs de configuration et les types « sac de données ».

---

## 8. Guide de style `struct` vs `class`

Utilise `struct` pour :
- Les simples porteurs de données (`Point`, `Color`, `Date`).
- Les couches de compatibilité C.
- Les types étiquettes (`std::random_access_iterator_tag`).
- Les types qui ne sont que des objets-fonctions (`struct Less { bool operator()(int a, int b) const { return a<b; } };`).

Utilise `class` pour :
- Tout ce qui a des invariants.
- Tout ce qui a une forme canonique non triviale.
- La plupart des « vraies » classes des modules 42 (Contact, PhoneBook, Animal, etc.).

Le compilateur s'en moque ; les **lecteurs** interprètent le choix comme un indice.

---

## 9. Le `typedef struct` à la C est inutile

C :

```c
typedef struct s_node {
    int   data;
    struct s_node *next;
} t_node;
```

C++ :

```cpp
struct Node {
    int   data;
    Node *next;       // 'Node' is already a type — no 'struct Node'
};
```

Tu n'as besoin ni de `typedef` ni de l'étiquette finale. Juste `struct Name { … };`.

---

## 10. Astuces et techniques

### 10.1 Déclarer à l'avance avec `struct` ou `class` — l'éditeur de liens s'en moque

```cpp
struct Foo;             // forward
class  Foo;             // also forward, refers to same type
```

Mais choisis-en un et sois cohérent dans ta base de code. Certains compilateurs avertissent en cas d'incohérence.

### 10.2 Les types triviaux ne coûtent rien

```cpp
struct Vec2 { float x, y; };
Vec2 a, b;
Vec2 c = a;             // single 8-byte copy — same speed as struct copy in C
```

Le surcoût du C++ dont on entend parfois parler (vtables, constructeurs de copie, etc.) n'intervient que si tu actives ces fonctionnalités.

### 10.3 Renvoyer de petites structs ne pose pas de problème

```cpp
struct Point { int x, y; };
Point makePoint() { Point p = {1, 2}; return p; }
```

Les compilateurs modernes font l'**optimisation de la valeur de retour (RVO)** — la destination de l'appelant est passée comme pointeur caché, la fonction la remplit, aucune copie n'a lieu.

### 10.4 Les structs anonymes (à éviter, en C++98 standard)

```cpp
struct {
    int x, y;
} g;             // works in C; technically non-standard in C++98 but compilers accept it
```

Tu ne verras pas ça dans la norme 42. À éviter.

### 10.5 Les champs de bits marchent dans `struct` et `class`

```cpp
struct Flags {
    unsigned int red    : 1;
    unsigned int green  : 1;
    unsigned int blue   : 1;
    unsigned int alpha  : 5;
};                            // 1 byte total (8 bits)
```

La disposition des champs de bits dépend de l'implémentation — n'envoie jamais une struct à champs de bits sur le réseau sans tester.

---

## 11. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `class S has no member named 'x'` après passage de `struct` à `class` | Les membres sont devenus privés | Ajoute `public:`, ou écris `class S { public: int x; };` |
| `cannot access private member ...` après passage de la base de `struct` à `class` | Le défaut d'héritage est passé à private | Écris `: public Base` explicitement |
| `member 'x' is uninitialized` | Une struct POD déclarée `S s;` n'est pas initialisée | Initialisation par accolades : `S s = {};` |
| `cannot initialize aggregate of type 'S' with brace list` | La classe a un constructeur déclaré par l'utilisateur → ce n'est plus un agrégat | Retire le constructeur, ou passe des arguments au constructeur |

---

## 12. Résumé visuel

```
                ┌──────────────────────────────────────┐
                │   keywords: struct / class           │
                │                                      │
                │   identical except for:              │
                │     • default member access          │
                │     • default inheritance access     │
                └──────────────────┬───────────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
        struct conventions     class conventions    practical rule
        ─────────────────      ─────────────────    ──────────────
        plain data             encapsulated         when in doubt,
        public members         private state        write the access
        no invariants          OCF / behavior       specifier
        C-compatible           "real" object        explicitly so
                                                    the keyword choice
                                                    becomes pure style.
```

---

## 13. Entraînement

1. Quelle est la seule différence au niveau du langage entre `class` et `struct` ? *(L'accès par défaut des membres et des bases — `private` pour `class`, `public` pour `struct`.)*
2. Une `struct` peut-elle avoir un constructeur et un destructeur ? *(Oui — les deux peuvent avoir tout ce que peut avoir une `class`.)*
3. Pourquoi `Point p = {3, 4};` marche-t-il pour une struct sans constructeur mais casse-t-il quand tu en ajoutes un ? *(L'initialisation d'agrégat exige l'absence de constructeur déclaré par l'utilisateur.)*
4. Pourquoi `sizeof(struct{char a;int b;})` donne-t-il 8 et pas 5 ? *(Bourrage pour l'alignement de l'`int` plus bourrage final pour que les tableaux fonctionnent.)*
