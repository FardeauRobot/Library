# `void` — « rien », avec des exceptions

> 🇬🇧 [English version](../../../en/cpp/lexique/VOID.md)

> **En bref.** `void` est le type de « pas de valeur ». Les fonctions qui ne renvoient rien renvoient `void`. Les pointeurs vers « n'importe quel type » utilisent `void*`. Tu ne peux jamais avoir une valeur de type `void`, jamais déclarer une variable `void`, et jamais appliquer la plupart des opérateurs à un `void`.

Voir aussi : [`CASTS.md`](CASTS.md) · [`NEW.md`](NEW.md)

---

## 1. Les trois usages

### 1.1 Une fonction qui ne renvoie rien

```cpp
void greet() {
    std::cout << "hi\n";
}                              // no return needed
```

Tu peux écrire `return;` pour sortir plus tôt, mais tu ne dois pas renvoyer de valeur.

### 1.2 Une fonction qui ne prend rien

```cpp
void f();             // C++ — empty parens already mean "no parameters"
void f(void);         // C — required to mean "no parameters"
                       // legal in C++ but redundant
```

En C, `void f()` signifie « fonction aux paramètres non spécifiés » (style K&R). En C++, les deux formes signifient « aucun paramètre » — mais écris `void f()`, c'est l'idiome C++.

### 1.3 Le pointeur générique : `void*`

```cpp
void *p;              // pointer to "any" type
int  n = 42;
p = &n;
int *pn = static_cast<int*>(p);    // recover the typed pointer
*pn = 100;
```

`void*` transporte une adresse sans type. Tu **ne peux pas** le déréférencer directement :

```cpp
*p;                   // ERROR — what type is the result?
p[0];                 // ERROR — same problem
```

Pour l'utiliser, recaste-le en pointeur typé.

### 1.4 (Bonus) `(void)expr` — ignorer la valeur d'une expression

```cpp
(void)unused_param;   // tells the reader/compiler: "yes, I'm intentionally not using this"
```

Courant dans les bases de code de style C. En C++, on commente souvent plutôt le nom du paramètre :

```cpp
void f(int /*unused*/) { ... }
```

---

## 2. Ce que tu ne peux pas faire avec `void`

```cpp
void v;               // ERROR — cannot declare a void variable
void arr[10];         // ERROR — cannot have an array of void
void f();
v = f();              // not even legal — f returns void; you can't assign void
sizeof(void);         // ERROR — void has no size
```

Le seul endroit où `void` « existe » comme une quasi-valeur, c'est l'instruction `return` d'une fonction void :

```cpp
void g() { return; }            // OK — explicit void return
void h() { return f(); }        // OK in C++ — propagating a void result is allowed
```

Cette dernière forme est parfois utile dans les templates.

---

## 3. `void*` — le pointeur générique du C

`void*` est la trappe de secours de l'ère C pour « j'ai un pointeur mais je ne veux pas m'engager sur un type ». Utilisé dans :

- `malloc` / `free` / `realloc` (renvoient / prennent un `void*`).
- Les callbacks de `qsort`, `bsearch`.
- L'argument de thread de `pthread_create`.
- Les callbacks de bibliothèques C avec des données utilisateur.

```cpp
void *malloc(size_t n);
void  free(void *p);
```

En C, `void*` se convertit implicitement depuis et vers n'importe quel pointeur d'objet. En C++ c'est plus strict — la conversion **vers** `void*` est implicite, mais **depuis** `void*` elle exige un cast :

```cpp
int *p = malloc(sizeof(int));               // ERROR in C++ (would compile in C)
int *p = static_cast<int*>(malloc(sizeof(int)));   // OK
int *q = (int*)malloc(sizeof(int));         // C-style cast, also works
```

La norme 42 préfère `static_cast` aux casts de style C.

### Vue matérielle

Un `void*` n'est qu'une adresse. Sur x86_64, il fait 8 octets. Aucune métadonnée sur ce qu'il pointe — cette connaissance vit dans la tête du programmeur (ou dans un paramètre `size_t` séparé).

```
   void *p;
   ┌────────────────┐
   │  raw address   │  8 bytes — no type info
   └────────────────┘
```

C'est exactement pourquoi le C++ ajoute les templates — du code générique typé, sans `void*`-et-cast.

---

## 4. `void*` vs `T*` — la sûreté de type perdue

```cpp
int    n = 42;
double d = 3.14;

void *p = &d;
int  *pi = static_cast<int*>(p);     // legal cast; *pi is now garbage
*pi = 100;                            // writes to d's memory as if it were int — UB
```

Le compilateur ne peut pas t'aider — une fois passé par `void*`, tu as arraché l'information de type, et le cast retour vers `int*` est une simple affirmation qui peut être fausse.

Pour les modules 42 : évite `void*` sauf pour dialoguer avec une API C. Préfère les templates ou le polymorphisme pour la généricité.

---

## 5. `void` dans les templates

