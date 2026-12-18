# 🧠 NOTIONS — les concepts par thème

> 🇬🇧 [English version](../../../en/rust/notions/INDEX.md)

La couche vue de haut : chaque page explique correctement un concept, avec un modèle mental, des schémas, des exemples détaillés et des pièges, en partant toujours de ce que fait le C/C++98. Les mots-clés ont leurs pages zoomées dans [`../lexique/`](../lexique/INDEX.md).

> 🌟 **Commence ici :** [`PHILOSOPHY.md`](PHILOSOPHY.md). Elle explique pourquoi Rust existe et les quatre idées qui donnent son sens au reste du langage.

---

## 🧱 `fundamentals/` : la couche de base

| Fichier | Sujet |
|---|---|
| [`OWNERSHIP.md`](fundamentals/OWNERSHIP.md) | Les 3 règles, déplacement vs `Copy`, `Drop` = le RAII sans la règle de trois. |
| [`BORROWING.md`](fundamentals/BORROWING.md) | `&` / `&mut`, « aliasing XOR mutation », le borrow checker face aux références C++. |
| [`LIFETIMES.md`](fundamentals/LIFETIMES.md) | `'a`, les règles d'élision, les bugs de pointeurs pendants qu'elles excluent. |
| [`TYPES.md`](fundamentals/TYPES.md) | Scalaires, entiers à largeur fixe, débordement, `String` vs `&str`, tableaux et slices. |

## 🧬 `traits/` : le polymorphisme

| Fichier | Sujet |
|---|---|
| [`TRAITS_GENERICS.md`](traits/TRAITS_GENERICS.md) | Génériques + monomorphisation (≈ templates), objets traits (≈ virtual), `derive`. |

## 🚨 `errors/`

| Fichier | Sujet |
|---|---|
| [`ERROR_HANDLING.md`](errors/ERROR_HANDLING.md) | `Option` / `Result`, l'opérateur `?`, `panic!` vs exceptions, l'hygiène de `unwrap`. |

## 🛠️ `tooling/`

| Fichier | Sujet |
|---|---|
| [`CARGO.md`](tooling/CARGO.md) | Cargo vs Makefile, `build`/`run`/`test`/`clippy`/`fmt`, éditions, `Cargo.toml`. |

---

## 🧷 `memory/` : au-delà d'un seul propriétaire

| Fichier | Sujet |
|---|---|
| [`SMART_POINTERS.md`](memory/SMART_POINTERS.md) | `Box`, `Rc`, `RefCell`, `Weak`, `Arc` : `unique_ptr` / `shared_ptr` / `weak_ptr`, plus la mutabilité intérieure. |

## 🗃️ `collections/`

| Fichier | Sujet |
|---|---|
| [`COLLECTIONS.md`](collections/COLLECTIONS.md) | `Vec`, `HashMap`, `BTreeMap`, `VecDeque` : la STL sans itérateurs invalidés. |

## 🔁 `functional/`

| Fichier | Sujet |
|---|---|
| [`ITERATORS_CLOSURES.md`](functional/ITERATORS_CLOSURES.md) | `Iterator`, adaptateurs paresseux, closures et `Fn` / `FnMut` / `FnOnce` (≈ `<algorithm>` + foncteurs). |

## 🧵 `concurrency/`

| Fichier | Sujet |
|---|---|
| [`CONCURRENCY.md`](concurrency/CONCURRENCY.md) | Threads, `Send` / `Sync`, `Arc<Mutex>`, canaux : Philosophers sans data race. |

## 🪄 `macros/`

| Fichier | Sujet |
|---|---|
| [`MACROS.md`](macros/MACROS.md) | `macro_rules!`, l'hygiène, pourquoi `println!` a un `!` (le préprocesseur C, bien fait). |

## ⏳ `async/`

| Fichier | Sujet |
|---|---|
| [`ASYNC.md`](async/ASYNC.md) | `Future`, `poll`, `Waker`, `async` / `await`, exécuteurs (la boucle `poll()` de webserv, retournée). |

---

## 🛠️ Pratique

Des exercices avec tests pour chaque fiche : `~/Desktop/POSTCC/LEARN_RUST` (un module par thème, `cargo test -p <module>`).
