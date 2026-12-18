# 🧠 NOTIONS — Concepts by Theme

The zoomed-out layer: each page explains one concept properly, with a mental model, diagrams, worked examples and gotchas, always starting from what C/C++98 does. Keywords get their zoomed-in pages in [`../lexique/`](../lexique/INDEX.md).

> 🌟 **Start here:** [`PHILOSOPHY.md`](PHILOSOPHY.md). It covers why Rust exists and the four ideas that make the rest of the language make sense.

---

## 🧱 `fundamentals/`: the base layer

| File | Topic |
|---|---|
| [`OWNERSHIP.md`](fundamentals/OWNERSHIP.md) | The 3 rules, move vs `Copy`, `Drop` = RAII without the Rule of Three. |
| [`BORROWING.md`](fundamentals/BORROWING.md) | `&` / `&mut`, "aliasing XOR mutation", the borrow checker vs C++ references. |
| [`LIFETIMES.md`](fundamentals/LIFETIMES.md) | `'a`, the elision rules, the dangling-pointer bugs they rule out. |
| [`TYPES.md`](fundamentals/TYPES.md) | Scalars, fixed-width ints, overflow, `String` vs `&str`, arrays and slices. |

## 🧬 `traits/`: polymorphism

| File | Topic |
|---|---|
| [`TRAITS_GENERICS.md`](traits/TRAITS_GENERICS.md) | Generics + monomorphisation (≈ templates), trait objects (≈ virtual), `derive`. |

## 🚨 `errors/`

| File | Topic |
|---|---|
| [`ERROR_HANDLING.md`](errors/ERROR_HANDLING.md) | `Option` / `Result`, the `?` operator, `panic!` vs exceptions, `unwrap` hygiene. |

## 🛠️ `tooling/`

| File | Topic |
|---|---|
| [`CARGO.md`](tooling/CARGO.md) | Cargo vs Makefile, `build`/`run`/`test`/`clippy`/`fmt`, editions, `Cargo.toml`. |

---

## 🧷 `memory/`: beyond one owner

| File | Topic |
|---|---|
| [`SMART_POINTERS.md`](memory/SMART_POINTERS.md) | `Box`, `Rc`, `RefCell`, `Weak`, `Arc`: `unique_ptr`/`shared_ptr`/`weak_ptr`, plus interior mutability. |

## 🗃️ `collections/`

| File | Topic |
|---|---|
| [`COLLECTIONS.md`](collections/COLLECTIONS.md) | `Vec`, `HashMap`, `BTreeMap`, `VecDeque`: the STL without invalidated iterators. |

## 🔁 `functional/`

| File | Topic |
|---|---|
| [`ITERATORS_CLOSURES.md`](functional/ITERATORS_CLOSURES.md) | `Iterator`, lazy adaptors, closures and `Fn`/`FnMut`/`FnOnce` (≈ `<algorithm>` + functors). |

## 🧵 `concurrency/`

| File | Topic |
|---|---|
| [`CONCURRENCY.md`](concurrency/CONCURRENCY.md) | Threads, `Send`/`Sync`, `Arc<Mutex>`, channels: Philosophers without data races. |

## 🪄 `macros/`

| File | Topic |
|---|---|
| [`MACROS.md`](macros/MACROS.md) | `macro_rules!`, hygiene, why `println!` has a `!` (the C preprocessor, done right). |

## ⏳ `async/`

| File | Topic |
|---|---|
| [`ASYNC.md`](async/ASYNC.md) | `Future`, `poll`, `Waker`, `async`/`await`, executors (webserv's `poll()` loop, inside out). |

---

## 🛠️ Practice

Exercises with tests for every page: `~/Desktop/POSTCC/LEARN_RUST` (one module per topic, `cargo test -p <module>`).
