# 🗃️ Collections: `Vec`, `HashMap`, `BTreeMap`, `VecDeque`, `HashSet`

> **TL;DR.** The STL containers you know from CPP08/CPP09, with the same complexity. They're **owned** (dropping the collection drops its elements) and **borrow-checked**: no iterator invalidation, no silent insertion on lookup. `Vec<T>` is your default. `HashMap` gives fast lookup, `BTreeMap` sorted keys, `VecDeque` cheap pushes at both ends.

Related: [`../functional/ITERATORS_CLOSURES.md`](../functional/ITERATORS_CLOSURES.md) · [`../fundamentals/BORROWING.md`](../fundamentals/BORROWING.md) · [`../fundamentals/TYPES.md`](../fundamentals/TYPES.md) · C++ side: [`ITERATORS.md`](../../../cpp/notions/advanced/ITERATORS.md)

---

## 1. The problem, in C++98 you already know

```cpp
std::map<std::string, int> m;
if (m["typo"] == 0) {}             // operator[] INSERTS "typo" → 0. Surprise.

std::vector<int> v(3, 1);
std::vector<int>::iterator it = v.begin();
v.push_back(4);                    // may reallocate → `it` dangles → UB
```

Rust closes both holes: indexing a missing key **panics** (and `get` returns `Option`). Holding `&v[0]` while you `push` **doesn't compile**.

---

## 2. The map

| C++98 | Rust | Ordered? | Notes |
|---|---|---|---|
| `std::vector<T>` | `Vec<T>` | insertion | default choice; `&v[..]` is a slice `&[T]` |
| `std::deque<T>` | `VecDeque<T>` | insertion | ring buffer; `push_front`/`pop_front` O(1) |
| `std::list<T>` | `LinkedList<T>` | insertion | almost never the right answer |
| `std::map<K,V>` | `BTreeMap<K,V>` | **by key** | `range(..)` replaces `lower_bound` |
| *(C++11 `unordered_map`)* | `HashMap<K,V>` | ❌ | fastest lookup; iteration order random |
| `std::set<T>` | `BTreeSet<T>` / `HashSet<T>` | by key / ❌ | |
| `std::priority_queue<T>` | `BinaryHeap<T>` | max first | |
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

Take `&[T]` in parameters, not `&Vec<T>` (see [`BORROWING`](../fundamentals/BORROWING.md)). Slices bring `windows(n)`, `chunks(n)`, `binary_search`, `contains`, `iter().max()`.

---

## 4. `HashMap<K, V>` and the entry API

```rust
use std::collections::HashMap;
let mut count: HashMap<String, usize> = HashMap::new();
for w in text.split_whitespace() {
    *count.entry(w.to_string()).or_insert(0) += 1;   // the safe `m[k]++`
}
count.get("rust");          // Option<&usize>: no silent insertion
count["rust"];              // panics if missing
```

`entry` does **one** lookup and gives you the slot, empty or not. Keys need `Eq + Hash` (`#[derive(PartialEq, Eq, Hash)]` on your own types).

---

## 5. `BTreeMap<K, V>`: sorted, with ranges (CPP09)

```rust
use std::collections::BTreeMap;
use std::ops::Bound;
let mut rates: BTreeMap<String, f64> = BTreeMap::new();
// last date <= d  (the CPP09 BitcoinExchange lookup)
let r = rates.range::<str, _>((Bound::Unbounded, Bound::Included(d))).next_back();
// with owned keys of a Copy type it's simply: map.range(..=k).next_back()
```

Pick `BTreeMap` when you need **order** or **ranges**. Pick `HashMap` when you only look up.

---

## 6. `VecDeque<T>`

```rust
use std::collections::VecDeque;
let mut q: VecDeque<i32> = (1..=5).collect();
q.rotate_left(2);          // [3, 4, 5, 1, 2]
q.pop_front();             // Some(3)
q.push_back(9);
```

Queues, sliding windows, BFS. `Vec` is a bad queue (`remove(0)` is O(n)).

---

## 7. Pitfalls

- `map[k]` **panics** on a missing key. Use `get` / `entry`.
- `HashMap` iteration order is **not** stable. Sort, or use `BTreeMap`, before printing.
- `for x in v` **moves** `v`. Write `for x in &v` or `&mut v`.
- `v.len() - 1` on an empty `Vec` underflows (`usize`). Use `v.last()`.

> 🎤 **Defense line:** "The same containers as the STL, but a lookup never inserts, and you can't keep a reference into a vector while it reallocates: the compiler refuses."

➡️ Practice: `LEARN_RUST/modules/m06_collections`.
