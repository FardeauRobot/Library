# 🔁 Iterators & Closures

> **TL;DR.** An iterator is anything with a `next(&mut self) -> Option<Item>` method. Chain **adaptors** (`map`, `filter`, `zip`…) and finish with a **consumer** (`collect`, `sum`, `for`). Adaptors are **lazy** and compile to the same machine code as a hand-written loop. Closures `|x| x + n` are anonymous functors that **capture** their environment. Three traits say how: `Fn` (reads), `FnMut` (mutates), `FnOnce` (consumes).

Related: [`../collections/COLLECTIONS.md`](../collections/COLLECTIONS.md) · [`../traits/TRAITS_GENERICS.md`](../traits/TRAITS_GENERICS.md) · [`../../lexique/MOVE.md`](../../lexique/MOVE.md) · [`../../lexique/CONTROL_FLOW.md`](../../lexique/CONTROL_FLOW.md) · C++ side: [`ITERATORS.md`](../../../cpp/notions/advanced/ITERATORS.md)

---

## 1. The problem, in C++98 you already know

```cpp
struct IsEven { bool operator()(int x) const { return x % 2 == 0; } };   // a whole struct for a predicate
int n = std::count_if(v.begin(), v.end(), IsEven());

for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it) { … } // begin/end pairs, easy to mix up
```

C++98 had no lambdas, and iterators come in **pairs** you can mismatch. In Rust an iterator is **one object** that knows when it's done, and a closure is one expression.

---

## 2. The three ways to iterate a collection

| You write | Yields | `v` after |
|---|---|---|
| `v.iter()` / `for x in &v` | `&T` | untouched |
| `v.iter_mut()` / `for x in &mut v` | `&mut T` | modified in place |
| `v.into_iter()` / `for x in v` | `T` | **moved**, gone |

---

## 3. Adaptors and consumers

```rust
let total: i32 = v.iter()
    .filter(|&&x| x % 2 == 0)     // keep evens
    .map(|x| x * x)               // square them
    .sum();                       // consume → i32
```

| Adaptor (lazy) | C++ cousin | Consumer (runs it) | C++ cousin |
|---|---|---|---|
| `map` | `std::transform` | `collect()` | building a container |
| `filter` | `remove_copy_if` | `sum()`, `product()` | `std::accumulate` |
| `enumerate` | index counter | `count()` | `std::count_if` |
| `zip` | two iterators in step | `fold(init, f)` | `accumulate` with op |
| `take(n)`, `skip(n)`, `take_while` | — | `any`, `all`, `find`, `position` | `find_if` |
| `rev`, `chain`, `flat_map`, `flatten`, `windows` | — | `min`, `max`, `max_by_key` | `min_element` |

**Lazy:** `v.iter().map(f);` alone does **nothing** (the compiler warns `unused must be used`).

`collect` builds whatever type you ask for: `Vec`, `String`, `HashMap`… and even `Result<Vec<T>, E>`, which stops at the first error.

---

## 4. Writing your own iterator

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

One method gives you `map`, `filter`, `sum` and the rest. Compare with a full C++ iterator class: `operator++`, `operator*`, `operator!=`, traits typedefs…

---

## 5. Closures and capture

```rust
let n = 10;
let add_n = |x| x + n;            // captures n by reference
let mut count = 0;
let mut inc = || count += 1;      // captures count by &mut → FnMut
let s = String::from("hi");
let eat = move || s.len();        // `move`: takes ownership of s
```

| Trait | The closure… | Can be called | Example |
|---|---|---|---|
| `Fn` | only reads its captures | many times, even concurrently | `|x| x + n` |
| `FnMut` | mutates its captures | many times, needs `mut` | counter |
| `FnOnce` | consumes a capture | **once** | `move || drop(s)` |

Every `Fn` is also `FnMut`, and every `FnMut` is also `FnOnce`. Ask for the **least** you need: `F: FnOnce` accepts everything.

---

## 6. Taking and returning closures

```rust
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 { f(x) }        // generic: monomorphised, inlined
fn make_adder(n: i32) -> impl Fn(i32) -> i32 { move |x| x + n }   // `move`: n must outlive the call
let ops: Vec<Box<dyn Fn(i32) -> i32>> = vec![Box::new(|x| x + 1), Box::new(|x| x * 2)];  // heterogeneous
```

Each closure has its own unnamed type, which is why you write `impl Fn` or `Box<dyn Fn>`, as with templates vs `virtual`.

---

## 7. Pitfalls

- `|&&x|` in `filter` over `iter()`: `filter` gives `&&T`. Pattern-match or write `|x| **x % 2 == 0`.
- Returning a closure that borrows a local: add `move`.
- `collect()` needs to know the target type: `let v: Vec<_> = …` or `collect::<Vec<_>>()`.

> 🎤 **Defense line:** "An iterator is one `next` method returning `Option`. Adaptors are lazy and zero-cost. A closure is a functor whose capture mode (`Fn`/`FnMut`/`FnOnce`) the compiler infers and checks."

➡️ Practice: `LEARN_RUST/modules/m07_iter_closures`.
