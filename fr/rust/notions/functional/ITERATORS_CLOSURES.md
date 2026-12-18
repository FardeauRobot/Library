# 🔁 Itérateurs et closures

> 🇬🇧 [English version](../../../../en/rust/notions/functional/ITERATORS_CLOSURES.md)

> **En bref.** Un itérateur, c'est n'importe quoi qui a une méthode `next(&mut self) -> Option<Item>`. On enchaîne des **adaptateurs** (`map`, `filter`, `zip`…) et on termine par un **consommateur** (`collect`, `sum`, `for`). Les adaptateurs sont **paresseux** et compilent vers le même code machine qu'une boucle écrite à la main. Les closures `|x| x + n` sont des foncteurs anonymes qui **capturent** leur environnement. Trois traits disent comment : `Fn` (lit), `FnMut` (modifie), `FnOnce` (consomme).

Voir aussi : [`../collections/COLLECTIONS.md`](../collections/COLLECTIONS.md) · [`../traits/TRAITS_GENERICS.md`](../traits/TRAITS_GENERICS.md) · [`../../lexique/MOVE.md`](../../lexique/MOVE.md) · [`../../lexique/CONTROL_FLOW.md`](../../lexique/CONTROL_FLOW.md) · Côté C++ : [`ITERATORS.md`](../../../cpp/notions/advanced/ITERATORS.md)

---

## 1. Le problème, dans le C++98 que tu connais

```cpp
struct IsEven { bool operator()(int x) const { return x % 2 == 0; } };   // a whole struct for a predicate
int n = std::count_if(v.begin(), v.end(), IsEven());

for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it) { … } // begin/end pairs, easy to mix up
```

C++98 n'a pas de lambdas, et ses itérateurs vont **par paires**, qu'on peut mal assortir. En Rust, un itérateur est **un seul objet** qui sait quand il a fini, et une closure tient en une expression.

---

## 2. Les trois façons de parcourir une collection

| Tu écris | Produit | `v` après |
|---|---|---|
| `v.iter()` / `for x in &v` | `&T` | intact |
| `v.iter_mut()` / `for x in &mut v` | `&mut T` | modifié sur place |
| `v.into_iter()` / `for x in v` | `T` | **déplacé**, disparu |

---

## 3. Adaptateurs et consommateurs

```rust
let total: i32 = v.iter()
    .filter(|&&x| x % 2 == 0)     // keep evens
    .map(|x| x * x)               // square them
    .sum();                       // consume → i32
```

| Adaptateur (paresseux) | Cousin C++ | Consommateur (exécute) | Cousin C++ |
|---|---|---|---|
| `map` | `std::transform` | `collect()` | remplir un conteneur |
| `filter` | `remove_copy_if` | `sum()`, `product()` | `std::accumulate` |
| `enumerate` | un compteur d'indice | `count()` | `std::count_if` |
| `zip` | deux itérateurs en parallèle | `fold(init, f)` | `accumulate` avec opération |
| `take(n)`, `skip(n)`, `take_while` | — | `any`, `all`, `find`, `position` | `find_if` |
| `rev`, `chain`, `flat_map`, `flatten`, `windows` | — | `min`, `max`, `max_by_key` | `min_element` |

**Paresseux :** `v.iter().map(f);` seul ne fait **rien** (le compilateur avertit : `unused must be used`).

`collect` construit le type que tu demandes : `Vec`, `String`, `HashMap`… et même `Result<Vec<T>, E>`, qui s'arrête à la première erreur.

---

## 4. Écrire son propre itérateur

```rust
struct Countdown(u32);
impl Iterator for Countdown {
    type Item = u32;
    fn next(&mut self) -> Option<u32> {
        if self.0 == 0 { return None; }
        self.0 -= 1;
        Some(self.0 + 1)
    }
}
let v: Vec<u32> = Countdown(3).collect();   // [3, 2, 1] — and you get all 70+ adaptors for free
```

Une seule méthode te donne `map`, `filter`, `sum` et tout le reste. Compare avec une classe itérateur complète en C++ : `operator++`, `operator*`, `operator!=`, les typedefs de traits…

---

## 5. Closures et capture

```rust
let n = 10;
let add_n = |x| x + n;            // captures n by reference
let mut count = 0;
let mut inc = || count += 1;      // captures count by &mut → FnMut
let s = String::from("hi");
let eat = move || s.len();        // `move`: takes ownership of s
```

| Trait | La closure… | Appelable | Exemple |
|---|---|---|---|
| `Fn` | ne fait que lire ses captures | plusieurs fois, même en parallèle | `|x| x + n` |
| `FnMut` | modifie ses captures | plusieurs fois, doit être `mut` | un compteur |
| `FnOnce` | consomme une capture | **une seule** fois | `move || drop(s)` |

Tout `Fn` est aussi `FnMut`, et tout `FnMut` est aussi `FnOnce`. Demande le **minimum** nécessaire : `F: FnOnce` accepte tout.

---

## 6. Prendre et renvoyer des closures

```rust
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 { f(x) }        // generic: monomorphised, inlined
fn make_adder(n: i32) -> impl Fn(i32) -> i32 { move |x| x + n }   // `move`: n must outlive the call
let ops: Vec<Box<dyn Fn(i32) -> i32>> = vec![Box::new(|x| x + 1), Box::new(|x| x * 2)];  // heterogeneous
```

Chaque closure a son propre type sans nom. C'est pourquoi on écrit `impl Fn` ou `Box<dyn Fn>`, comme le choix entre templates et `virtual`.

---

## 7. Pièges

- `|&&x|` dans un `filter` sur `iter()` : `filter` reçoit des `&&T`. Déstructure, ou écris `|x| **x % 2 == 0`.
- Renvoyer une closure qui emprunte une variable locale : ajoute `move`.
- `collect()` doit connaître le type cible : `let v: Vec<_> = …` ou `collect::<Vec<_>>()`.

> 🎤 **À dire en soutenance :** « Un itérateur, c'est une méthode `next` qui renvoie une `Option`. Les adaptateurs sont paresseux et ne coûtent rien. Une closure est un foncteur dont le compilateur déduit et vérifie le mode de capture (`Fn` / `FnMut` / `FnOnce`). »

➡️ Pratique : `LEARN_RUST/modules/m07_iter_closures`.
