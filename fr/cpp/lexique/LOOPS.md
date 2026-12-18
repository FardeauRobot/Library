# `for` / `while` / `do` / `break` / `continue` — les boucles

> 🇬🇧 [English version](../../../en/cpp/lexique/LOOPS.md)

> **En bref.** Trois formes de boucle : `while` (test d'abord), `do…while` (test après — le corps s'exécute au moins une fois), `for` (init + test + pas sur une ligne). `break` sort de la boucle ; `continue` saute à l'itération suivante. Toutes se compilent en la même chose : un saut conditionnel vers l'arrière.

Voir aussi : [`IF_ELSE.md`](IF_ELSE.md) · [`SWITCH.md`](SWITCH.md) · [`RETURN_GOTO.md`](RETURN_GOTO.md)

---

## 1. Les trois formes

```cpp
while (cond) { body; }            // 0..n times

do { body; } while (cond);        // 1..n times — note the ;

for (init; cond; step) { body; }  // the counting idiom
```

```
   while:            do…while:          for:
   ┌─► cond ─false─►exit   ┌─► body        init
   │     │true             │     │           │
   │   body                │   cond ─false─►exit ◄── cond ─false─┐
   └─────┘                 └─true┘           │true               │
                                           body → step ──────────┘
```

**Choisir :** compter sur un intervalle connu → `for`. Attendre une condition → `while`. « Exécuter une fois, puis peut-être encore » (menus, invites de nouvelle tentative) → `do…while`.

## 2. Le `for` canonique du C++98

```cpp
for (int i = 0; i < n; ++i)                 // index loop
for (std::string::size_type i = 0; i < s.size(); ++i)  // string-safe
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it)  // STL
```

- La variable de boucle déclarée dans `init` **meurt avec la boucle** — sa portée est la boucle.
- Les itérateurs se comparent avec `!=`, pas `<` — tous les itérateurs ne supportent pas `<`.
- Pas de `for` sur intervalle (`for (x : v)`) — c'est du C++11. Repère-le, signale-le, réécris-le.

## 3. `break` et `continue`

```cpp
for (int i = 0; i < n; ++i) {
    if (skip(i))  continue;   // → jump to ++i
    if (found(i)) break;      // → jump past the loop
    process(i);
}
```

- Les deux agissent seulement sur la boucle englobante **la plus intérieure**. Pas de `break` étiqueté en C++ — sortir proprement de boucles imbriquées, c'est le travail d'une fonction + `return`, ou d'un drapeau.
- Un `break` dans un `switch` dans une boucle sort du **switch**, pas de la boucle. Piège classique.

## 4. Pièges

**Boucle infinie par faute de frappe :**

```cpp
for (unsigned i = n; i >= 0; --i)   // 💥 unsigned is ALWAYS >= 0
```

**Erreur de un (off-by-one) :** `<` vs `<=`. Idiome : intervalles semi-ouverts `[0, n)` — commence à 0, teste avec `<`, et taille, compte et index sont tous d'accord.

**Modifier un conteneur pendant qu'on le parcourt** — invalide les itérateurs. Voir les règles d'invalidation dans [`VECTOR.md`](../notions/containers/VECTOR.md).

**`while (cin >> x)`** est la bonne boucle de lecture — elle teste l'*état du flux* après la lecture, pas avant :

```cpp
int x;
while (std::cin >> x)   // stops on EOF or bad input
    total += x;
```

## 5. Astuces

- Préfère `++i` à `i++` dans les boucles — pour les itérateurs, `i++` fait une copie. Habitude gratuite, gain occasionnel.
- Sors les invariants : n'appelle pas dans la condition des équivalents coûteux de `v.size()`.
- Un corps de boucle plus long qu'un écran demande à devenir une fonction.
