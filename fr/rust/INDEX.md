# 🦀 Rust — deux portes

> 🇬🇧 [English version](../../en/rust/INDEX.md)

Tout ce qui concerne Rust dans ce vault, écrit pour quelqu'un qui connaît déjà **le C et le C++98**. Chaque page répond à la même question : *« Je sais comment le C++ fait ça. Que fait Rust à la place, et pourquoi ? »*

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

| Porte | Hub | Quand l'ouvrir |
|---|---|---|
| 🧠 [`notions/`](notions/INDEX.md) | Philosophie, ownership, emprunt, durées de vie, traits, erreurs, Cargo, pointeurs intelligents, collections, itérateurs, concurrence, macros, async | Tu veux **comprendre un concept** en profondeur. |
| 🔑 [`lexique/`](lexique/INDEX.md) | Chaque mot-clé strict de Rust + le [`GLOSSAIRE`](lexique/GLOSSAIRE.md) | Un **mot** te bloque. Cherche-le, puis passe à autre chose. |

> 🌟 Première visite ? Lis [`notions/PHILOSOPHY.md`](notions/PHILOSOPHY.md), puis [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) → [`BORROWING`](notions/fundamentals/BORROWING.md) → [`LIFETIMES`](notions/fundamentals/LIFETIMES.md), dans cet ordre. Tout le reste de Rust repose sur ces trois-là.

---

## 🧭 Ordre de lecture conseillé

| Étape | Lire | Pourquoi maintenant |
|---|---|---|
| 1 | [`PHILOSOPHY`](notions/PHILOSOPHY.md) | L'état d'esprit. Sans lui, le borrow checker ressemble à un ennemi. |
| 2 | [`CARGO`](notions/tooling/CARGO.md) | Pour pouvoir exécuter chaque extrait toi-même (`cargo new sandbox`). |
| 3 | [`TYPES`](notions/fundamentals/TYPES.md) · [`LET_MUT`](lexique/LET_MUT.md) · [`FN`](lexique/FN.md) · [`CONTROL_FLOW`](lexique/CONTROL_FLOW.md) | La syntaxe que tu utiliseras à chaque ligne. |
| 4 | [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) → [`BORROWING`](notions/fundamentals/BORROWING.md) → [`LIFETIMES`](notions/fundamentals/LIFETIMES.md) | La partie de Rust sans équivalent en C++. |
| 5 | [`STRUCT`](lexique/STRUCT.md) · [`ENUM`](lexique/ENUM.md) · [`MATCH`](lexique/MATCH.md) · [`IMPL_SELF`](lexique/IMPL_SELF.md) | Comment modéliser les données, sans classes. |
| 6 | [`TRAITS_GENERICS`](notions/traits/TRAITS_GENERICS.md) · [`TRAIT_DYN`](lexique/TRAIT_DYN.md) | La réponse de Rust aux templates *et* à virtual. |
| 7 | [`ERROR_HANDLING`](notions/errors/ERROR_HANDLING.md) | Rust n'a pas d'exceptions. Voici ce qu'il utilise à la place. |
| 8 | [`COLLECTIONS`](notions/collections/COLLECTIONS.md) · [`ITERATORS_CLOSURES`](notions/functional/ITERATORS_CLOSURES.md) | La STL et `<algorithm>`, façon Rust. |
| 9 | [`SMART_POINTERS`](notions/memory/SMART_POINTERS.md) | Quand un seul propriétaire ne suffit pas. |
| 10 | [`CONCURRENCY`](notions/concurrency/CONCURRENCY.md) | Philosophers, sans data race. |
| 11 | [`MACROS`](notions/macros/MACROS.md) · [`ASYNC`](notions/async/ASYNC.md) | Le `!`, et la boucle d'événements de webserv. |

> 🛠️ Pratique : `~/Desktop/POSTCC/LEARN_RUST`, un module d'exercices testés par étape.

---

## ⚖️ C++98 ↔ Rust en un coup d'œil

| Tu écris en C++98… | En Rust tu écris… | Page |
|---|---|---|
| `int x = 5;` (modifiable) | `let mut x = 5;` (immuable sauf `mut`) | [`LET_MUT`](lexique/LET_MUT.md) |
| `new` / `delete`, la forme canonique orthodoxe | Ownership + `Drop` ; pas de forme canonique à écrire | [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) |
| `const T&` / `T&` | `&T` / `&mut T`, vérifiés à la compilation | [`BORROWING`](notions/fundamentals/BORROWING.md) |
| `class` avec méthodes | `struct` + `impl` | [`IMPL_SELF`](lexique/IMPL_SELF.md) |
| `virtual` + héritage | `trait` + `dyn Trait` (pas d'héritage de données) | [`TRAIT_DYN`](lexique/TRAIT_DYN.md) |
| `template<typename T>` | Génériques avec bornes de traits | [`TRAITS_GENERICS`](notions/traits/TRAITS_GENERICS.md) |
| `switch` | `match` (exhaustif, déstructurant) | [`MATCH`](lexique/MATCH.md) |
| `try` / `catch` / `throw` | `Result<T, E>` + `?` | [`ERROR_HANDLING`](notions/errors/ERROR_HANDLING.md) |
| `NULL` | `Option<T>` | [`ENUM`](lexique/ENUM.md) |
| `namespace`, headers | `mod`, `use`, `pub` | [`MOD_USE_PUB`](lexique/MOD_USE_PUB.md) |
| Makefile + `-Wall -Wextra -Werror` | `cargo build` + `cargo clippy` | [`CARGO`](notions/tooling/CARGO.md) |
| valgrind | Presque inutile : le Rust sûr ne peut pas fuir par accident ni faire de use-after-free | [`OWNERSHIP`](notions/fundamentals/OWNERSHIP.md) |
| `shared_ptr` / `weak_ptr` (C++11) | `Rc` / `Arc` / `Weak` | [`SMART_POINTERS`](notions/memory/SMART_POINTERS.md) |
| `std::map`, `m[k]++` | `BTreeMap` / `HashMap`, `entry` | [`COLLECTIONS`](notions/collections/COLLECTIONS.md) |
| foncteurs + `<algorithm>` | closures + adaptateurs d'itérateurs | [`ITERATORS_CLOSURES`](notions/functional/ITERATORS_CLOSURES.md) |
| `pthread_create` + `pthread_mutex_t` | `thread::spawn` + `Arc<Mutex<T>>` | [`CONCURRENCY`](notions/concurrency/CONCURRENCY.md) |
| `#define` | `macro_rules!` | [`MACROS`](notions/macros/MACROS.md) |
| boucle `poll()` + état par client | `async fn` + un exécuteur | [`ASYNC`](notions/async/ASYNC.md) |
