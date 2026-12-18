# 🗃️ Collections : `Vec`, `HashMap`, `BTreeMap`, `VecDeque`, `HashSet`

> 🇬🇧 [English version](../../../../en/rust/notions/collections/COLLECTIONS.md)

> **En bref.** Les conteneurs de la STL que tu connais depuis CPP08 et CPP09, avec les mêmes complexités. Ils **possèdent** leurs éléments (détruire la collection les détruit) et sont **vérifiés par le borrow checker** : pas d'itérateur invalidé, pas d'insertion silencieuse lors d'une recherche. `Vec<T>` est le choix par défaut. `HashMap` donne une recherche rapide, `BTreeMap` des clés triées, `VecDeque` des ajouts bon marché aux deux bouts.

Voir aussi : [`../functional/ITERATORS_CLOSURES.md`](../functional/ITERATORS_CLOSURES.md) · [`../fundamentals/BORROWING.md`](../fundamentals/BORROWING.md) · [`../fundamentals/TYPES.md`](../fundamentals/TYPES.md) · Côté C++ : [`ITERATORS.md`](../../../cpp/notions/advanced/ITERATORS.md)

---

## 1. Le problème, dans le C++98 que tu connais

```cpp
std::map<std::string, int> m;
if (m["typo"] == 0) {}             // operator[] INSERTS "typo" → 0. Surprise.

std::vector<int> v(3, 1);
std::vector<int>::iterator it = v.begin();
v.push_back(4);                    // may reallocate → `it` dangles → UB
```

Rust bouche les deux trous. Indexer une clé absente **panique**, et `get` renvoie une `Option`. Garder `&v[0]` pendant un `push` **ne compile pas**.

---

## 2. La carte

| C++98 | Rust | Ordonné ? | Notes |
|---|---|---|---|
| `std::vector<T>` | `Vec<T>` | insertion | choix par défaut ; `&v[..]` est une slice `&[T]` |
| `std::deque<T>` | `VecDeque<T>` | insertion | tampon circulaire ; `push_front` / `pop_front` en O(1) |
| `std::list<T>` | `LinkedList<T>` | insertion | presque jamais la bonne réponse |
| `std::map<K,V>` | `BTreeMap<K,V>` | **par clé** | `range(..)` remplace `lower_bound` |
| *(C++11 `unordered_map`)* | `HashMap<K,V>` | ❌ | recherche la plus rapide ; ordre de parcours aléatoire |
| `std::set<T>` | `BTreeSet<T>` / `HashSet<T>` | par clé / ❌ | |
| `std::priority_queue<T>` | `BinaryHeap<T>` | le max d'abord | |
| `std::stack<T>` | `Vec<T>` | — | `push` / `pop` / `last` |

---

## 3. `Vec<T>`

```rust
let mut v = vec![3, 1, 2];
v.push(4);
v.sort();                          // std::sort
v.dedup();                         // std::unique + erase, in one call
let first: Option<&i32> = v.first();
let x = v[10];                     // ❌ panics (bounds-checked); v.get(10) → None
for x in &v { }                    // borrow;  for x in v { } consumes v
```

En paramètre, prends `&[T]` et non `&Vec<T>` (voir [`BORROWING`](../fundamentals/BORROWING.md)). Les slices apportent `windows(n)`, `chunks(n)`, `binary_search`, `contains` et `iter().max()`.

---

## 4. `HashMap<K, V>` et l'API `entry`

```rust
use std::collections::HashMap;
let mut count: HashMap<String, usize> = HashMap::new();
for w in text.split_whitespace() {
    *count.entry(w.to_string()).or_insert(0) += 1;   // the safe `m[k]++`
}
count.get("rust");          // Option<&usize>: no silent insertion
count["rust"];              // panics if missing
```

`entry` ne fait **qu'une** recherche et te donne la case, vide ou pleine. Les clés doivent être `Eq + Hash` (`#[derive(PartialEq, Eq, Hash)]` sur tes propres types).

---

## 5. `BTreeMap<K, V>` : trié, avec des intervalles (CPP09)

```rust
use std::collections::BTreeMap;
use std::ops::Bound;
let mut rates: BTreeMap<String, f64> = BTreeMap::new();
// last date <= d  (the CPP09 BitcoinExchange lookup)
let r = rates.range::<str, _>((Bound::Unbounded, Bound::Included(d))).next_back();
// with owned keys of a Copy type it's simply: map.range(..=k).next_back()
```

Prends `BTreeMap` quand il te faut de l'**ordre** ou des **intervalles**, et `HashMap` quand tu ne fais que chercher.

---

## 6. `VecDeque<T>`

```rust
use std::collections::VecDeque;
let mut q: VecDeque<i32> = (1..=5).collect();
q.rotate_left(2);          // [3, 4, 5, 1, 2]
q.pop_front();             // Some(3)
q.push_back(9);
```

Files d'attente, fenêtres glissantes, parcours en largeur. `Vec` fait une mauvaise file (`remove(0)` est en O(n)).

---

## 7. Pièges

- `map[k]` **panique** si la clé manque. Utilise `get` ou `entry`.
- L'ordre de parcours d'une `HashMap` n'est **pas** stable. Trie, ou passe par `BTreeMap`, avant d'afficher.
- `for x in v` **déplace** `v`. Écris `for x in &v` ou `&mut v`.
- `v.len() - 1` sur un `Vec` vide passe sous zéro (`usize`). Utilise `v.last()`.

> 🎤 **À dire en soutenance :** « Ce sont les conteneurs de la STL, mais une recherche n'insère jamais, et on ne peut pas garder une référence dans un vecteur pendant qu'il se réalloue : le compilateur refuse. »

➡️ Pratique : `LEARN_RUST/modules/m06_collections`.
