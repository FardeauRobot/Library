# `bool` / `true` / `false` — un vrai type booléen, pas juste un int

> 🇬🇧 [English version](../../../en/cpp/lexique/BOOL.md)

> **En bref.** `bool` est un type intégré du C++ avec deux valeurs : `true` et `false`. Conceptuellement un bit ; en pratique **un octet** de stockage. La conversion implicite depuis/vers les entiers est autorisée (tout non-zéro → `true`, zéro → `false`), et c'est la source de la plupart des surprises.

Voir aussi : [`CONST.md`](CONST.md) · [`OPERATOR.md`](OPERATOR.md)

---

## 1. Les bases

```cpp
bool b1 = true;
bool b2 = false;
bool b3 = (x > 0);           // any expression yielding true/false works

if (b1) { ... }              // direct test — clean
```

Le C n'avait pas de `bool`. Il utilisait `int` et une convention (`0` = faux, tout le reste = vrai). Le C++ a ajouté un vrai type booléen avec les littéraux `true` et `false`.

---

## 2. Disposition en mémoire — pourquoi un octet et pas un bit ?

Un `bool` pourrait en principe être stocké sur un seul bit. En pratique, toutes les implémentations C++ font `sizeof(bool) == 1` parce que :

- Les octets sont adressables individuellement — les bits non. `&myBool` a besoin d'une vraie adresse.
- Aligner plusieurs variables bool sur des frontières d'octets permet au CPU de lire chacune en une seule instruction.
- Les structs mixtes demanderaient une logique d'extraction de bits coûteuse si les booléens faisaient moins d'un octet.

```
   bool b;
   ┌──────┐
   │ 0x01 │     stored as a full byte (or 0x00 for false)
   └──────┘     1 byte = 8 bits, but only the LSB conventionally used
```

Le motif de bits de `true` dépend de l'implémentation, mais il est **conventionnel** — en général 0x01. `false` vaut toujours 0x00.

`std::vector<bool>` est une **exception** célèbre : il entasse les booléens dans des bits, ce qui casse l'interface habituelle de `std::vector<T>` (tu ne peux pas prendre `&v[0]` pour obtenir un vrai `bool*`). Ne compte pas sur lui pour se comporter comme un conteneur normal.

```cpp
struct Flags {
    bool a;        // 1 byte
    bool b;        // 1 byte
    bool c;        // 1 byte
    bool d;        // 1 byte
};                  // sizeof = 4 (compactly packed without padding for char-aligned)

struct Mixed {
    int  i;        // 4
    bool b;        // 1
};                  // sizeof = 8 (4 + 1 + 3 tail padding)
```

---

## 3. Conversions implicites — le piège

```cpp
int n = 42;
bool b = n;                  // OK — true (any nonzero int → true)
bool c = 0;                  // false (only zero → false)

if (n) { ... }               // legal — n != 0 means "true"

bool a = true;
int  i = a;                  // OK — i == 1
int  j = false;              // OK — j == 0
```

C'est pratique *et* source d'erreurs :

```cpp
bool ok = false;
ok = process();              // process returns int — caller never knows return value lost detail
```

Ou :

```cpp
void f(bool flag);
void g(int  n);

f(42);                       // implicit int → bool → true. surprising?
g(true);                     // implicit bool → int → 1.
```

La plupart des guides de style recommandent de tester explicitement :

```cpp
if (n != 0) { ... }          // explicit
if (p != 0) { ... }          // explicit (NULL pointer test)
```

Mais le C++ idiomatique accepte aussi :

```cpp
if (n) { ... }
if (p) { ... }
```

Choisis un style et sois cohérent.

---

## 4. Opérateurs booléens

```cpp
&&    logical AND, short-circuits
||    logical OR,  short-circuits
!     logical NOT
```

Court-circuit signifie :

```cpp
if (p != 0 && p->isValid()) { ... }     // safe — p->isValid() not called if p is null
```

L'opérande de droite n'est évalué que si nécessaire. Ne casse pas ça avec des expressions à effets de bord à droite :

```cpp
if (cheap() || expensive()) { ... }     // expensive() skipped when cheap() is true
```

### `&&` / `||` ne sont PAS bit à bit

Faciles à confondre avec `&` et `|` :

```cpp
bool a, b;
a && b;          // logical: short-circuit, returns true/false
a &  b;          // bitwise: evaluates both, returns true/false (same result for bools but no short-circuit)
```

Pour des `bool`, la valeur du résultat est la même, mais la sémantique diffère. **Utilise `&&`/`||` pour la logique** et réserve `&`/`|` aux vraies opérations bit à bit sur les entiers.

---

## 5. Arithmétique booléenne — oui, c'est légal

```cpp
bool a = true;
bool b = false;

int sum = a + b + a;        // 1 + 0 + 1 = 2 — legal but weird
```

Additionner des bools comme des ints est techniquement valide grâce à la conversion implicite. N'écris pas de code comme ça — exprime l'intention clairement avec des casts explicites ou des compteurs.

Un idiome utile tout de même :

```cpp
int trueCount = 0;
trueCount += (x > 0);       // adds 1 if true, 0 if false
trueCount += (y > 0);
trueCount += (z > 0);
```

Une façon compacte de compter les conditions satisfaites.

---

## 6. Afficher des bools

```cpp
std::cout << true;            // 1
std::cout << false;           // 0

std::cout << std::boolalpha;  // switch to "true"/"false" mode
std::cout << true;            // true
std::cout << std::noboolalpha;
std::cout << true;            // 1 again
```

