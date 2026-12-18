# `<cmath>` — la bibliothèque mathématique du C++

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/CMATH.md)

`<cmath>` est l'enveloppe C++ autour du header C `<math.h>`. Chaque fonction
vit dans le namespace `std::` (et, comme les noms C d'origine sont aussi
réexportés globalement dans la plupart des implémentations, souvent aussi en portée globale —
ne compte pas dessus, préfère `std::sqrt`).

En **C++98**, la plupart de ces fonctions existent en trois variantes, une par
type flottant :
- `double f(double)` — sans suffixe
- `float  ff(float)` — suffixe `f` (par ex. `sqrtf`)
- `long double fl(long double)` — suffixe `l` (par ex. `sqrtl`)

Le sujet 42 du Mod 02 autorise `roundf` de `<cmath>` pour les exercices en
virgule fixe. C'est la version C99 suffixée `float`.

---

## Valeur absolue & signe

| Fonction | Signification |
|---|---|
| `abs(int)` | valeur absolue entière (de `<cstdlib>`, mais utilisable ici aussi) |
| `fabs(double)` | valeur absolue flottante — utilise celle-ci pour `float`/`double` |
| `fmod(x, y)` | reste flottant de `x / y`, du même signe que `x` |

Piège : `abs` sur un `double` convertit silencieusement en `int` en C89 ; prends
toujours `fabs` avec les flottants.

---

## Puissances & racines

| Fonction | Signification |
|---|---|
| `sqrt(x)` | racine carrée ; indéfinie pour `x < 0` (renvoie NaN) |
| `pow(base, exp)` | `base^exp` ; fonctionne avec des exposants non entiers |
| `exp(x)` | `e^x` |

`pow(x, 0.5)` équivaut à `sqrt(x)` mais en plus lent — préfère `sqrt`.

---

## Logarithmes

| Fonction | Signification |
|---|---|
| `log(x)` | logarithme népérien, base `e`. Indéfini pour `x <= 0` |
| `log10(x)` | logarithme en base 10 |

Pour une base quelconque : `log(x) / log(base)`.

---

## Trigonométrie (radians)

| Fonction | Signification |
|---|---|
| `sin(x)` / `cos(x)` / `tan(x)` | les trois habituelles |
| `asin(x)` / `acos(x)` | sinus/cosinus inverses ; l'entrée doit être dans `[-1, 1]` |
| `atan(x)` | tangente inverse, renvoie une valeur dans `(-π/2, π/2)` |
| `atan2(y, x)` | tangente inverse de `y/x`, renvoie une valeur dans `(-π, π]` — tient compte du quadrant, donc préfère-la à `atan(y/x)` pour les vecteurs |

Degrés ↔ radians : `rad = deg * π / 180`. Il n'y a pas de π intégré, donc
déclare `const double PI = 3.14159265358979323846;` ou utilise `acos(-1.0)`.

---

## Fonctions hyperboliques

| Fonction | Signification |
|---|---|
| `sinh(x)` | `(e^x - e^-x) / 2` |
| `cosh(x)` | `(e^x + e^-x) / 2` |
| `tanh(x)` | `sinh(x) / cosh(x)` |

`asinh`/`acosh`/`atanh` n'existent qu'à partir de **C++11** — indisponibles
en mode c++98.

---

## Arrondi

| Fonction | Signification |
|---|---|
| `ceil(x)` | plus petit entier ≥ `x`, renvoyé en `double` |
| `floor(x)` | plus grand entier ≤ `x`, renvoyé en `double` |
| `roundf(x)` | **C99** — entier le plus proche, les égalités s'éloignent de zéro (variante `float`). `round` et `trunc` n'apparaissent officiellement qu'en C++11, mais `roundf` est couramment disponible dans les chaînes de compilation C++98 — c'est pourquoi le Mod 02 l'autorise. |

Le cast `(int)x` tronque vers zéro, ce qui n'est **pas** la même chose que
`floor(x)` pour les nombres négatifs (`(int)-0.7 == 0`, `floor(-0.7) == -1`).

Utilisé dans le Mod 02 ex01 pour convertir un `float` en valeur brute en virgule fixe :
`raw = roundf(f * (1 << bits));`.

---

## Manipulation des flottants

| Fonction | Signification |
|---|---|
| `frexp(x, &exp)` | découpe `x` en une mantisse normalisée dans `[0.5, 1)` et un exposant de puissance de deux stocké via `exp` |
| `ldexp(x, exp)` | l'inverse de `frexp` : renvoie `x * 2^exp` |
| `modf(x, &intpart)` | découpe `x` en sa partie entière (écrite via le pointeur) et sa partie fractionnaire (renvoyée) |

On en a rarement besoin dans les exercices, mais c'est utile pour inspecter
la disposition IEEE-754 sans passer par un reinterpret-cast.

---

## Valeurs spéciales & classification

`<cmath>` en C++98 ne fournit **pas** `isnan`/`isinf` comme fonctions
standard — elles sont C++11. En c++98, tu peux détecter NaN grâce au fait
que `x != x` est vrai si et seulement si `x` est NaN, et `HUGE_VAL` est la constante
d'infini `double`.

```cpp
bool is_nan(double x) { return x != x; }
bool is_inf(double x) { return x == HUGE_VAL || x == -HUGE_VAL; }
```

---

## Ce qui n'est **pas** dans le `<cmath>` du C++98

N'utilise pas celles-ci dans les modules 42 (le c++98 est imposé) :

- `round`, `trunc`, `nearbyint` — C++11
- `log2`, `exp2`, `cbrt`, `hypot` — C++11
- `asinh`, `acosh`, `atanh` — C++11
- `tgamma`, `lgamma`, `erf`, `erfc` — C++11
- `isnan`, `isinf`, `isfinite`, `isnormal` en tant que fonctions — C++11
  (les macros C99 de `<math.h>` peuvent marcher selon le compilateur)

Si un exercice a besoin de l'une d'elles, soit le sujet l'autorisera
explicitement (comme le Mod 02 pour `roundf`), soit il attendra que tu la
réimplémentes à la main.

---

## Un exemple minimal commenté

```cpp
#include <cmath>
#include <iostream>

int main() {
    double x = 2.0;
    std::cout << "sqrt(2)    = " << std::sqrt(x)       << '\n';
    std::cout << "pow(2, 10) = " << std::pow(x, 10)    << '\n';
    std::cout << "sin(π/2)   = " << std::sin(std::acos(-1.0) / 2) << '\n';
    std::cout << "ceil(-0.5) = " << std::ceil(-0.5)    << '\n';
    std::cout << "floor(-0.5)= " << std::floor(-0.5)   << '\n';
    std::cout << "roundf(-0.5)=" << std::roundf(-0.5f) << '\n'; // -1
    return 0;
}
```

Compile avec `c++ -Wall -Wextra -Werror -std=c++98 main.cpp` — pas besoin de `-lm`
sous Linux en C++ (la bibliothèque mathématique est liée par `c++`).
