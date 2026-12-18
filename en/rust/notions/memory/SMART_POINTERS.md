# 🧷 Smart Pointers: `Box`, `Rc`, `RefCell`, `Weak`, `Arc`

> **TL;DR.** One owner per value is the rule. Smart pointers are the **sanctioned exceptions**. `Box<T>` puts a value on the heap (owned, freed at scope end). `Rc<T>` lets **several owners** share it (reference-counted, single thread). `RefCell<T>` allows **mutation through a shared reference**, checked at *run time*. `Weak<T>` observes without owning, to break cycles. `Arc<T>` is `Rc` for threads. Reach for them when the data's shape needs it, not to silence the borrow checker.

Related: [`../fundamentals/OWNERSHIP.md`](../fundamentals/OWNERSHIP.md) · [`../fundamentals/BORROWING.md`](../fundamentals/BORROWING.md) · [`../concurrency/CONCURRENCY.md`](../concurrency/CONCURRENCY.md) · C++ side: [`MEMORY.md`](../../../cpp/notions/fundamentals/MEMORY.md)

---

## 1. The problem, in C++98 you already know

```cpp
struct Node { int value; Node *next; };      // who deletes next? the list? the caller?
Node *shared = new Node();
a.ptr = shared; b.ptr = shared;              // two owners: who calls delete, and when?
```

C++98 has raw pointers and `std::auto_ptr` (broken copy semantics). Every `t_list` in libft asked the same question: **who frees this node?** C++11 later answered with `unique_ptr`, `shared_ptr`, `weak_ptr`. Rust ships the same three ideas, plus one C++ doesn't have: `RefCell`.

---

## 2. The map

| Rust | Owners | Mutation | Thread-safe | C++11 cousin |
|---|---|---|---|---|
| `Box<T>` | 1 | through `&mut` | if `T` is | `unique_ptr<T>` |
| `Rc<T>` | many | ❌ (read-only) | ❌ | `shared_ptr<T>` (non-atomic) |
| `RefCell<T>` | 1 | ✅ through `&` (run-time check) | ❌ | `mutable` + a runtime lock flag |
| `Rc<RefCell<T>>` | many | ✅ | ❌ | `shared_ptr<T>` you can write through |
| `Weak<T>` | 0 (observer) | — | ❌ | `weak_ptr<T>` |
| `Arc<T>` / `Arc<Mutex<T>>` | many | via `Mutex` | ✅ | `shared_ptr` + `std::mutex` |

---

## 3. `Box<T>`: heap allocation, single owner

```rust
enum List { Cons(i32, Box<List>), Nil }       // without Box: "recursive type has infinite size"

let l = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
```

`Box::new` = `new`; the matching `delete` runs at scope end. Use it for **recursive types**, **large values** you want to move cheaply, and **trait objects** (`Box<dyn Trait>`, see [`TRAIT_DYN`](../../lexique/TRAIT_DYN.md)).

---

## 4. `Rc<T>`: shared ownership

```rust
use std::rc::Rc;
let a = Rc::new(String::from("shared"));
let b = Rc::clone(&a);                // +1 refcount, NOT a deep copy
println!("{}", Rc::strong_count(&a)); // 2
drop(a);                              // 1 — the string lives on through b
```

Write `Rc::clone(&a)` rather than `a.clone()`: it tells the reader it's cheap. `Rc` gives only `&T`. Shared **and** mutable would break *aliasing XOR mutation*.

---

## 5. `RefCell<T>`: interior mutability

```rust
use std::cell::RefCell;
let c = RefCell::new(vec![1]);
c.borrow_mut().push(2);          // mutable borrow through a shared reference
let r1 = c.borrow();
let r2 = c.borrow_mut();         // ❌ compiles, but PANICS at run time: "already borrowed"
```

Same borrowing rules, **enforced at run time** instead of compile time. It's the safe replacement for C++'s `const_cast`. `Cell<T>` is the light version for `Copy` values (`get`/`set`, no borrow).

The classic combo is `Rc<RefCell<T>>`: several owners, each able to mutate.

---

## 6. `Weak<T>`: break the cycle

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;
struct Node {
    parent: RefCell<Weak<Node>>,        // child → parent: observes
    children: RefCell<Vec<Rc<Node>>>,   // parent → child: owns
}
// node.parent.borrow().upgrade() -> Option<Rc<Node>>: None if the parent is gone
```

Two `Rc` pointing at each other never reach count 0, so you get a **leak**. It's the only "easy" leak in safe Rust. Rule: **owning edges go down, `Weak` edges go up.**

---

## 7. Choosing

```text
Need heap / recursion / dyn Trait?            → Box<T>
Several owners, read-only, one thread?        → Rc<T>
… and they must mutate?                       → Rc<RefCell<T>>
Back-pointer (parent, observer)?              → Weak<T>
Several threads?                              → Arc<T>, Arc<Mutex<T>>
None of the above                             → plain ownership + borrowing (the default!)
```

> 🎤 **Defense line:** "`Box` is `unique_ptr`, `Rc` is a non-atomic `shared_ptr`, `Weak` is `weak_ptr`. `RefCell` moves the borrow check to run time: break the rule and it panics instead of corrupting memory."

➡️ Practice: `LEARN_RUST/modules/m09_smart_pointers`.