```cpp
template <typename T>
T identity(T x) { return x; }

void v = identity<void>(?);     // can't — no value of type void
```

`void` ne peut pas apparaître dans un contexte qui exige une valeur. Les templates qui pourraient finir avec `T = void` ont besoin d'une spécialisation (par ex. `std::enable_if`, SFINAE — hors du périmètre de 42).

Règle plus sûre : conçois des templates qui n'ont pas besoin de `T = void`.

---

## 6. Le cast `(void)expr`

En C, `(void)expr` est la façon standard de dire « évalue cette expression et jette le résultat, supprime les avertissements de valeur inutilisée » :

```cpp
(void)printf("hi");     // ignore printf's return value (which is num chars written)
```

En C++, on ne s'en soucie généralement pas — la plupart des compilateurs n'avertissent pas dans ce cas, et le cast est verbeux. Utile dans les définitions de macros quand tu veux une « instruction qui ne fait rien » :

```cpp
#define ASSERT(cond) ((void)0)     // disable in release builds
```

---

## 7. Astuces et techniques

### 7.1 Évite `void*` en C++

Si tu te surprends à dégainer un `void*`, demande-toi :
- Un template pourrait-il le faire avec sûreté de type ?
- Une classe de base avec des fonctions virtuelles pourrait-elle le faire par polymorphisme ?
- Est-ce une frontière d'interop avec le C ? (Alors c'est acceptable.)

### 7.2 Retour `void` ne veut pas dire « pas de retour »

Une fonction `void` rend quand même le contrôle à l'appelant — elle ne renvoie simplement pas de valeur. Ne la confonds pas avec `[[noreturn]]` (C++11) ou les fonctions qui bouclent à l'infini / appellent `exit`.

### 7.3 Utilise `void` pour marquer « aucun paramètre » en C++

```cpp
void f();         // canonical C++
void f(void);     // C-flavored, redundant in C++
```

### 7.4 Sortir proprement d'une fonction void

Dans une fonction `void` :

```cpp
void f(int n) {
    if (n < 0)
        return;             // early exit — fine
    // ...
}
```

Un `return;` nu (sans valeur) est légal et souvent la façon la plus propre de sortir plus tôt.

### 7.5 N'utilise pas `void*` pour « cacher » un type de classe

Si tu veux cacher des détails d'implémentation, utilise l'**idiome Pimpl** — un type `Impl` déclaré à l'avance et accédé via un pointeur. Sûr au niveau des types, sûr face aux exceptions, agréable pour le débogueur. Bien mieux que `void*`.

```cpp
// MyClass.hpp
class MyClass {
    class Impl;            // forward decl
    Impl *_impl;
};
```

---

## 8. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `cannot convert 'void*' to 'T*' without a cast` | Conversion implicite à la C interdite en C++ | `static_cast<T*>(...)` |
| `void value not ignored as it ought to be` | Expression renvoyant `void` utilisée là où une valeur est attendue | Ne l'affecte / ne la renvoie pas là où une valeur typée est requise |
| `array of void` / `void variable` | Tentative de déclarer `void v;` ou `void arr[10];` | Choisis un vrai type |
| Mauvais usage de `void*` qui corrompt la mémoire | Pointeur casté vers le mauvais type | Évite `void*` en C++ ; utilise des templates ou l'aiguillage virtuel |

---

## 9. Résumé visuel

```
              ┌────────────────────────────────────────────┐
              │   keyword: void                             │
              └─────────────────────┬──────────────────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              ▼                     ▼                     ▼
        return type            no parameters         generic pointer
        ─────────────          ──────────────        ──────────────
        function returns       void f();             void *p;
        nothing.               (in C++; C uses       address only,
        plain return; or       'void f(void)')       no type info.
        omit return.                                  must cast back
                                                      to a typed pointer
                                                      to use.

        cannot:
          - declare 'void' variable
          - take sizeof(void)
          - apply * (deref) to void*
          - have an array of void

        in C++ prefer templates and polymorphism over void*.
        in C interop, void* is unavoidable.
```

---

## 10. Entraînement

1. Pourquoi `*p` ne marche-t-il pas quand `p` est un `void*` ? *(Le type du résultat est inconnu — `void` n'a ni taille ni opérations.)*
2. Pourquoi le C++ exige-t-il un cast de `void*` vers `T*` alors que le C le fait implicitement ? *(Le C++ est plus strict sur la sûreté de type ; le cast force le programmeur à reconnaître qu'il affirme le type.)*
3. Pourquoi `void f(void)` est-il redondant en C++ ? *(En C++, `void f()` signifie déjà « aucun paramètre » ; le `(void)` de style C est là pour la compatibilité.)*
4. Une fonction peut-elle renvoyer `void` ? Une variable peut-elle être de type `void` ? *(Oui / non. `void` est « l'absence de valeur » — tu peux le renvoyer d'une fonction mais pas le stocker.)*
