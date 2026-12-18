# Référence des fonctions de la STL — conteneurs & algorithmes

> 🇬🇧 [English version](../../../../en/cpp/notions/advanced/ALGORITHMS.md)

> **En bref.** Deux moitiés. La **partie 1** recense chaque *fonction membre* de conteneur qui vaut la peine d'être connue, sous forme de matrice croisée entre conteneurs plus des notes par famille — ce que font `push_back`, `insert`, `find`, `erase`, `operator[]` et où ils existent. La **partie 2** est la **bibliothèque `<algorithm>`**, exhaustive pour le C++98, regroupée par tâche (recherche → modification → tri → opérations ensemblistes → tas → min/max → permutations). La **partie 3** complète avec `<numeric>` et `<functional>`. Tout est annoté avec la complexité et le piège C++98 (parce que la moitié des appels « standard » que tu verras en ligne sont du C++11+ et `-std=c++98 -Werror` les rejette).

Liens : [`STL.md`](STL.md) (le hub conceptuel) · [`TEMPLATES.md`](TEMPLATES.md) · [`MEMBER_FUNCTION_POINTERS.md`](MEMBER_FUNCTION_POINTERS.md) · plongées dans les conteneurs dans [`../containers/INDEX.md`](../containers/INDEX.md) · [`../io-errors/STRING_FUNCTIONS.md`](../io-errors/STRING_FUNCTIONS.md)

Headers que tu incluras :
```cpp
#include <algorithm>   // sort, find, copy, remove, transform, ... (the bulk)
#include <numeric>     // accumulate, inner_product, partial_sum, adjacent_difference
#include <functional>  // less, greater, plus, bind2nd, ptr_fun, ...
#include <iterator>    // back_inserter, ostream_iterator, distance, advance
#include <utility>     // pair, make_pair
```

---

## Table des matières

