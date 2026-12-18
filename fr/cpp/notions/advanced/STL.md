# La STL — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/advanced/STL.md)

La **Standard Template Library** est la collection de structures de données et d'algorithmes prêts à l'emploi, génériques et efficaces, de la bibliothèque standard C++. Apprends-la une fois et tu ne recoderas plus jamais une liste chaînée ou un tri à la main.

La STL repose sur trois pieds :

```
    CONTAINERS         ITERATORS           ALGORITHMS
    (store data)  ◄──►  (walk data)  ◄──►  (process data)

    vector              begin/end            sort
    list                ++/--                find
    map                  *                   copy
    stack               -> and .             accumulate
    ...                 ...                  ...
```

Le coup de génie : les algorithmes ne savent pas sur quel conteneur ils travaillent — ils parlent à des **itérateurs**, que chaque conteneur fournit. Un seul `sort` marche sur tout conteneur dont les itérateurs sont à accès aléatoire. Un seul `find` marche sur presque tout.

---

## Table des matières

1. [La philosophie](#1.%20La%20philosophie)
2. [Vue d'ensemble des conteneurs](#2.%20Vue%20d'ensemble%20des%20conteneurs)
3. [Conteneurs séquentiels](#3.%20Conteneurs%20séquentiels)
4. [Adaptateurs de conteneurs](#4.%20Adaptateurs%20de%20conteneurs)
5. [Conteneurs associatifs](#5.%20Conteneurs%20associatifs)
6. [Itérateurs](#6.%20Itérateurs)
7. [Catégories d'itérateurs](#7.%20Catégories%20d'itérateurs)
8. [Algorithmes](#8.%20Algorithmes)
9. [`std::pair` et `std::make_pair`](#9.%20std%3A%3Apair%20et%20std%3A%3Amake_pair)
10. [Foncteurs — la réponse du C++98 aux lambdas](#10.%20Foncteurs%20%E2%80%94%20la%20réponse%20du%20C%2B%2B98%20aux%20lambdas)
11. [Dans CPP08 — itérateurs + conteneurs templates](#11.%20Dans%20CPP08%20%E2%80%94%20itérateurs%20%2B%20conteneurs%20templates)
12. [Dans CPP09 — choisir le bon conteneur](#12.%20Dans%20CPP09%20%E2%80%94%20choisir%20le%20bon%20conteneur)
13. [Antisèche : quel conteneur quand](#13.%20Antisèche%20%3A%20quel%20conteneur%20quand)
14. [Règles empiriques](#14.%20Règles%20empiriques)
15. [Pièges](#15.%20Pièges)

---

## 1. La philosophie

La STL sépare trois choses que les langages confondent habituellement :

- **Ce que tu stockes** — le conteneur.
- **Comment tu le parcours** — l'itérateur.
- **Ce que tu en fais** — l'algorithme.

Un `std::sort` se moque de trier un tableau, un `vector` ou une `deque`. Il appelle `*it`, `++it`, `swap`. Tout itérateur qui supporte ces opérations marche. C'est l'unité de composition.

```cpp
std::vector<int> v; v.push_back(3); v.push_back(1); v.push_back(2);
std::sort(v.begin(), v.end());       // 1, 2, 3

int arr[] = {3, 1, 2};
std::sort(arr, arr + 3);              // raw pointers are iterators too
```

C'est pour ça que les templates comptent : la STL marche parce que chaque conteneur expose des types et des opérations sur lesquels les algorithmes peuvent compter. Voir [TEMPLATES.md](TEMPLATES.md).

---

## 2. Vue d'ensemble des conteneurs

Trois familles :

| Famille | Exemples | Accès par |
|---|---|---|
| **Séquentiels** | [`vector`](../containers/VECTOR.md), [`list`](../containers/LIST.md), [`deque`](../containers/DEQUE.md), [`string`](../io-errors/STRING_FUNCTIONS.md) | Position (index, itérateur) |
| **Adaptateurs de conteneurs** | [`stack`](../containers/STACK.md), [`queue`](../containers/QUEUE.md), [`priority_queue`](../containers/PRIORITY_QUEUE.md) | Opérations restreintes sur une séquence |
| **Associatifs** | [`set`](../containers/SET.md), [`map`](../containers/MAP.md), [`multiset`](../containers/MULTISET.md), [`multimap`](../containers/MULTIMAP.md) | Clé |

> **Besoin de profondeur ?** Cette page est la vue d'ensemble. Chaque conteneur ci-dessus renvoie vers une plongée dédiée dans [`cpp/containers/`](../containers/INDEX.md) — API complète, tableau des complexités, règles d'invalidation des itérateurs, conseils d'efficacité et exemples commentés pour chaque conteneur.

Tous exigent :
```cpp
#include <vector>     // and so on — one header per container
```

---

## 3. Conteneurs séquentiels

### `std::vector<T>` — le choix par défaut

Un tableau dynamique. Mémoire contiguë, accès aléatoire rapide, push_back en O(1) amorti.

```cpp
#include <vector>

std::vector<int> v;
v.push_back(10);
v.push_back(20);
v[0];                            // 10 — O(1)
v.size();                        // 2
v.begin(); v.end();              // iterators

std::vector<int> w(5, 42);       // [42, 42, 42, 42, 42]
std::vector<int> x(v);           // copy
std::vector<int> y(v.begin(), v.end());   // range copy
```

**Quand l'utiliser :** ton choix par défaut. Rapide, ami du cache, simple.

Opérations clés :

| Op | Coût |
|---|---|
| `v[i]` | O(1) |
| `v.push_back(x)` | O(1) amorti |
| `v.pop_back()` | O(1) |
| `v.insert(it, x)` | O(n) — décale |
| `v.erase(it)` | O(n) — décale |
| `v.size()`, `v.empty()` | O(1) |

**Piège :** insérer/supprimer invalide les itérateurs (et parfois tous, si la capacité doit grandir).

### `std::list<T>` — liste doublement chaînée

Insertion/suppression rapides n'importe où, pas d'accès aléatoire.

```cpp
#include <list>

std::list<int> l;
l.push_back(1);
l.push_front(0);
l.size();                        // 2
// l[0];                         // NO — list has no operator[]

std::list<int>::iterator it = l.begin();
++it;
l.insert(it, 99);                // insert before position — O(1)
l.erase(it);                     // O(1)
```

**Quand l'utiliser :** beaucoup d'insertions/suppressions au milieu ; pas besoin d'accès aléatoire ; besoin de stabilité des itérateurs/références après insertion.

### `std::deque<T>` — file à double extrémité

Accès aléatoire comme un vector, mais push/pop aux deux bouts en O(1). Implémentée comme une suite de blocs — *pas* contiguë.

```cpp
#include <deque>

std::deque<int> d;
d.push_back(1);
d.push_front(0);
d[0];                            // 0 — O(1)
```

**Quand l'utiliser :** tu as besoin de push/pop rapides aux deux bouts **et** d'accès aléatoire. Sinon, vector.

### `std::string`

Techniquement un conteneur séquentiel (c'est `std::basic_string<char>`). Voir [STRING_FUNCTIONS.md](../io-errors/STRING_FUNCTIONS.md).

---

## 4. Adaptateurs de conteneurs

Ils **enveloppent** un conteneur séquentiel et exposent une interface restreinte.

### `std::stack<T>` — LIFO

```cpp
#include <stack>

std::stack<int> s;
s.push(1);
s.push(2);
s.top();                         // 2
s.pop();                         // removes top; returns void (NOT the element!)
s.size();
s.empty();
```

Pas d'itérateurs. Pas d'accès aléatoire. `pop` ne renvoie rien — tu appelles d'abord `top()`, puis `pop()`.

**Conteneur sous-jacent par défaut :** `std::deque`. Tu peux le changer :
```cpp
std::stack<int, std::vector<int> > sv;
```

### `std::queue<T>` — FIFO

```cpp
#include <queue>

std::queue<int> q;
q.push(1);
q.push(2);
q.front();                       // 1 — oldest
q.back();                        // 2 — newest
q.pop();                         // removes front
```

### `std::priority_queue<T>` — tas max par défaut

```cpp
#include <queue>

std::priority_queue<int> pq;
pq.push(3);
pq.push(1);
pq.push(5);
pq.top();                        // 5 — largest first
pq.pop();
```

Tas min : passe `std::greater<T>` comme comparateur (voir §10).

---

## 5. Conteneurs associatifs

Ils gardent les éléments **triés par clé** (avec `<` par défaut) et offrent find/insert/erase en O(log n). Implémentés comme des arbres binaires de recherche équilibrés (arbres rouge-noir, typiquement).

### `std::set<T>` — valeurs uniques, triées

```cpp
#include <set>

std::set<int> s;
s.insert(3);
s.insert(1);
s.insert(3);                     // ignored — already present
// Iteration walks in sorted order:
for (std::set<int>::iterator it = s.begin(); it != s.end(); ++it)
    std::cout << *it << ' ';     // "1 3"

s.find(3);                       // iterator to 3, or s.end() if missing
s.count(3);                      // 0 or 1
s.erase(3);                      // by value
```

### `std::map<Key, Value>` — clés uniques, triées par clé

```cpp
#include <map>

std::map<std::string, int> ages;
ages["Alice"] = 30;
ages["Bob"]   = 25;

std::map<std::string, int>::iterator it = ages.find("Alice");
if (it != ages.end())
    std::cout << it->first << " = " << it->second << '\n';

// Iteration walks keys in sorted order
for (std::map<std::string, int>::iterator it = ages.begin(); it != ages.end(); ++it)
    std::cout << it->first << " = " << it->second << '\n';
```

**Le type des éléments est `std::pair<const Key, Value>`.** C'est pour ça que tu fais `it->first` (clé) et `it->second` (valeur).

**Piège :** `ages["nobody"]` **insère une entrée construite par défaut** si la clé n'est pas présente. Utilise `find` si tu veux éviter ça.

### `std::multiset<T>` et `std::multimap<Key, Value>`

Comme `set` / `map`, mais les doublons sont autorisés.

```cpp
std::multiset<int> ms;
ms.insert(1); ms.insert(1); ms.insert(2);
ms.count(1);                     // 2
```

---

## 6. Itérateurs

> Plongée : [`ITERATORS.md`](ITERATORS.md) — catégories, `iterator_traits`, adaptateurs, invalidation, écrire les tiens.

Un itérateur est un « pointeur généralisé ». Il répond aux mêmes opérations qu'un pointeur : `*it`, `++it`, `it1 == it2`.

Chaque conteneur a ces types imbriqués :
```cpp
std::vector<int>::iterator       it;
std::vector<int>::const_iterator cit;
std::vector<int>::reverse_iterator rit;
```

Chaque conteneur expose :
```cpp
c.begin();       // iterator to first element
c.end();         // iterator to "one past the last" — NOT a valid element
c.rbegin();      // reverse iterator starting at last element
c.rend();        // reverse iterator at "one before first"
```

### La boucle canonique

```cpp
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it)
    std::cout << *it << '\n';
```

- `!=` et non `<` — beaucoup de catégories d'itérateurs ne supportent pas `<`.
- `++it` et non `it++` — le préfixe évite une copie inutile.
- `*it` déréférence vers l'élément. `it->member` marche quand l'élément est une classe.

### Itérateur ou pointeur ?

Les pointeurs bruts **sont** des itérateurs pour les tableaux C :
```cpp
int arr[] = {3, 1, 2};
std::sort(arr, arr + 3);          // arr and arr+3 are iterators
```

Le `.data()` de n'importe quel conteneur (C++11) te donne un pointeur, mais en C++98, parcours avec `begin()`/`end()`.

---

## 7. Catégories d'itérateurs

Tous les itérateurs ne supportent pas toutes les opérations. Il y a cinq **catégories**, chacune englobant la précédente :

```
InputIterator        ── read once, ++
   │
OutputIterator       ── write once, ++
   │
ForwardIterator      ── read/write, ++ (list, set)
   │
BidirectionalIterator ── ++ and --          (list, map, set)
   │
RandomAccessIterator ── +n, -n, [], <       (vector, deque, raw pointers)
```

Les algorithmes précisent de quelle catégorie ils ont besoin. `std::sort` a besoin d'accès aléatoire ; c'est pourquoi tu ne peux pas faire `std::sort` sur une `std::list`. (`list` a sa propre méthode `.sort()` exactement pour cette raison.)

---

## 8. Algorithmes

`#include <algorithm>` et `#include <numeric>`. Les algorithmes prennent des intervalles d'itérateurs `[first, last)` — `last` est un cran après la fin, comme `end()`.

> **Besoin de la liste complète ?** Ceci est la sélection. Le catalogue C++98 **exhaustif** — chaque `<algorithm>` regroupé par tâche, plus `<numeric>`, `<functional>` et une matrice des fonctions membres par conteneur — est dans [`ALGORITHMS.md`](ALGORITHMS.md).

### Ceux que tu utiliseras vraiment

| Algorithme | Ce qu'il fait |
|---|---|
| `std::sort(first, last)` | Trie sur place (accès aléatoire) |
| `std::sort(first, last, cmp)` | Trie avec un comparateur personnalisé |
| `std::find(first, last, val)` | Trouve la première occurrence ; renvoie un itérateur ou `last` |
| `std::find_if(first, last, pred)` | Trouve le premier élément qui satisfait le prédicat |
| `std::count(first, last, val)` | Compte les occurrences |
| `std::copy(first, last, dest)` | Copie l'intervalle vers un itérateur de sortie |
| `std::fill(first, last, val)` | Remplit l'intervalle avec une valeur |
| `std::transform(first, last, dest, fn)` | Applique `fn` à chacun ; écrit les résultats dans `dest` |
| `std::for_each(first, last, fn)` | Applique `fn` à chacun (résultat ignoré) |
| `std::accumulate(first, last, init)` | Somme (ou repli avec une opération binaire personnalisée) — dans `<numeric>` |
| `std::min_element(first, last)` | Itérateur vers le plus petit |
| `std::max_element(first, last)` | Itérateur vers le plus grand |
| `std::reverse(first, last)` | Inverse sur place |
| `std::unique(first, last)` | Retire les doublons consécutifs ; renvoie la nouvelle fin |
| `std::remove_if(first, last, pred)` | Déplace les non-correspondants à l'avant ; renvoie la nouvelle fin |

### L'idiome erase-remove

`remove` et `remove_if` ne suppriment pas vraiment — ils **décalent** les éléments conservés vers l'avant et renvoient la nouvelle fin logique. Tu dois enchaîner avec `erase` :

```cpp
v.erase(std::remove_if(v.begin(), v.end(), is_odd), v.end());
```

Ça devient plus facile après l'avoir vu trois fois. D'ici là, c'est déroutant.

---

## 9. `std::pair` et `std::make_pair`

Une `std::pair<T1, T2>` contient deux valeurs. Les éléments d'une `map` sont des paires.

```cpp
#include <utility>

std::pair<std::string, int> p("Alice", 30);
p.first;                         // "Alice"
p.second;                        // 30

std::pair<std::string, int> q = std::make_pair("Bob", 25);   // types deduced
```

**`make_pair` déduit les deux types**, ce qui t'évite de les écrire deux fois. C'est sa raison d'être.

---

## 10. Foncteurs — la réponse du C++98 aux lambdas

Pas de lambdas en C++98. L'alternative : les **foncteurs** — des classes avec `operator()` :

```cpp
struct IsEven {
    bool operator()(int n) const { return n % 2 == 0; }
};

std::vector<int> evens;
std::copy_if(v.begin(), v.end(), std::back_inserter(evens), IsEven());
//                                                           ^^^^^^^
//                                               instantiate, pass as callable
```

(`copy_if` est C++11 ; en C++98, utilise `std::remove_copy_if` avec la négation.)

### Foncteurs intégrés

`<functional>` en a beaucoup : `std::less<T>`, `std::greater<T>`, `std::plus<T>`, `std::equal_to<T>`, ...

```cpp
std::sort(v.begin(), v.end(), std::greater<int>());   // sort descending
```

### Foncteurs avec état

Contrairement aux simples pointeurs de fonction, les foncteurs peuvent porter des données :

```cpp
struct GreaterThan {
    int threshold;
    GreaterThan(int t) : threshold(t) {}
    bool operator()(int n) const { return n > threshold; }
};

std::count_if(v.begin(), v.end(), GreaterThan(10));   // how many are > 10
```

C'est exactement ce que font les lambdas en C++11 — capturer un état dans un foncteur sans nom. Mais tu es en C++98, donc tu écris la classe.

---

## 11. Dans CPP08 — itérateurs + conteneurs templates

- **ex00 — `easyfind`** — un template de fonction `easyfind(container, value)` qui renvoie un itérateur vers la première occurrence, ou lance une exception s'il n'y en a pas. Marche sur tout conteneur qui fournit `begin()`, `end()` et `iterator`. C'est ton premier goût d'écriture de code générique *au-dessus de* la STL.

- **ex01 — `Span`** — une classe qui stocke jusqu'à `N` nombres avec :
  - `addNumber(int)` — lance une exception si plein.
  - `shortestSpan()` — |différence| minimale entre deux nombres quelconques.
  - `longestSpan()` — max moins min.
  - Une surcharge qui ajoute un intervalle via des itérateurs : `void addNumbers(InputIt first, InputIt last)`.

  Indice : trie une fois, puis `shortestSpan` est un simple parcours linéaire des différences entre voisins. Utilise `std::min_element` / `std::max_element` pour `longestSpan`.

- **ex02 — `MutantStack`** — hérite de `std::stack<T>` (oui, vraiment) et ajoute des itérateurs. `std::stack` n'expose pas d'itérateurs par défaut, mais le conteneur sous-jacent si. Tu les exposes ainsi :
  ```cpp
  template <typename T>
  class MutantStack : public std::stack<T> {
  public:
      typedef typename std::stack<T>::container_type::iterator iterator;
      iterator begin() { return this->c.begin(); }
      iterator end()   { return this->c.end(); }
  };
  ```
  `this->c` est le conteneur sous-jacent `protected` dont la norme promet la présence. `typename` est obligatoire (voir [TEMPLATES.md §5](TEMPLATES.md)).

---

## 12. Dans CPP09 — choisir le bon conteneur

- **ex00 — Bitcoin Exchange** — lis un CSV de dates et de prix ; lis des requêtes en entrée ; affiche la valeur à cette date (ou la plus proche antérieure). C'est le territoire de **`std::map<std::string, float>`** — recherche en O(log n) et parcours trié.

- **ex01 — Reverse Polish Notation** — évalue des expressions en notation polonaise inverse comme `"8 9 * 9 - 9 - 9 - 4 - 1 +"`. Exercice classique de **`std::stack`**.

- **ex02 — PmergeMe (Ford-Johnson)** — implémente le tri par fusion-insertion avec **deux conteneurs différents** (vector + deque, ou vector + list). L'idée est de voir comment le même algorithme se comporte sur des stockages différents.

À la fin de CPP09, tu as choisi le bon conteneur pour trois formes de problèmes différentes. C'est ça, la compétence.

---

## 13. Antisèche : quel conteneur quand

| Tu as besoin de… | Prends |
|---|---|
| Défaut, accès aléatoire rapide | `std::vector` |
| Beaucoup d'insertions/suppressions au milieu, stabilité des itérateurs | `std::list` |
| Push/pop rapides aux deux bouts | `std::deque` |
| LIFO | `std::stack` |
| FIFO | `std::queue` |
| Toujours récupérer le min ou le max | `std::priority_queue` |
| Valeurs uniques, triées | `std::set` |
| Recherche par clé | `std::map` |
| Doublons autorisés par clé | `std::multimap` / `std::multiset` |
| Taille fixe connue à la compilation | Tableau C ou `T[N]` comme membre |
| Une chaîne de caractères | `std::string` |

---

## 14. Règles empiriques

- **`std::vector` par défaut.** Ne change que si tu peux nommer l'opération précise qui est lente.
- **Préfère `++it` à `it++` dans les boucles.** Le préfixe est moins cher pour les types itérateurs.
- **Les boucles sur intervalle n'existent pas en C++98.** Tu écris `for (It it = c.begin(); it != c.end(); ++it)` — habitue-toi.
- **`it != end()`, jamais `it < end()`.** Tous les itérateurs ne supportent pas `<`.
- **Ne garde pas d'itérateurs à travers des modifications.** Les insertions/suppressions peuvent les invalider.
- **`map::find` plutôt que `map::operator[]`** quand tu veux juste vérifier la présence — `[]` insère.
- **Passe les conteneurs par `const T&`** — ils possèdent de la mémoire sur le tas ; les copier coûte cher.
- **`typename` est obligatoire** pour nommer des types dépendants dans les templates (`typename std::vector<T>::iterator it`).

---

## 15. Pièges

- **`end()` n'est pas un élément.** Le déréférencer est un comportement indéfini. Il marque « un cran après le dernier ».
- **`erase` renvoie l'itérateur suivant** pour les conteneurs séquentiels (et pour `map`/`set` en C++11). Écris `it = v.erase(it);`, pas `v.erase(it); ++it;`.
- **`push_back` peut invalider les itérateurs** d'un `vector` si la capacité grandit. Si tu as besoin d'itérateurs stables, utilise `list`.
- **`map::operator[]` insère une valeur par défaut** quand la clé est absente. Utilise `find` pour vérifier la présence sans insérer.
- **`std::sort` a besoin d'itérateurs à accès aléatoire.** Utilise `list::sort()` (fonction membre) sur les listes.
- **Les comparateurs doivent définir un ordre faible strict.** `!(a < b) && !(b < a)` signifie égal. Des comparateurs incohérents peuvent boucler indéfiniment ou segfault.
- **Le C++98 n'a pas de `std::unique_ptr`** — seulement `std::auto_ptr`, qui est bizarre (voir [MEMORY.md](../fundamentals/MEMORY.md#7.%20RAII%20%E2%80%94%20l'idée%20centrale)) et à éviter sauf nécessité.
- **Ne dérive pas publiquement des conteneurs STL** sauf pour des besoins étroits comme MutantStack. Les conteneurs STL n'ont pas de destructeur virtuel ; une suppression polymorphe fuit.
- **`remove` ne supprime pas.** Enchaîne avec `erase`. L'idiome est `v.erase(std::remove(v.begin(), v.end(), x), v.end());`.
