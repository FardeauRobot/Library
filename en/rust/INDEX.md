# 🦀 Rust — Two Doors

Everything Rust in this vault, written for someone who already knows **C and C++98**. Every page answers the same question: *"I know how C++ does this. What does Rust do instead, and why?"*

```
        "How does ownership work?"                      "What does `dyn` mean?"
                    │                                            │
                    ▼                                            ▼
        ┌─────────────────────┐                      ┌─────────────────────┐
        │   🧠 NOTIONS        │                      │   🔑 LEXIQUE        │
        │  concepts by theme  │◄────── zooms ────────│  one page per       │
        │  ownership, traits… │                      │  Rust keyword       │
        └─────────────────────┘                      └─────────────────────┘
```

| Door | Hub | When to open it |
|---|---|---|
| 🧠 [`notions/`](notions/INDEX.md) | Philosophy, ownership, borrowing, lifetimes, traits, errors, Cargo, smart pointers, collections, iterators, concurrency, macros, async | You want to **understand a concept** in depth. |
| 🔑 [`lexique/`](lexique/INDEX.md) | Every strict Rust keyword + the [`GLOSSAIRE`](lexique/GLOSSAIRE.md) | A **word** is in your way. Look it up, then move on. |

> 🌟 First time here? Read [`notions/PHILOSOPHY.md`](notions/PHILOSOPHY.md), then [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) → [`BORROWING`](notions/fundamentals/BORROWING.md) → [`LIFETIMES`](notions/fundamentals/LIFETIMES.md), in that order. Everything else in Rust sits on those three.

---

## 🧭 Suggested reading order

| Step | Read | Why now |
|---|---|---|
| 1 | [`PHILOSOPHY`](notions/PHILOSOPHY.md) | The mindset. Without it the borrow checker feels like an enemy. |
| 2 | [`CARGO`](notions/tooling/CARGO.md) | So you can run every snippet yourself (`cargo new sandbox`). |
| 3 | [`TYPES`](notions/fundamentals/TYPES.md) · [`LET_MUT`](lexique/LET_MUT.md) · [`FN`](lexique/FN.md) · [`CONTROL_FLOW`](lexique/CONTROL_FLOW.md) | The syntax you'll use on every line. |
| 4 | [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) → [`BORROWING`](notions/fundamentals/BORROWING.md) → [`LIFETIMES`](notions/fundamentals/LIFETIMES.md) | The part of Rust with no C++ equivalent. |
| 5 | [`STRUCT`](lexique/STRUCT.md) · [`ENUM`](lexique/ENUM.md) · [`MATCH`](lexique/MATCH.md) · [`IMPL_SELF`](lexique/IMPL_SELF.md) | How you model data, without classes. |
| 6 | [`TRAITS_GENERICS`](notions/traits/TRAITS_GENERICS.md) · [`TRAIT_DYN`](lexique/TRAIT_DYN.md) | Rust's answer to templates *and* virtual. |
| 7 | [`ERROR_HANDLING`](notions/errors/ERROR_HANDLING.md) | Rust has no exceptions. This is what it uses instead. |
| 8 | [`COLLECTIONS`](notions/collections/COLLECTIONS.md) · [`ITERATORS_CLOSURES`](notions/functional/ITERATORS_CLOSURES.md) | The STL and `<algorithm>`, Rust style. |
| 9 | [`SMART_POINTERS`](notions/memory/SMART_POINTERS.md) | When one owner isn't enough. |
| 10 | [`CONCURRENCY`](notions/concurrency/CONCURRENCY.md) | Philosophers, without data races. |
| 11 | [`MACROS`](notions/macros/MACROS.md) · [`ASYNC`](notions/async/ASYNC.md) | The `!`, and webserv's event loop. |

> 🛠️ Practice: `~/Desktop/POSTCC/LEARN_RUST`, one tested exercise module per step.

---

## ⚖️ C++98 ↔ Rust at a glance

| You write in C++98… | In Rust you write… | Page |
|---|---|---|
| `int x = 5;` (mutable) | `let mut x = 5;` (immutable unless `mut`) | [`LET_MUT`](lexique/LET_MUT.md) |
| `new` / `delete`, the Orthodox Canonical Form | Ownership + `Drop`; there's no OCF to write | [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) |
| `const T&` / `T&` | `&T` / `&mut T`, checked at compile time | [`BORROWING`](notions/fundamentals/BORROWING.md) |
| `class` with methods | `struct` + `impl` | [`IMPL_SELF`](lexique/IMPL_SELF.md) |
| `virtual` + inheritance | `trait` + `dyn Trait` (no inheritance of data) | [`TRAIT_DYN`](lexique/TRAIT_DYN.md) |
| `template<typename T>` | Generics with trait bounds | [`TRAITS_GENERICS`](notions/traits/TRAITS_GENERICS.md) |
| `switch` | `match` (exhaustive, destructuring) | [`MATCH`](lexique/MATCH.md) |
| `try` / `catch` / `throw` | `Result<T, E>` + `?` | [`ERROR_HANDLING`](notions/errors/ERROR_HANDLING.md) |
| `NULL` | `Option<T>` | [`ENUM`](lexique/ENUM.md) |
| `namespace`, headers | `mod`, `use`, `pub` | [`MOD_USE_PUB`](lexique/MOD_USE_PUB.md) |
| Makefile + `-Wall -Wextra -Werror` | `cargo build` + `cargo clippy` | [`CARGO`](notions/tooling/CARGO.md) |
| valgrind | Mostly unnecessary: safe Rust can't leak by accident or use-after-free | [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) |
| `shared_ptr` / `weak_ptr` (C++11) | `Rc` / `Arc` / `Weak` | [`SMART_POINTERS`](notions/memory/SMART_POINTERS.md) |
| `std::map`, `m[k]++` | `BTreeMap` / `HashMap`, `entry` | [`COLLECTIONS`](notions/collections/COLLECTIONS.md) |
| functors + `<algorithm>` | closures + iterator adaptors | [`ITERATORS_CLOSURES`](notions/functional/ITERATORS_CLOSURES.md) |
| `pthread_create` + `pthread_mutex_t` | `thread::spawn` + `Arc<Mutex<T>>` | [`CONCURRENCY`](notions/concurrency/CONCURRENCY.md) |
| `#define` | `macro_rules!` | [`MACROS`](notions/macros/MACROS.md) |
| `poll()` loop + per-client state | `async fn` + an executor | [`ASYNC`](notions/async/ASYNC.md) |