**Partie 0 — Comment lire ceci**
- [Le contrat d'itérateur sur lequel repose chaque algorithme](#Le%20contrat%20d'itérateur%20sur%20lequel%20repose%20chaque%20algorithme)
- [La liste des pièges C++98 (à mémoriser)](#La%20liste%20des%20pièges%20C%2B%2B98%20%28à%20mémoriser%29)

**Partie 1 — Fonctions membres des conteneurs**
1. [Fonctions communes à (presque) tous les conteneurs](#1.%20Fonctions%20communes%20à%20%28presque%29%20tous%20les%20conteneurs)
2. [Conteneurs séquentiels — `vector` / `deque` / `list`](#2.%20Conteneurs%20séquentiels%20%E2%80%94%20vector%20%2F%20deque%20%2F%20list)
3. [Les membres spéciaux de `std::list`](#3.%20Les%20membres%20spéciaux%20de%20std%3A%3Alist)
4. [Adaptateurs de conteneurs — `stack` / `queue` / `priority_queue`](#4.%20Adaptateurs%20de%20conteneurs%20%E2%80%94%20stack%20%2F%20queue%20%2F%20priority_queue)
5. [Conteneurs associatifs — `set` / `map` / `multiset` / `multimap`](#5.%20Conteneurs%20associatifs%20%E2%80%94%20set%20%2F%20map%20%2F%20multiset%20%2F%20multimap)
6. [`std::string` comme conteneur](#6.%20std%3A%3Astring%20comme%20conteneur)

**Partie 2 — La bibliothèque `<algorithm>` (exhaustive, C++98)**
7. [Opérations de séquence non modifiantes](#7.%20Opérations%20de%20séquence%20non%20modifiantes)
8. [Opérations de séquence modifiantes](#8.%20Opérations%20de%20séquence%20modifiantes)
9. [Partitionnement](#9.%20Partitionnement)
10. [Tri](#10.%20Tri)
11. [Recherche dichotomique (sur intervalles triés)](#11.%20Recherche%20dichotomique%20%28sur%20intervalles%20triés%29)
12. [Fusion & opérations ensemblistes (sur intervalles triés)](#12.%20Fusion%20%26%20opérations%20ensemblistes%20%28sur%20intervalles%20triés%29)
13. [Opérations de tas](#13.%20Opérations%20de%20tas)
14. [Min / max](#14.%20Min%20%2F%20max)
15. [Permutations & comparaison](#15.%20Permutations%20%26%20comparaison)

**Partie 3 — Compagnons**
16. [`<numeric>`](#16.%20%3Cnumeric%3E)
17. [`<functional>` — foncteurs & adaptateurs](#17.%20%3Cfunctional%3E%20%E2%80%94%20foncteurs%20%26%20adaptateurs)
18. [`<iterator>` — la colle](#18.%20%3Citerator%3E%20%E2%80%94%20la%20colle)
19. [Livre de recettes d'idiomes](#19.%20Livre%20de%20recettes%20d'idiomes)
20. [Ce qui n'est PAS en C++98](#20.%20Ce%20qui%20n'est%20PAS%20en%20C%2B%2B98)

---

## Le contrat d'itérateur sur lequel repose chaque algorithme

Chaque algorithme prend un **intervalle semi-ouvert** `[first, last)` — `last` est *un cran après* l'élément qui t'intéresse, exactement comme `end()`. L'élément à `last` n'est jamais touché.

```
   [first, last)   means   first, first+1, ..., last-1     (last excluded)

     v.begin()                                  v.end()
        │                                          │
        v                                          v
      ┌───┬───┬───┬───┬───┐
      │ a │ b │ c │ d │ e │
      └───┴───┴───┴───┴───┘
```

Un algorithme ne connaît jamais le conteneur — il appelle seulement `*it`, `++it`, éventuellement `--it` ou `it + n`. Ce qu'il a le droit d'appeler dépend de la **catégorie** de l'itérateur (voir [`STL.md` §7](STL.md#7.%20Catégories%20d'itérateurs)). La conséquence pratique :

| Catégorie | Conteneurs | Algorithmes qui en ont besoin |
|---|---|---|
| Accès aléatoire (`it + n`, `it[n]`, `it < it2`) | `vector`, `deque`, pointeurs bruts, `string` | `sort`, `nth_element`, `partial_sort`, `random_shuffle`, le `lower_bound` rapide |
| Bidirectionnel (`++`, `--`) | `list`, `set`, `map`, `multiset`, `multimap` | `reverse`, `next_permutation`, `inplace_merge`, `stable_partition` |
| Avant (`++` seulement, multi-passes) | `forward_list`* | `remove`, `unique`, `replace`, `rotate` |
| Entrée / sortie (une seule passe) | itérateurs de flux | `copy`, `find`, `count`, `transform`, `accumulate` |

\* `forward_list` est C++11 — pas dans ta boîte à outils. Listé par souci d'exhaustivité.

**La règle qui mord tout le monde :** `std::sort` a besoin d'itérateurs à accès aléatoire, donc **tu ne peux pas faire `std::sort` sur une `std::list` ni sur un `std::set`**. `list` a sa propre méthode `.sort()` ; `set` est déjà trié.

---

## La liste des pièges C++98 (à mémoriser)

Ces fonctions ont l'air standard, compilent sur les chaînes modernes, et **échouent avec `-std=c++98 -Werror`**. L'évaluation utilise le C++98.

| Tu pourrais vouloir… | Réalité | Substitut C++98 |
|---|---|---|
| `std::copy_if` | **C++11** | `std::remove_copy_if` avec un prédicat inversé |
| `std::all_of` / `any_of` / `none_of` | **C++11** | `std::find_if` / `std::count_if` et comparer |
| `std::find_if_not` | **C++11** | `std::find_if` avec `std::not1(pred)` |
| `std::iota` | **C++11** (`<numeric>`) | boucle à la main, ou `std::generate` avec un foncteur compteur |
| `std::is_sorted` / `is_heap` | **C++11** | `std::adjacent_find(b, e, greater)` pour vérifier le tri |
| `std::min({a,b,c})` (liste d'init) | **C++11** | imbriquer : `std::min(a, std::min(b, c))` |
| `map::at(k)` | **C++11** | `find` puis comparer à `end()` |
| `it = s.erase(it)` sur **set/map** | erase renvoie **`void`** en C++98 | `s.erase(it++);` (idiome du post-incrément) |
| `auto`, `for` sur intervalle, lambdas | **C++11** | écrire le type ; boucle par index/itérateur ; **foncteurs** (partie 3) |
| `vector::data()` | **C++11** | `&v[0]` (UB sur vide — protège avec `!empty()`) |
| `emplace` / `emplace_back` | **C++11** | `insert` / `push_back` (coûte une copie) |

> `erase(it)` sur un conteneur **séquentiel** (`vector`/`deque`/`list`) renvoie **bien** l'itérateur suivant en C++98 — seuls les conteneurs **associatifs** diffèrent. Cette asymétrie est LA surprise C++98 la plus fréquente.

---

# Partie 1 — Fonctions membres des conteneurs

## 1. Fonctions communes à (presque) tous les conteneurs

Elles existent sur pratiquement tous les conteneurs standard (sauf les adaptateurs — volontairement restreints, voir §4).

| Membre | Renvoie | Coût | Notes |
|---|---|---|---|
| `size()` | `size_type` | O(1)† | Nombre d'éléments. †`list::size()` est O(n) sur de vieilles libstdc++ — vrai O(1) depuis C++11. |
| `empty()` | `bool` | O(1) | **Toujours préférable à `size() == 0`** — correct pour tous les conteneurs, y compris les listes à taille en O(n). |
| `max_size()` | `size_type` | O(1) | Plafond théorique. Rarement utile. |
| `swap(other)` | `void` | O(1) | Échange les entrailles (pointeurs / racines d'arbre). Ne lance jamais, ne copie jamais d'éléments. |
| `begin()` / `end()` | itérateur | O(1) | `const_iterator` quand le conteneur est `const`. |
| `rbegin()` / `rend()` | reverse_iterator | O(1) | Parcourt de l'arrière vers l'avant. |
| `clear()` | `void` | O(n) | Détruit tous les éléments. **Ne libère pas la capacité d'un `vector`** (voir [`VECTOR.md` §9.9](../containers/VECTOR.md)). |
| `operator==`, `!=` | `bool` | O(n) | Élément par élément ; nécessite `T::operator==`. |
| `operator<`, `>`, `<=`, `>=` | `bool` | O(n) | Lexicographique ; nécessite `T::operator<`. |

La construction est uniforme aussi — chaque conteneur supporte la construction par défaut, par copie, par intervalle et (pour les séquentiels) par remplissage :

```cpp
std::vector<int> a;                       // empty
std::vector<int> b(other);                // copy
std::vector<int> c(first, last);          // range: copy [first, last) from anything iterable
std::vector<int> d(5, 42);                // fill: five 42s   (sequence containers only)
```

Le **constructeur par intervalle** est le convertisseur universel — il copie depuis *n'importe quelle* paire d'itérateurs compatible, y compris un tableau C ou un autre type de conteneur :

```cpp
int raw[] = {3, 1, 2};
std::set<int>    s(raw, raw + 3);         // array → set (sorts + dedups)
std::list<int>   l(s.begin(), s.end());   // set  → list
std::vector<int> v(l.begin(), l.end());   // list → vector
```

---

## 2. Conteneurs séquentiels — `vector` / `deque` / `list`

Le détail complet par conteneur (modèle mental, invalidation, efficacité) se trouve dans [`VECTOR.md`](../containers/VECTOR.md), [`DEQUE.md`](../containers/DEQUE.md), [`LIST.md`](../containers/LIST.md). Voici la matrice consolidée **qu'est-ce-qui-existe-où**.

| Membre | `vector` | `deque` | `list` | Coût | Note |
|---|:---:|:---:|:---:|---|---|
| `operator[]` / `at()` | ✅ | ✅ | ❌ | O(1) | `at` vérifie les bornes → lance `out_of_range` ; `[]` est UB hors limites. Pas d'accès aléatoire sur `list`. |
| `front()` / `back()` | ✅ | ✅ | ✅ | O(1) | UB sur vide (pas une exception). |
| `push_back()` / `pop_back()` | ✅ | ✅ | ✅ | O(1)* | Le push_back de `vector` est O(1) *amorti* (réallocation) ; `deque`/`list` sont en vrai O(1). |
| `push_front()` / `pop_front()` | ❌ | ✅ | ✅ | O(1) | `vector` ne l'a pas — l'insertion en tête y est en O(n). |
| `insert(pos, x)` | ✅ | ✅ | ✅ | vec/deque O(n), list O(1) | Surcharges `(pos, n, x)` et `(pos, first, last)` partout aussi. |
| `erase(pos)` / `erase(b, e)` | ✅ | ✅ | ✅ | vec/deque O(n), list O(1) | **Renvoie l'itérateur suivant** (conteneurs séquentiels). |
| `assign(n, x)` / `assign(first, last)` | ✅ | ✅ | ✅ | O(n) | Remplace tout le contenu ; peut réutiliser le stockage. |
| `resize(n[, x])` | ✅ | ✅ | ✅ | O(n) | Agrandit (remplissage par défaut ou par `x`) / rétrécit (détruit la fin). |
| `capacity()` / `reserve(n)` | ✅ | ❌ | ❌ | O(1) / O(n) | **`vector` uniquement.** Préallouer pour éviter les réallocations. |
| `swap(other)` | ✅ | ✅ | ✅ | O(1) | |
| `data()` | ✅ | ❌ | ❌ | O(1) | **C++11** — utilise `&v[0]` en C++98. |

```cpp
std::vector<int> v;
v.reserve(100);                 // vector-only: one allocation up front
v.push_back(10);                // amortized O(1)
v.insert(v.begin(), 5);         // O(n) — shifts everything right; deque/list don't

std::deque<int> d;
d.push_front(1);                // O(1) at both ends — deque's whole point
d.push_back(2);

std::list<int> l(v.begin(), v.end());
std::list<int>::iterator it = l.begin();
++it;
l.insert(it, 99);               // O(1) — no shifting in a linked list
it = l.erase(it);               // O(1), returns next (sequence-container rule)
```

> **L'invalidation des itérateurs diffère nettement.** `vector` : toute croissance invalide *tout*. `deque` : un push à l'un ou l'autre bout invalide les itérateurs mais **garde les références valides**. `list` : rien n'est invalidé sauf le nœud supprimé. La page de chaque conteneur a le tableau complet.

---

## 3. Les membres spéciaux de `std::list`

`list` échange l'accès aléatoire contre de la chirurgie structurelle en O(1). Ces membres n'existent *que* sur `list` (et `forward_list`), et c'est pour eux qu'on la choisit. Traitement complet dans [`LIST.md`](../containers/LIST.md).

| Membre | Ce qu'il fait | Coût |
|---|---|---|
| `splice(pos, other)` | Déplace **tous** les nœuds de `other` dans `*this` avant `pos`. Pas de copie, pas d'allocation — juste du rebranchement de pointeurs. `other` finit vide. | O(1) |
| `splice(pos, other, it)` | Déplace le seul nœud `it` depuis `other`. | O(1) |
| `splice(pos, other, first, last)` | Déplace un intervalle de nœuds. | O(1)† |
| `remove(value)` | Supprime **chaque** élément `== value`. (Membre du conteneur — différent de `std::remove`, qui ne peut pas vraiment supprimer.) | O(n) |
| `remove_if(pred)` | Supprime chaque élément qui satisfait `pred`. | O(n) |
| `unique()` | Réduit les éléments égaux **consécutifs** à un seul. Trie d'abord pour un dédoublonnage global. | O(n) |
| `merge(other)` | Fusionne deux listes **triées** en une liste triée, en déplaçant les nœuds (sans copie). `other` finit vide. | O(n) |
| `sort()` | Trie sur place (tri fusion). Utilise celle-ci — **`std::sort` ne marche pas sur une liste.** | O(n log n) |
| `reverse()` | Inverse l'ordre des nœuds sur place. | O(n) |

\† Le `splice` d'un intervalle est O(1) en C++98 si tu ne demandes pas `size()` ensuite sur une implémentation où la taille est en O(n) ; considère-le en O(1) pour le rebranchement, O(distance) si la taille doit être recalculée.

```cpp
std::list<int> a, b;
// ... fill both, sorted ...
a.merge(b);                     // a := sorted union (with dups), b := empty. Zero copies.
a.unique();                     // drop consecutive duplicates
a.remove_if(IsNegative());      // erase all negatives in one O(n) pass
```

> **Pourquoi `list::remove` et pas `std::remove` ?** Le `std::remove` libre (partie 2, §8) ne fait que *décaler* les survivants et te donne une nouvelle fin logique — il ne peut pas raccourcir le conteneur, parce que les algorithmes ne connaissent pas les conteneurs. `list::remove` est un vrai membre qui détache et libère les nœuds.

---

## 4. Adaptateurs de conteneurs — `stack` / `queue` / `priority_queue`

Les adaptateurs **enveloppent** un conteneur séquentiel et exposent une interface volontairement minuscule. **Pas d'itérateurs, pas de `begin()`, pas d'accès aléatoire.** Détail : [`STACK.md`](../containers/STACK.md), [`QUEUE.md`](../containers/QUEUE.md), [`PRIORITY_QUEUE.md`](../containers/PRIORITY_QUEUE.md).

| Membre | `stack` (LIFO) | `queue` (FIFO) | `priority_queue` (tas max) |
|---|:---:|:---:|:---:|
| `push(x)` | ✅ | ✅ | ✅ (O(log n)) |
| `pop()` | ✅ | ✅ | ✅ (O(log n)) — **renvoie `void`** |
| `top()` | ✅ | ❌ | ✅ (O(1)) |
| `front()` / `back()` | ❌ | ✅ / ✅ | ❌ |
| `size()` / `empty()` | ✅ | ✅ | ✅ |
| Conteneur sous-jacent par défaut | `deque` | `deque` | `vector` |

```cpp
std::stack<int> s;
s.push(1); s.push(2);
int x = s.top();                // 2  — read BEFORE pop
s.pop();                        // void! it does NOT return the element

std::priority_queue<int> pq;    // max-heap by default
pq.push(3); pq.push(9); pq.push(1);
pq.top();                       // 9
// min-heap: pass the comparator (see §17)
std::priority_queue<int, std::vector<int>, std::greater<int> > minpq;
```

> **La règle cardinale :** `pop()` sur les trois adaptateurs renvoie `void`. Toujours `top()` (ou `front()`) *d'abord*, puis `pop()`. Appeler `top()` sur un adaptateur vide est un UB — protège avec `empty()`.

Tu peux changer le conteneur sous-jacent au niveau du type : `std::stack<int, std::vector<int> >`. `queue` interdit un `vector` en dessous (il lui faut `pop_front`).

---

## 5. Conteneurs associatifs — `set` / `map` / `multiset` / `multimap`

Triés, basés sur des clés, en O(log n), adossés à un arbre équilibré. Les itérateurs sont **bidirectionnels** et parcourent dans l'**ordre trié des clés**. Détail : [`SET.md`](../containers/SET.md), [`MAP.md`](../containers/MAP.md), [`MULTISET.md`](../containers/MULTISET.md), [`MULTIMAP.md`](../containers/MULTIMAP.md).

| Membre | `set` | `map` | `multiset` | `multimap` | Coût | Note |
|---|:---:|:---:|:---:|:---:|---|---|
| `insert(x)` | ✅ | ✅ | ✅ | ✅ | O(log n) | Les versions uniques renvoient `pair<iterator,bool>` ; les versions multi renvoient `iterator`. |
| `insert(hint, x)` | ✅ | ✅ | ✅ | ✅ | O(1) amorti | Un bon indice rend l'insertion en masse O(n) au lieu de O(n log n). |
| `erase(key)` | ✅ | ✅ | ✅ | ✅ | O(log n) | Renvoie le **nombre supprimé** (`size_type`). |
| `erase(it)` | ✅ | ✅ | ✅ | ✅ | O(1) amorti | **Renvoie `void` en C++98** — utilise `erase(it++)`. |
| `find(key)` | ✅ | ✅ | ✅ | ✅ | O(log n) | Itérateur vers l'élément, ou `end()`. |
| `count(key)` | ✅ | ✅ | ✅ | ✅ | O(log n) | 0/1 pour les uniques ; le vrai compte pour les multi. |
| `lower_bound(k)` | ✅ | ✅ | ✅ | ✅ | O(log n) | Premier élément **non inférieur** à `k`. |
| `upper_bound(k)` | ✅ | ✅ | ✅ | ✅ | O(log n) | Premier élément **strictement supérieur** à `k`. |
| `equal_range(k)` | ✅ | ✅ | ✅ | ✅ | O(log n) | `pair(lower_bound, upper_bound)` — l'outil quotidien des multi-conteneurs. |
| `operator[](k)` | ❌ | ✅ | ❌ | ❌ | O(log n) | **map uniquement.** Insère une valeur par défaut si absente — le fameux piège. |
| `key_comp()` / `value_comp()` | ✅ | ✅ | ✅ | ✅ | O(1) | Les objets de comparaison, si tu dois reproduire l'ordre. |

```cpp
std::map<std::string, int> ages;
ages["Alice"] = 30;                          // [] inserts if absent
ages.insert(std::make_pair("Bob", 25));      // insert won't overwrite existing

// Read WITHOUT risk of inserting:
std::map<std::string, int>::iterator it = ages.find("Carol");
if (it != ages.end())
    std::cout << it->first << " = " << it->second << "\n";   // pair<const K, V>

// multi-container: get all values for a key
std::multimap<std::string, int> mm;
std::pair<std::multimap<std::string,int>::iterator,
          std::multimap<std::string,int>::iterator> r = mm.equal_range("k");
for (std::multimap<std::string,int>::iterator i = r.first; i != r.second; ++i)
    std::cout << i->second << "\n";
```

> **Deux pièges C++98 propres à ces conteneurs :**
> 1. **`erase(it)` renvoie `void`.** L'habitude des conteneurs séquentiels `it = m.erase(it)` ne compile pas. Utilise l'idiome du post-incrément :
> ```cpp
> for (std::map<K,V>::iterator it = m.begin(); it != m.end(); ) {
>     if (cond(it)) m.erase(it++);   // evaluate it, advance, THEN erase the old position
>     else          ++it;
> }
> ```
> 2. **Utilise le `lower_bound` *membre*, pas celui de `<algorithm>`.** `std::lower_bound(s.begin(), s.end(), k)` *marche* sur un `set` mais est en **O(n)** — l'algorithme libre a besoin d'accès aléatoire pour sa dichotomie, et les itérateurs d'arbre n'avancent que d'un pas à la fois. `s.lower_bound(k)` parcourt l'arbre en vrai O(log n).

---

## 6. `std::string` comme conteneur

`std::string` est `std::basic_string<char>` — un conteneur séquentiel avec des méthodes de texte en plus. Elle supporte `operator[]`, `at`, `begin`/`end`, `push_back`, `insert`, `erase`, `size`, `empty`, `clear`, plus les spécifiques aux chaînes `find`, `substr`, `c_str`, `append`, `+`. Liste complète des méthodes : [`../io-errors/STRING_FUNCTIONS.md`](../io-errors/STRING_FUNCTIONS.md). Comme ses itérateurs sont à accès aléatoire, tout `<algorithm>` marche dessus :

```cpp
std::string s = "hello";
std::sort(s.begin(), s.end());                              // "ehllo"
std::reverse(s.begin(), s.end());                           // "ollhe"
std::transform(s.begin(), s.end(), s.begin(), ::toupper);   // "OLLHE"
```

---

# Partie 2 — La bibliothèque `<algorithm>` (exhaustive, C++98)

Chaque algorithme ci-dessous est dans `<algorithm>` et existe en C++98. Tout ce qui est C++11+ est signalé au §20. Le schéma de nommage à intérioriser :
- Le suffixe **`_if`** → prend un *prédicat* au lieu d'une valeur (`find` → `find_if`).
- Le suffixe **`_copy`** → écrit les résultats dans un intervalle de sortie séparé au lieu de modifier sur place (`remove` → `remove_copy`).
- Beaucoup acceptent un **comparateur / prédicat** final optionnel — cette surcharge est indiquée en ligne.

## 7. Opérations de séquence non modifiantes

Elles lisent un intervalle ; elles ne le réordonnent ni ne l'écrivent jamais.

| Fonction | Forme de la signature | Renvoie | Coût | Ce qu'elle fait |
|---|---|---|---|---|
| `for_each` | `(first, last, fn)` | une copie de `fn` | O(n) | Appelle `fn(*it)` sur chacun. Renvoie le foncteur — pratique pour les accumulateurs **à état**. |
| `find` | `(first, last, val)` | itérateur | O(n) | Premier élément `== val`, sinon `last`. |
| `find_if` | `(first, last, pred)` | itérateur | O(n) | Premier élément pour lequel `pred(*it)` est vrai. |
| `find_end` | `(first, last, s_first, s_last)` | itérateur | O(n·m) | Dernière occurrence du sous-intervalle. |
| `find_first_of` | `(first, last, s_first, s_last)` | itérateur | O(n·m) | Premier élément égal à *n'importe quel* élément du second intervalle. |
| `adjacent_find` | `(first, last[, pred])` | itérateur | O(n) | Premier endroit où deux éléments **consécutifs** correspondent. À inverser pour vérifier un tri. |
| `count` | `(first, last, val)` | `difference_type` | O(n) | Combien sont `== val`. |
| `count_if` | `(first, last, pred)` | `difference_type` | O(n) | Combien satisfont `pred`. |
| `mismatch` | `(first, last, first2[, pred])` | `pair<It1,It2>` | O(n) | Première position où deux intervalles diffèrent. |
| `equal` | `(first, last, first2[, pred])` | `bool` | O(n) | Deux intervalles sont-ils égaux élément par élément ? (Le second doit être au moins aussi long.) |
| `search` | `(first, last, s_first, s_last)` | itérateur | O(n·m) | Première occurrence d'un sous-intervalle (recherche façon sous-chaîne). |
| `search_n` | `(first, last, count, val)` | itérateur | O(n) | Première suite de `count` `val` consécutifs. |

```cpp
// Linear find — works on ANY container (this is what easyfind wraps in CPP08):
std::vector<int>::iterator it = std::find(v.begin(), v.end(), 42);
if (it != v.end()) { /* found at *it */ }

// for_each with a stateful functor returns the functor back, holding the result:
struct Sum { long total; Sum() : total(0) {} void operator()(int n) { total += n; } };
Sum s = std::for_each(v.begin(), v.end(), Sum());
std::cout << s.total << "\n";

// count_if with a parametrized functor (see §17):
int big = std::count_if(v.begin(), v.end(), GreaterThan(100));
```

## 8. Opérations de séquence modifiantes

Elles écrivent dans un intervalle ou le réordonnent. **La famille `remove`/`unique` ne rétrécit PAS le conteneur** — voir l'idiome erase-remove (§19).

| Fonction | Forme de la signature | Renvoie | Coût | Ce qu'elle fait |
|---|---|---|---|---|
| `copy` | `(first, last, d_first)` | itérateur de fin de sortie | O(n) | Copie vers l'avant dans `d_first…`. Les intervalles ne doivent pas se chevaucher de gauche à droite. |
| `copy_backward` | `(first, last, d_last)` | début de sortie | O(n) | Copie de l'arrière vers l'avant — à utiliser quand les intervalles se chevauchent et que la destination est *après* la source. |
| `swap` | `(a, b)` | `void` | O(1) | Échange deux objets. (Dans `<algorithm>` en C++98 ; déplacé dans `<utility>` en C++11.) |
| `swap_ranges` | `(first, last, first2)` | fin du 2e | O(n) | Échange deux intervalles de même longueur élément par élément. |
| `iter_swap` | `(it_a, it_b)` | `void` | O(1) | Échange les deux éléments pointés. |
| `transform` | `(first, last, d_first, unary_fn)` | fin de sortie | O(n) | Écrit `fn(*it)` dans la destination. **Opération map.** |
| `transform` | `(first, last, first2, d_first, binary_fn)` | fin de sortie | O(n) | Combine deux intervalles : `fn(*a, *b)`. |
| `replace` | `(first, last, old, new)` | `void` | O(n) | Remplace chaque `old` par `new` sur place. |
| `replace_if` | `(first, last, pred, new)` | `void` | O(n) | Remplace là où `pred` est vrai. |
| `replace_copy` / `replace_copy_if` | `(…, d_first, …)` | fin de sortie | O(n) | Pareil, en écrivant dans un intervalle de destination. |
| `fill` | `(first, last, val)` | `void` | O(n) | Met chaque élément à `val`. |
| `fill_n` | `(first, n, val)` | fin de sortie | O(n) | Met les `n` premiers éléments. |
| `generate` | `(first, last, gen)` | `void` | O(n) | Affecte `gen()` à chacun (foncteur appelé par élément). |
| `generate_n` | `(first, n, gen)` | fin de sortie | O(n) | Les `n` premiers depuis `gen()`. |
| `remove` | `(first, last, val)` | nouvelle fin logique | O(n) | **Décale** les non-`val` vers l'avant ; la fin est du déchet. À associer à `erase`. |
| `remove_if` | `(first, last, pred)` | nouvelle fin logique | O(n) | Pareil, par prédicat. |
| `remove_copy` / `remove_copy_if` | `(…, d_first, …)` | fin de sortie | O(n) | Copie seulement les éléments conservés. `remove_copy_if` + `not1` est le `copy_if` du C++98. |
| `unique` | `(first, last[, pred])` | nouvelle fin logique | O(n) | Réduit les éléments égaux **consécutifs**. Trie d'abord pour un dédoublonnage global. |
| `unique_copy` | `(first, last, d_first[, pred])` | fin de sortie | O(n) | Copie en retirant les doublons consécutifs. |
| `reverse` | `(first, last)` | `void` | O(n) | Inverse sur place (nécessite le bidirectionnel). |
| `reverse_copy` | `(first, last, d_first)` | fin de sortie | O(n) | Copie inversée dans la destination. |
| `rotate` | `(first, middle, last)` | `void` (C++98) | O(n) | Fait tourner pour que `middle` devienne le nouveau premier. |
| `rotate_copy` | `(first, middle, last, d_first)` | fin de sortie | O(n) | Copie tournée. |
| `random_shuffle` | `(first, last[, rng])` | `void` | O(n) | Mélange. **Déprécié en C++14 / supprimé en C++17** — correct en C++98, mais sache que c'est une impasse ; le code moderne utilise `std::shuffle`. |

```cpp
// transform = map. Square every element into a new vector:
std::vector<int> out(v.size());
std::transform(v.begin(), v.end(), out.begin(), Square());

// transform with two inputs = zip-with. Element-wise sum of a and b into c:
std::transform(a.begin(), a.end(), b.begin(), c.begin(), std::plus<int>());

// fill / generate
std::fill(v.begin(), v.end(), 0);
std::generate(v.begin(), v.end(), Counter());   // 0,1,2,3,... if Counter() returns then ++

// remove does NOT erase — see §19 for the full idiom:
v.erase(std::remove(v.begin(), v.end(), 0), v.end());
```

> **Pourquoi `remove` ne peut pas supprimer (lis ça une fois, économise des heures) :** les algorithmes ne détiennent que des itérateurs, jamais le conteneur, donc ils ne peuvent pas appeler `erase` ni changer `size()`. `std::remove` fait la seule chose possible — faire glisser les survivants vers l'avant et renvoyer l'endroit où finissent désormais les « vraies » données. La fin restante existe toujours. Tu termines le travail avec le propre `erase(new_end, end())` du conteneur.

## 9. Partitionnement

| Fonction | Signature | Renvoie | Coût | Ce qu'elle fait |
|---|---|---|---|---|
| `partition` | `(first, last, pred)` | point de partition | O(n) | Réordonne pour que tous les `pred`-vrai précèdent tous les `pred`-faux. **L'ordre au sein des groupes n'est pas préservé.** |
| `stable_partition` | `(first, last, pred)` | point de partition | O(n log n) | Pareil, mais **préserve l'ordre relatif** dans chaque groupe. |

L'itérateur renvoyé pointe sur le premier élément du second groupe (faux) :

```cpp
std::vector<int>::iterator mid =
    std::stable_partition(v.begin(), v.end(), IsEven());
// [v.begin(), mid) are even (original order kept); [mid, v.end()) are odd.
```

## 10. Tri

| Fonction | Signature | Coût | Ce qu'elle fait |
|---|---|---|---|
| `sort` | `(first, last[, cmp])` | O(n log n) | Introsort sur place. **Pas stable.** Nécessite des itérateurs à accès aléatoire. |
| `stable_sort` | `(first, last[, cmp])` | O(n log n)† | Préserve l'ordre des éléments égaux. †O(n log²n) s'il ne peut pas obtenir de mémoire de travail. |
| `partial_sort` | `(first, middle, last[, cmp])` | O(n log k) | Trie juste assez pour que `[first, middle)` contienne les k plus petits, triés. Le reste est indéterminé. |
| `partial_sort_copy` | `(first, last, d_first, d_last[, cmp])` | O(n log k) | Les k premiers dans une destination séparée (éventuellement plus petite). |
| `nth_element` | `(first, nth, last[, cmp])` | **O(n)** en moyenne | Place l'élément qui *serait* à `nth` si c'était trié ; tout ce qui précède est ≤, tout ce qui suit est ≥. La voie rapide vers une médiane / un percentile. |

```cpp
std::sort(v.begin(), v.end());                          // ascending
std::sort(v.begin(), v.end(), std::greater<int>());     // descending (functor, §17)
std::sort(v.begin(), v.end(), ByLength());              // custom: strict weak ordering

// "Top 3 smallest, sorted; I don't care about the rest" — cheaper than a full sort:
std::partial_sort(v.begin(), v.begin() + 3, v.end());

// Median without sorting the whole thing — O(n):
std::nth_element(v.begin(), v.begin() + v.size()/2, v.end());
int median = v[v.size()/2];
```

> **Contrat du comparateur :** `cmp(a, b)` doit être un **ordre faible strict** — ne renvoyer `true` que lorsque `a` précède strictement `b`, et `cmp(a, a)` doit être `false`. Un comparateur `<=` (qui renvoie vrai sur égalité) le viole et peut **segfault** ou boucler. Dans le doute, calque-le sur `std::less`.

## 11. Recherche dichotomique (sur intervalles triés)

Elles exigent que l'intervalle soit déjà **trié selon le même critère**. Toutes font O(log n) *comparaisons* — mais ne sont en O(log n) *au total* que sur des itérateurs à accès aléatoire ; sur une `list`, elles se dégradent en O(n) parce qu'avancer l'itérateur est linéaire (utilise la version membre du conteneur sur `set`/`map`).

| Fonction | Renvoie | Ce qu'elle fait |
|---|---|---|
| `lower_bound(first, last, val[, cmp])` | itérateur | Première position où `val` pourrait être inséré sans casser l'ordre — c.-à-d. premier élément **non inférieur** à `val`. |
| `upper_bound(first, last, val[, cmp])` | itérateur | Premier élément **strictement supérieur** à `val`. |
| `equal_range(first, last, val[, cmp])` | `pair<It,It>` | `(lower_bound, upper_bound)` — toute la suite égale à `val`. |
| `binary_search(first, last, val[, cmp])` | `bool` | Juste « est-il présent ? » — pas de position. |

```cpp
std::sort(v.begin(), v.end());
std::vector<int>::iterator it = std::lower_bound(v.begin(), v.end(), key);
bool found = (it != v.end() && *it == key);   // lower_bound alone doesn't confirm equality

// This is the BitcoinExchange (CPP09) pattern: "value at the closest date <= query".
// lower_bound gives first >= query; step back one for "closest not after".
```

## 12. Fusion & opérations ensemblistes (sur intervalles triés)

Les deux intervalles d'entrée doivent être **triés**. La sortie est triée. C'est ainsi que tu fais des unions/intersections sans construire de `set`.

| Fonction | Renvoie | Ce qu'elle fait |
|---|---|---|
| `merge(f1,l1, f2,l2, d_first[, cmp])` | fin de sortie | Fusionne deux intervalles triés en une destination triée. |
| `inplace_merge(first, middle, last[, cmp])` | `void` | Fusionne sur place deux sous-intervalles triés consécutifs `[first,middle)` et `[middle,last)`. (Colonne vertébrale du tri fusion / PmergeMe.) |
| `includes(f1,l1, f2,l2[, cmp])` | `bool` | Le second intervalle trié est-il un sous-ensemble du premier ? |
| `set_union(f1,l1, f2,l2, d_first[, cmp])` | fin de sortie | A ∪ B (chaque élément max(countA, countB) fois). |
| `set_intersection(…)` | fin de sortie | A ∩ B. |
| `set_difference(…)` | fin de sortie | A \ B (dans A, pas dans B). |
| `set_symmetric_difference(…)` | fin de sortie | Dans exactement un de A, B. |

```cpp
// a, b are sorted vectors. Compute the intersection into c:
std::vector<int> c;
std::set_intersection(a.begin(), a.end(),
                      b.begin(), b.end(),
                      std::back_inserter(c));   // back_inserter: grow c as we go (§18)
```

## 13. Opérations de tas

Un tas ici est un tas max stocké dans un intervalle à accès aléatoire (un `vector`, en général). C'est ce que `std::priority_queue` utilise sous le capot — n'y recours que si tu as besoin directement de la forme tableau.

| Fonction | Signature | Coût | Ce qu'elle fait |
|---|---|---|---|
| `make_heap(first, last[, cmp])` | | O(n) | Réorganise l'intervalle en tas valide ; max en `first`. |
| `push_heap(first, last[, cmp])` | | O(log n) | Après avoir fait `push_back` d'un nouvel élément, le fait remonter à sa place. |
| `pop_heap(first, last[, cmp])` | | O(log n) | Déplace le max en `last-1` ; puis tu fais `pop_back`. |
| `sort_heap(first, last[, cmp])` | | O(n log n) | Transforme un tas en intervalle trié (détruit la propriété de tas). |

```cpp
std::vector<int> v;  // ...filled...
std::make_heap(v.begin(), v.end());           // v[0] is now the max
v.push_back(99);
std::push_heap(v.begin(), v.end());           // restore heap including the new 99
std::pop_heap(v.begin(), v.end());            // max moved to back
int max = v.back();  v.pop_back();            // and removed
```

> `std::is_heap` / `std::is_heap_until` sont **C++11** — indisponibles.

## 14. Min / max

| Fonction | Renvoie | Coût | Note |
|---|---|---|---|
| `min(a, b[, cmp])` | la plus petite valeur | O(1) | Deux arguments seulement en C++98 — **pas de liste d'init** `min({a,b,c})`. Imbrique : `min(a, min(b, c))`. |
| `max(a, b[, cmp])` | la plus grande valeur | O(1) | Même restriction. |
| `min_element(first, last[, cmp])` | itérateur | O(n) | Itérateur vers le plus petit. `end()` si l'intervalle est vide. |
| `max_element(first, last[, cmp])` | itérateur | O(n) | Itérateur vers le plus grand. |

```cpp
int lo = *std::min_element(v.begin(), v.end());
int hi = *std::max_element(v.begin(), v.end());
// longestSpan() in CPP08's Span exercise is exactly hi - lo.
```

> `std::minmax` et `std::minmax_element` (une passe pour les deux) sont **C++11**.

## 15. Permutations & comparaison

| Fonction | Renvoie | Coût | Ce qu'elle fait |
|---|---|---|---|
| `next_permutation(first, last[, cmp])` | `bool` | O(n) | Réarrange vers la permutation lexicographiquement supérieure suivante. Renvoie `false` et revient à la première permutation (triée) quand c'était la dernière. |
| `prev_permutation(first, last[, cmp])` | `bool` | O(n) | La permutation précédente. |
| `lexicographical_compare(f1,l1, f2,l2[, cmp])` | `bool` | O(n) | `<` en ordre du dictionnaire entre deux intervalles. Le moteur derrière l'`operator<` des conteneurs. |

```cpp
std::vector<int> v;  // must be SORTED to enumerate all permutations
std::sort(v.begin(), v.end());
do {
    /* use this permutation of v */
} while (std::next_permutation(v.begin(), v.end()));
```

---

# Partie 3 — Compagnons

## 16. `<numeric>`

Quatre replis numériques. **`std::iota` est C++11 — absent ici.**

| Fonction | Signature | Renvoie | Ce qu'elle fait |
|---|---|---|---|
| `accumulate` | `(first, last, init[, binop])` | le résultat du repli | Somme, ou repli avec une opération binaire personnalisée. |
| `inner_product` | `(first1, last1, first2, init[, op1, op2])` | le résultat | Produit scalaire, ou repli généralisé sur deux intervalles. |
| `partial_sum` | `(first, last, d_first[, binop])` | fin de sortie | Totaux cumulés : `out[i] = in[0]+…+in[i]`. |
| `adjacent_difference` | `(first, last, d_first[, binop])` | fin de sortie | `out[0]=in[0]`, `out[i]=in[i]-in[i-1]`. L'inverse de `partial_sum`. |

```cpp
int total = std::accumulate(v.begin(), v.end(), 0);                 // sum
long prod  = std::accumulate(v.begin(), v.end(), 1L, std::multiplies<long>());  // product
double dot = std::inner_product(a.begin(), a.end(), b.begin(), 0.0);            // a·b
```

> **Choisis le bon type pour `init`.** `accumulate(v.begin(), v.end(), 0)` sur un `vector<double>` somme dans un **`int`** et tronque — le type de l'accumulateur *est* le type de `init`. Utilise délibérément `0.0` (ou `0L`).

## 17. `<functional>` — foncteurs & adaptateurs

Le C++98 n'a pas de lambdas. Un **foncteur** est une classe avec `operator()` ; tu passes une *instance* là où un appelable est attendu. La norme en fournit des tout faits. (Plongée : [`STL.md` §10](STL.md#10.%20Foncteurs%20%E2%80%94%20la%20réponse%20du%20C%2B%2B98%20aux%20lambdas), et `operator()` lui-même dans [`MEMBER_FUNCTION_POINTERS.md`](MEMBER_FUNCTION_POINTERS.md).)

**Foncteurs tout faits** (chacun templaté sur `T`) :

| Groupe | Foncteurs |
|---|---|
| Arithmétique | `plus`, `minus`, `multiplies`, `divides`, `modulus`, `negate` |
| Comparaison | `equal_to`, `not_equal_to`, `greater`, `less`, `greater_equal`, `less_equal` |
| Logique | `logical_and`, `logical_or`, `logical_not` |

```cpp
std::sort(v.begin(), v.end(), std::greater<int>());                  // descending
std::transform(a.begin(), a.end(), b.begin(), out.begin(), std::plus<int>());
std::priority_queue<int, std::vector<int>, std::greater<int> > minheap;  // min-heap
```

**Adaptateurs** — transforment des fonctions ordinaires / des foncteurs binaires en le prédicat unaire que veut un algorithme. (Tous **dépréciés en C++11**, mais c'est la boîte à outils du C++98. Le remplaçant moderne, ce sont les lambdas, que tu n'as pas.)

| Adaptateur | Transforme… | …en |
|---|---|---|
| `not1(pred)` | un prédicat unaire | sa négation |
| `not2(pred)` | un prédicat binaire | sa négation |
| `bind1st(f, x)` | un `f` binaire | un unaire `f(x, ·)` |
| `bind2nd(f, x)` | un `f` binaire | un unaire `f(·, x)` |
| `ptr_fun(fp)` | un pointeur de fonction libre | un foncteur (pour pouvoir le `bind`/`not`) |
| `mem_fun(&C::m)` | une fonction membre | un foncteur prenant un `C*` |
| `mem_fun_ref(&C::m)` | une fonction membre | un foncteur prenant un `C&` |

```cpp
// "count elements > 5" using bind2nd + greater, no custom functor:
int n = std::count_if(v.begin(), v.end(),
                      std::bind2nd(std::greater<int>(), 5));

// "copy out the elements that are NOT spaces" — C++98 copy_if:
std::remove_copy_if(s.begin(), s.end(), std::back_inserter(out),
                    std::bind2nd(std::equal_to<char>(), ' '));

// call a member on every element of a vector<Widget*>:
std::for_each(ptrs.begin(), ptrs.end(), std::mem_fun(&Widget::draw));
```

En pratique, ces adaptateurs deviennent vite illisibles (des `bind2nd(not2(...))` imbriqués). Pour tout ce qui n'est pas trivial, **écris un foncteur nommé** — c'est plus clair et c'est l'idiome standard du cursus 42 :

```cpp
struct GreaterThan {
    int n;
    GreaterThan(int v) : n(v) {}
    bool operator()(int x) const { return x > n; }
};
int n = std::count_if(v.begin(), v.end(), GreaterThan(5));
```

Pour rendre un foncteur compatible avec `bind`, fais-le dériver de `std::unary_function<Arg, Result>` ou `std::binary_function<Arg1, Arg2, Result>` (ils fournissent juste les `typedef` que cherchent les adaptateurs).

## 18. `<iterator>` — la colle

Les algorithmes qui *écrivent* (`copy`, `transform`, `remove_copy`, `set_*`) ont besoin d'un itérateur de destination. Si le conteneur de destination est vide, tu ne peux pas leur donner `dest.begin()` (il n'y a nulle part où écrire). Les **itérateurs d'insertion** règlent ça en appelant `push_back` / `insert` sous le capot.

| Utilitaire | Ce qu'il fait |
|---|---|
| `back_inserter(c)` | Itérateur de sortie qui fait `push_back` dans `c`. Le cheval de trait. |
| `front_inserter(c)` | Fait `push_front` (donc `deque`/`list`, pas `vector`). |
| `inserter(c, pos)` | Fait `insert` à `pos` (marche aussi pour les conteneurs associatifs). |
| `ostream_iterator<T>(os, sep)` | Itérateur de sortie qui écrit dans un flux — affiche un intervalle en une ligne. |
| `istream_iterator<T>(is)` | Itérateur d'entrée qui lit des `T` depuis un flux jusqu'à EOF. |
| `distance(first, last)` | Nombre de pas entre deux itérateurs (O(1) en accès aléatoire, O(n) sinon). |
| `advance(it, n)` | Déplace `it` de `n` (la seule façon portable de faire `+n` sur un itérateur sans accès aléatoire). |

```cpp
// Grow the destination as the algorithm produces output:
std::vector<int> evens;
std::remove_copy_if(v.begin(), v.end(), std::back_inserter(evens), IsOdd());

// Print a range without a loop:
std::copy(v.begin(), v.end(), std::ostream_iterator<int>(std::cout, " "));
std::cout << "\n";

// Read all ints from stdin into a vector:
std::vector<int> nums((std::istream_iterator<int>(std::cin)),
                       std::istream_iterator<int>());   // note: extra parens dodge the
                                                        // "most vexing parse"
```

---

## 19. Livre de recettes d'idiomes

La poignée de schémas composés qui reviennent sans cesse. Mémorise les formes.

**Erase–remove — supprimer toutes les correspondances en O(n) :**
```cpp
v.erase(std::remove(v.begin(), v.end(), value), v.end());          // by value
v.erase(std::remove_if(v.begin(), v.end(), IsBad()), v.end());     // by predicate
```
`std::remove` décale les survivants vers l'avant et renvoie la nouvelle fin ; `erase` coupe la fin morte. Sans ça, tu écris une suppression-dans-une-boucle en O(n²) facile à rater. (Sur une `list`, préfère le membre `l.remove_if(IsBad())`.)

**Sort + unique — dédoublonnage global :**
```cpp
std::sort(v.begin(), v.end());
v.erase(std::unique(v.begin(), v.end()), v.end());
```
`unique` ne supprime que les doublons *consécutifs*, donc on trie d'abord.

**Réduire un vector à sa taille (pas de `shrink_to_fit` en C++98) :**
```cpp
std::vector<int>(v).swap(v);     // copy holds exactly size() capacity; swap it in
std::vector<int>().swap(v);      // or fully release: empty + capacity 0
```

**Supprimer les pointeurs possédés par un conteneur, puis le vider :**
```cpp
for (std::vector<T*>::iterator it = v.begin(); it != v.end(); ++it)
    delete *it;
v.clear();
```
Pas de pointeurs intelligents en C++98 (`std::auto_ptr` est cassé dans les conteneurs — ne le stocke jamais). C'est toi qui possèdes le `delete`. Voir [`../fundamentals/MEMORY.md`](../fundamentals/MEMORY.md).

**Supprimer en itérant sur un conteneur associatif (le contournement du retour `void`) :**
```cpp
for (std::map<K,V>::iterator it = m.begin(); it != m.end(); ) {
    if (drop(it)) m.erase(it++);   // post-increment: it advances, old copy gets erased
    else          ++it;
}
```

**Afficher n'importe quel intervalle en une ligne :**
```cpp
std::copy(c.begin(), c.end(), std::ostream_iterator<T>(std::cout, " "));
```

---

## 20. Ce qui n'est PAS en C++98

Liste de rejet rapide — si tu vois ça dans un tutoriel, trouve la forme C++98 plus haut.

| Symbole | Introduit en | Utilise plutôt |
|---|---|---|
| `copy_if` | C++11 | `remove_copy_if` + `not1` / prédicat inversé |
| `all_of`, `any_of`, `none_of` | C++11 | `find_if` / `count_if` + comparaison |
| `find_if_not` | C++11 | `find_if` + `not1(pred)` |
| `is_sorted`, `is_sorted_until` | C++11 | `adjacent_find` avec un comparateur `>` |
| `is_heap`, `is_heap_until` | C++11 | — (fais simplement confiance à ton propre `make_heap`) |
| `min`/`max` avec `{liste d'init}` | C++11 | imbriquer des appels à deux arguments |
| `minmax`, `minmax_element` | C++11 | `min_element` + `max_element` séparés |
| `iota` | C++11 (`<numeric>`) | boucle à la main ou `generate` + foncteur compteur |
| `shuffle` | C++11 | `random_shuffle` (lui-même mort après C++17) |
| `move`, `move_backward` | C++11 | `copy` / `copy_backward` |
| `emplace`, `emplace_back`, `emplace_front` | C++11 | `insert` / `push_back` / `push_front` |
| `cbegin`, `cend` | C++11 | `const_iterator` depuis un conteneur `const` |
| `auto`, `for` sur intervalle, lambdas | C++11 | écrire le type ; boucle explicite ; foncteurs (§17) |
| `std::function`, `std::bind` | C++11 | pointeurs de fonction + `bind1st`/`bind2nd`, ou foncteurs nommés |
| `unordered_set`, `unordered_map` | C++11 | `set` / `map` (O(log n), pas O(1), mais triés) |

---

> **Résumé en une ligne.** Les conteneurs te donnent `push_back` / `insert` / `find` / `erase` (fais attention à ceux qui renvoient `void` en C++98) ; `<algorithm>` te donne tout ce qui opère sur `[first, last)` — recherche, modification, tri, opérations ensemblistes, tas, min/max ; colle le tout avec des foncteurs et des itérateurs d'insertion. Quand une fonction a l'air standard mais ne compile pas avec `-std=c++98`, regarde le §20.
