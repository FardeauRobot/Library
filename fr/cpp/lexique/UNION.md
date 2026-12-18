# `union` — un seul emplacement mémoire, plusieurs costumes

> 🇬🇧 [English version](../../../en/cpp/lexique/UNION.md)

> **En bref.** Une `union` ressemble à une `struct`, sauf que **tous les membres partagent les mêmes octets**. Sa taille est celle de son plus gros membre. Seul le membre écrit en dernier contient une valeur valide — en lire un autre, c'est du *type-punning*, et en C++ c'est un comportement indéfini (contrairement au C, qui le tolère).

Voir aussi : [`STRUCT.md`](STRUCT.md) · [`SIZEOF.md`](SIZEOF.md) · [`CASTS.md`](CASTS.md) (reinterpret_cast — l'autre outil de punning)

---

## 1. La forme

```cpp
union Value {
    int    i;
    float  f;
    char   c[4];
};              // sizeof(Value) == 4 — they overlap
```

```
   struct { int i; float f; }      union { int i; float f; }
   ┌────────┬────────┐             ┌────────┐
   │   i    │   f    │  8 bytes    │  i / f │  4 bytes
   └────────┴────────┘             └────────┘
      side by side                   same bytes, one at a time
```

```cpp
Value v;
v.i = 42;          // v holds an int
v.f = 3.14f;       // now it holds a float — the int is gone
```

## 2. Pourquoi ça existe

- **Interop C / appels système** — par ex. `epoll_data_t` dans l'API du noyau est une union.
- **Variantes économes en mémoire** — un champ qui est *soit* un int *soit* un pointeur, étiqueté à la main :

```cpp
struct Token {           // the "tagged union" pattern
    enum Kind { NUMBER, WORD } kind;
    union {
        int   num;       // valid when kind == NUMBER
        char *word;      // valid when kind == WORD
    } as;
};
```

L'étiquette `enum` est la discipline : vérifie-la avant de lire. Le langage ne vérifie **rien** à ta place.

## 3. Restrictions du C++98

- Les membres ne peuvent pas avoir de constructeurs, destructeurs ou opérateurs d'affectation — pas de `std::string` dans une union. (Types POD uniquement.)
- Ne peut pas être une classe de base, ne peut pas avoir de fonctions virtuelles.
- Lire un membre autre que le dernier écrit : **UB** en C++. Le fameux tour des bits d'un float —

```cpp
union { float f; int i; } u;
u.f = 1.0f;
std::cout << u.i;    // ⚠️ works everywhere in practice, UB on paper
```

— est la façon dont on inspecte la représentation binaire d'un float, mais l'outil C++ approuvé est `memcpy`... qui est de toute façon hors-limites à 42. Connais-le, ne le livre pas.

## 4. Dans la pratique à 42

Tu liras des unions (structs du noyau, vieux code C) bien plus souvent que tu n'en écriras. Si tu es tenté d'en écrire une pour économiser de la mémoire dans les modules CPP — ne le fais pas ; à cette échelle, la clarté l'emporte. Elle est dans ta boîte à outils pour l'**interop C** et pour comprendre ce que `std::variant` (C++17) a plus tard civilisé.