`std::boolalpha` de `<ios>` (inclus par `<iostream>`) active des booléens lisibles. Persistant — s'applique au flux jusqu'à réinitialisation.

---

## 7. Les booléens dans les conditions — les contextes de conversion

Le standard C++ parle de « conversion contextuelle en bool ». Partout où une condition est attendue (`if`, `while`, `for`, ternaire `?:`, `&&`, `||`, `!`), l'opérande est converti en `bool`. Donc :

```cpp
int *p = ...;
if (p) { ... }          // p converts to bool: nonzero pointer → true

std::string s = ...;
if (s.empty()) { ... }  // s.empty() returns bool — direct test
```

Dans tes propres classes, tu peux activer ça avec `operator bool()` (C++98) — mais c'est une pente glissante :

```cpp
class Smart {
public:
    operator bool() const { return _ptr != 0; }
};

Smart s;
if (s) { ... }          // OK
int n = s + 1;          // ALSO OK in C++98 — implicit bool→int→arithmetic
```

La chaîne implicite provoque des bugs subtils. L'`explicit operator bool()` du C++11 corrige ça ; le C++98 n'a pas d'opérateurs de conversion explicites. Le contournement façon norme 42 est d'exposer plutôt une méthode nommée comme `isValid()`.

---

## 8. Astuces et techniques

### 8.1 Les paramètres `bool` nuisent à la lisibilité

```cpp
sendEmail(addr, true, false);        // what do these flags mean?
```

Remplace-les par des enums nommés :

```cpp
enum Format { TEXT, HTML };
enum Priority { NORMAL, URGENT };

sendEmail(addr, HTML, NORMAL);       // self-documenting
```

### 8.2 Ne compare pas explicitement à true/false

```cpp
if (b == true)  { ... }     // verbose
if (b == false) { ... }     // verbose

if (b)  { ... }             // idiomatic
if (!b) { ... }             // idiomatic
```

### 8.3 Évite `bool` dans les boucles numériques serrées

```cpp
bool flags[100];           // 100 bytes
unsigned char flags[100];  // also 100 bytes, but works with bitwise ops
```

Pour un stockage de bits dense, utilise `std::bitset<N>` (taille à la compilation) ou `std::vector<bool>` (taille à l'exécution — mais attention à l'interface proxy).

### 8.4 Renvoyer un bool depuis `operator==` etc.

```cpp
bool operator==(const C&) const;
bool operator< (const C&) const;
bool operator!=(const C&) const;
```

Signatures standard. Toujours `bool`.

### 8.5 Le court-circuit de `||` / `&&` est une fonctionnalité

```cpp
// safely walk a list
while (node && node->isValid()) {
    process(node);
    node = node->next;
}
```

C'est l'un des schémas les plus idiomatiques du C et du C++. Sers-t'en.

### 8.6 Ne surcharge pas `&&` / `||` / `,`

Les versions surchargées ne court-circuitent pas (les deux opérandes sont évalués). Surprenant ; presque toujours faux. Voir [`OPERATOR.md`](OPERATOR.md).

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| Un argument `bool` se convertit silencieusement depuis un int | Conversion implicite int→bool | Teste explicitement (`if (n != 0)`) ou utilise des enums nommés |
| La sortie est `1`/`0` au lieu de `true`/`false` | Pas de `std::boolalpha` | `std::cout << std::boolalpha << b;` |
| `vector<bool>` ne peut pas renvoyer un vrai `bool*` | Spécialisé pour entasser des bits | Utilise `std::vector<char>` si tu veux un « vecteur de bools » avec l'interface habituelle |
| Une surcharge d'opérateur ne court-circuite pas | `operator&&` / `operator||` personnalisés | Ne les surcharge pas |

---

## 10. Résumé visuel

```
              ┌──────────────────────────────────────────────┐
              │   keyword: bool                              │
              │       values: true, false                    │
              │       size:   typically 1 byte               │
              └────────────────────┬─────────────────────────┘
                                   │
              ┌────────────────────┼─────────────────────────┐
              ▼                    ▼                         ▼
        operations              implicit conv         use cases
        ────────────            ─────────────         ──────────
        && ||  short-           bool ↔ int            flags, conditions,
        circuit logical         bool ↔ pointer        return types of
        !      negation         (any non-zero is      predicates,
        true/false              true)                 operator ==/!=/<
        literals
                                CAN be subtle —
                                use !=0 explicit
                                tests when in doubt.

       memory: 1 byte (8 bits)        std::vector<bool> packs to bits
       printing: 1/0 by default       std::boolalpha for true/false
       avoid bool params              prefer named enums
```

---

## 11. Entraînement

1. Pourquoi `sizeof(bool) == 1` et pas `sizeof(bool) == 0` (un seul bit) ? *(L'octet est la plus petite unité adressable ; les bools ont besoin d'adresses pour `&b`, le passage de paramètres, etc.)*
2. Qu'affiche `std::cout << true;` ? *(`1` par défaut ; `true` si tu as activé `std::boolalpha` sur le flux.)*
3. Pourquoi `if (n)` marche-t-il quand `n` est un `int` ? *(Conversion contextuelle en bool : zéro → faux, tout le reste → vrai.)*
4. Pourquoi surcharger `operator&&` est-il rarement une bonne idée ? *(Les surcharges perdent la sémantique de court-circuit — les deux opérandes sont évalués, ce qui surprend tous les lecteurs.)*
