# Les quatre casts du C++ — guide complet

> 🇬🇧 [English version](../../../en/cpp/lexique/CASTS.md)

> **Zoom sur les mots-clés :** [`TYPEID`](TYPEID.md) · [`CONST`](CONST.md) · [`EXPLICIT`](EXPLICIT.md)

Le C hérite d'un seul cast, brutal : `(int)x`. Il fera *n'importe quoi* de ce que tu lui demandes — retirer un const, réinterpréter des bits, faire un downcast de pointeur — sans que le lecteur ni le compilateur puissent savoir *laquelle* de ces choses tu voulais.

Le C++ le remplace par **quatre casts explicites**, chacun restreignant ce que tu peux faire. La règle à 42 : **jamais de cast de style C dans du code C++.** Choisis toujours le bon cast nommé.

```
C:       (T)value                         // one cast, does everything, tells you nothing
C++:     static_cast<T>(value)            // safe, compile-time conversions
         dynamic_cast<T>(value)           // runtime-checked downcast in polymorphic hierarchies
         const_cast<T>(value)             // add/remove const or volatile
         reinterpret_cast<T>(value)       // bit-for-bit reinterpretation
```

---

## Table des matières

1. [Pourquoi les casts C posent problème](#1.%20Pourquoi%20les%20casts%20C%20posent%20problème)
2. [`static_cast`](#2.%20static_cast)
3. [`dynamic_cast`](#3.%20dynamic_cast)
4. [`const_cast`](#4.%20const_cast)
5. [`reinterpret_cast`](#5.%20reinterpret_cast)
6. [Comparaison côte à côte](#6.%20Comparaison%20côte%20à%20côte)
7. [Quel cast choisir](#7.%20Quel%20cast%20choisir)
8. [RTTI — `typeid` et `dynamic_cast`](#8.%20RTTI%20%E2%80%94%20typeid%20et%20dynamic_cast)
9. [Dans CPP06](#9.%20Dans%20CPP06)
10. [Pièges](#10.%20Pièges)

---

## 1. Pourquoi les casts C posent problème

Un cast C enchaîne en silence jusqu'à trois conversions différentes, jusqu'à ce que quelque chose marche :

```c
const int *p = ...;
int *q = (int *)p;          // strips const silently
double *d = (double *)q;    // reinterprets bits silently — same syntax
```

Le lecteur voit `(T)x` et ne peut pas dire laquelle s'est produite. Le compilateur ne peut pas avertir, parce que le cast lui dit de se taire. Le C++ sépare ces intentions pour que le compilateur et le relecteur puissent les voir.

---

## 2. `static_cast`

**But :** des conversions explicites mais **sûres, vérifiées à la compilation**, entre types apparentés.

```cpp
static_cast<T>(expr)
```

### Utilise-le pour :

- Les conversions numériques qui peuvent perdre de la précision (le compilateur avertirait sinon) :
  ```cpp
  double d = 3.7;
  int    i = static_cast<int>(d);        // 3 — truncation is explicit
  ```
- Convertir entre types pointeurs apparentés dans une hiérarchie non polymorphe :
  ```cpp
  Base *b = new Derived();
  Derived *d = static_cast<Derived*>(b); // you promise b really points at a Derived
  ```
- Reconvertir un `void*` en pointeur typé :
  ```cpp
  void *raw = ...;
  int  *p   = static_cast<int*>(raw);
  ```
- Enum ↔ int, appels explicites de constructeurs, conversions définies par l'utilisateur.

### Ne compilera PAS :

- Ajouter ou retirer `const` (utilise `const_cast`).
- Réinterpréter des pointeurs sans rapport comme `int*` → `std::string*` (utilise `reinterpret_cast` — et remets en question tes choix de vie).
- Faire un downcast **à travers une hiérarchie sans rapport** : le compilateur ne peut pas vérifier la hiérarchie pour toi.

### Comment la machine le voit

Pour les conversions numériques, il émet une vraie instruction de conversion (`cvttsd2si` pour `double→int` sur x86). Pour les ajustements de pointeurs dans une hiérarchie de classes, il peut émettre **l'ajout d'un décalage calculé à la compilation** (pour l'héritage multiple). C'est tout — pas de vérification à l'exécution.

---

## 3. `dynamic_cast`

**But :** faire un downcast sûr d'un pointeur/une référence de base vers une dérivée, **avec une vérification à l'exécution**.

```cpp
dynamic_cast<Derived*>(base_ptr)    // returns NULL if the cast is invalid
dynamic_cast<Derived&>(base_ref)    // throws std::bad_cast if invalid
```

### Condition

La classe de base **doit être polymorphe** — elle doit avoir au moins une fonction `virtual`. Sinon il n'y a pas de vtable, et `dynamic_cast` n'a rien à vérifier.

```cpp
class Animal { public: virtual ~Animal() {} };       // has a vtable — OK
class Dog : public Animal {};
class Cat : public Animal {};

Animal *a = new Dog();
Dog *d = dynamic_cast<Dog*>(a);        // d == original pointer
Cat *c = dynamic_cast<Cat*>(a);        // c == NULL — runtime said "not a Cat"
```

### Comment la machine le voit

`dynamic_cast` parcourt le **type_info** de l'objet via la vtable :

```
a
│
├─► vptr ──► vtable ──► type_info "Dog"
│
└─► runtime: "is Dog derived-from-or-equal-to target? yes ⇒ return adjusted pointer"
                                                     "no  ⇒ return NULL"
```

Ce parcours à l'exécution est pourquoi `dynamic_cast` est plus lent que `static_cast`. Sur les chemins critiques, préfère revoir la conception plutôt que faire un downcast.

### Utilise-le pour :

- Le cas rare où tu tiens un `Base*` et dois faire quelque chose qui n'a de sens que pour une `Derived` précise.
- Du code de bibliothèque qui *doit* vérifier le vrai type (sérialiseurs, visiteurs).

### Règle empirique

Si tu dégaines `dynamic_cast`, demande-toi d'abord : « puis-je plutôt ajouter une fonction virtuelle à `Base`, pour que la sous-classe fasse elle-même la bonne chose ? ». La plupart du temps, oui. `dynamic_cast` est un dernier recours.

---

## 4. `const_cast`

**But :** ajouter ou retirer `const` (ou `volatile`) d'un type. C'est le **seul** cast capable de le faire.

```cpp
const int x = 5;
int *p = const_cast<int*>(&x);       // remove const from the pointer type
*p = 10;                              // UNDEFINED BEHAVIOR if x was originally const
```

### Le seul usage légitime

Dialoguer avec des API anciennes ou C qui prennent un `char*` là où un `const char*` serait correct :

```cpp
void legacy_print(char *s);          // C API, doesn't modify s but declared non-const

const std::string msg = "hello";
legacy_print(const_cast<char*>(msg.c_str()));    // safe — the API really doesn't modify
```

**Modifier un objet réellement const via `const_cast` est un comportement indéfini.** Le cast te permet seulement d'*exprimer* le changement de type ; il ne rend pas le stockage inscriptible.

### Comment la machine le voit

`const_cast` ne génère **aucune instruction**. `const` est une promesse faite à la compilation ; le cast efface juste la promesse du système de types.

### Règle empirique

Si tu te retrouves à écrire `const_cast`, tu as presque certainement un problème de conception. La bonne correction est généralement que la fonction qui a besoin du non-const prenne un paramètre non const dès le départ.

---

## 5. `reinterpret_cast`

**But :** réinterpréter le **motif de bits** d'une valeur comme un autre type. Aucune conversion n'a lieu ; le compilateur accepte juste de regarder la même mémoire à travers un autre type.

```cpp
int          n = 0x41424344;
const char  *s = reinterpret_cast<const char*>(&n);   // peek at the bytes
// s[0..3] are the bytes of n — endianness-dependent
```

### Utilise-le pour (rarement) :

- Du type-punning de bas niveau entre types pointeurs sans rapport.
- Convertir un pointeur en entier (`uintptr_t`) pour de la journalisation/du hachage.
- Du code matériel ou de sérialisation qui lit des dispositions d'octets fixes.

### Ce qu'il ne fait PAS :

- Il ne change **pas** les bits.
- Il n'ajoute ni ne retire **pas** `const` (il te faudrait aussi `const_cast`).
- Il ne vérifie **rien** — un mauvais usage est un UB.

### Comment la machine le voit

`reinterpret_cast` n'émet **aucune instruction**. La valeur renvoyée a exactement les mêmes bits que l'entrée. Tu as juste dit au compilateur « traite désormais ces bits comme le type T ».

### Règle empirique

Si tu dégaines `reinterpret_cast` dans un module CPP normal, arrête-toi. Tu veux presque certainement `static_cast` (pour du numérique) ou `dynamic_cast` (pour une hiérarchie). `reinterpret_cast`, c'est un tournevis pour enfoncer des clous — techniquement ça marche, en général c'est faux.

---

## 6. Comparaison côte à côte

| Cast                | Vérifié ?           | Coût à l'exécution | Change les bits ? | Usage typique                          |
|---------------------|---------------------|--------------------|-------------------|----------------------------------------|
| `static_cast`       | À la compilation    | Nul (ou conversion) | Parfois (num.)   | Conversions sûres entre types apparentés |
| `dynamic_cast`      | **À l'exécution**   | parcours de vtable | Non               | Downcast dans une hiérarchie polymorphe |
| `const_cast`        | Aucune              | Nul                | Non               | Retirer `const` pour des API anciennes  |
| `reinterpret_cast`  | Aucune              | Nul                | Non               | Réinterprétation du motif de bits       |
| `(T)expr` style C   | Aucune (n'importe quelle chaîne) | Variable | Variable    | **Jamais en C++**                       |

---

## 7. Quel cast choisir

Pose-toi ces questions dans l'ordre :

```
1. Am I just adding/removing const?            → const_cast
2. Am I going from Base* to Derived*
   in a polymorphic hierarchy, and I'm
   not 100% sure it's really a Derived?        → dynamic_cast
3. Is this a normal conversion the compiler
   would accept if I used a function call?     → static_cast
4. Am I reinterpreting raw memory?             → reinterpret_cast
5. Any other situation.                         → you're probably wrong, step back
```

---

## 8. RTTI — `typeid` et `dynamic_cast`

Le **RTTI** (Run-Time Type Information) est le mécanisme qui sous-tend `dynamic_cast`. Tu peux l'interroger directement :

```cpp
#include <typeinfo>

Animal *a = new Dog();

if (typeid(*a) == typeid(Dog))
    std::cout << "it's a Dog\n";

std::cout << typeid(*a).name() << '\n';   // implementation-defined mangled name
```

Deux règles :
- `typeid(*p)` sur un objet polymorphe renvoie le type **dynamique** (réel).
- `typeid(p)` sur un pointeur renvoie le type **statique** (déclaré) — presque jamais ce que tu veux.

Le RTTI a un coût : il ajoute un objet `type_info` à la vtable de chaque classe. Certains projets désactivent le RTTI avec `-fno-rtti`. À 42, le RTTI est supposé activé.

---

## 9. Dans CPP06

Le module est structuré autour des casts :

- **ex00 — Sérialisation.** Convertir une `std::string` en `int`, puis en `float`, puis en `double`. Choisir entre `static_cast` (numérique) et une simple analyse.
- **ex01 — Aller-retour de sérialisation.** Prendre un pointeur, le transformer en entier non signé, puis revenir. C'est l'usage d'école de `reinterpret_cast` :
  ```cpp
  uintptr_t serialize(Data *p)   { return reinterpret_cast<uintptr_t>(p); }
  Data*     deserialize(uintptr_t raw) { return reinterpret_cast<Data*>(raw); }
  ```
- **ex02 — Le vrai type.** À partir d'un `Base*`, découvrir vers quelle `Derived` il pointe réellement. C'est l'exercice de `dynamic_cast` :
  ```cpp
  if (dynamic_cast<A*>(base)) std::cout << "A\n";
  else if (dynamic_cast<B*>(base)) std::cout << "B\n";
  // or use references + try/catch for std::bad_cast
  ```

Le module est une visite guidée — à la fin, tu as utilisé chaque cast pour son usage prévu.

---

## 10. Pièges

- **Jamais de cast C dans du code C++.** Il contourne les distinctions ci-dessus. Le correcteur 42 le repérera.
- **`dynamic_cast` exige une base polymorphe.** Pas de fonction virtuelle → erreur de compilation. Au minimum, ajoute un destructeur `virtual`.
- **`dynamic_cast` sur des références lance une exception**, sur des pointeurs il renvoie NULL. Choisis selon que l'« échec » est acceptable ou non.
- **Modifier un objet réellement const via `const_cast` est un UB.** Ne retire le const que sur des choses qui ne sont pas vraiment const dans leur stockage.
- **`reinterpret_cast` entre types sans rapport suivi d'un déréférencement est presque toujours un UB** (aliasing strict). L'exception sûre : lire des octets en tant que `char*` / `unsigned char*`.
- **`static_cast` ne vérifie pas les hiérarchies de classes à l'exécution.** `static_cast<Dog*>(someAnimalPtr)` sur un vrai `Cat` compile très bien et explose à l'usage. Utilise `dynamic_cast` si tu n'es pas sûr.
- **L'arithmétique de pointeurs après un cast respecte la taille du *nouveau* type.** `reinterpret_cast<char*>(int_ptr) + 1` avance d'1 octet, pas de 4.
