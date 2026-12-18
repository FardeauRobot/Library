# 🧷 Pointeurs intelligents : `Box`, `Rc`, `RefCell`, `Weak`, `Arc`

> 🇬🇧 [English version](../../../../en/rust/notions/memory/SMART_POINTERS.md)

> **En bref.** La règle, c'est un propriétaire par valeur. Les pointeurs intelligents sont les **exceptions autorisées**. `Box<T>` met une valeur sur le tas (possédée, libérée en fin de portée). `Rc<T>` la fait partager par **plusieurs propriétaires** (comptage de références, un seul thread). `RefCell<T>` autorise la **mutation à travers une référence partagée**, vérifiée *à l'exécution*. `Weak<T>` observe sans posséder, pour casser les cycles. `Arc<T>` est le `Rc` des threads. On s'en sert quand la forme des données l'exige, pas pour faire taire le borrow checker.

Voir aussi : [`../fundamentals/OWNERSHIP.md`](../fundamentals/OWNERSHIP.md) · [`../fundamentals/BORROWING.md`](../fundamentals/BORROWING.md) · [`../concurrency/CONCURRENCY.md`](../concurrency/CONCURRENCY.md) · Côté C++ : [`MEMORY.md`](../../../cpp/notions/fundamentals/MEMORY.md)

---

## 1. Le problème, dans le C++98 que tu connais

```cpp
struct Node { int value; Node *next; };      // who deletes next? the list? the caller?
Node *shared = new Node();
a.ptr = shared; b.ptr = shared;              // two owners: who calls delete, and when?
```

C++98 n'a que des pointeurs bruts et `std::auto_ptr`, dont la copie est cassée. Chaque `t_list` de libft posait la même question : **qui libère ce maillon ?** C++11 a répondu plus tard avec `unique_ptr`, `shared_ptr` et `weak_ptr`. Rust livre les trois mêmes idées, plus une que C++ n'a pas : `RefCell`.

---

## 2. La carte

| Rust | Propriétaires | Mutation | Multi-thread | Cousin C++11 |
|---|---|---|---|---|
| `Box<T>` | 1 | via `&mut` | si `T` l'est | `unique_ptr<T>` |
| `Rc<T>` | plusieurs | ❌ (lecture seule) | ❌ | `shared_ptr<T>` (non atomique) |
| `RefCell<T>` | 1 | ✅ via `&` (vérifié à l'exécution) | ❌ | `mutable` + un drapeau de verrou |
| `Rc<RefCell<T>>` | plusieurs | ✅ | ❌ | un `shared_ptr<T>` modifiable |
| `Weak<T>` | 0 (observateur) | — | ❌ | `weak_ptr<T>` |
| `Arc<T>` / `Arc<Mutex<T>>` | plusieurs | via `Mutex` | ✅ | `shared_ptr` + `std::mutex` |

---

## 3. `Box<T>` : allocation sur le tas, un seul propriétaire

```rust
enum List { Cons(i32, Box<List>), Nil }       // without Box: "recursive type has infinite size"

let l = List::Cons(1, Box::new(List::Cons(2, Box::new(List::Nil))));
```

`Box::new` correspond à `new`, et le `delete` assorti s'exécute en fin de portée. On s'en sert pour les **types récursifs**, les **grosses valeurs** qu'on veut déplacer à bas prix, et les **objets traits** (`Box<dyn Trait>`, voir [`TRAIT_DYN`](../../lexique/TRAIT_DYN.md)).

---

## 4. `Rc<T>` : la propriété partagée

```rust
use std::rc::Rc;
let a = Rc::new(String::from("shared"));
let b = Rc::clone(&a);                // +1 refcount, NOT a deep copy
println!("{}", Rc::strong_count(&a)); // 2
drop(a);                              // 1 — the string lives on through b
```

Écris `Rc::clone(&a)` plutôt que `a.clone()` : ça dit au lecteur que c'est bon marché. `Rc` ne donne que des `&T`. Partagé **et** modifiable casserait la règle *aliasing XOR mutation*.

---

## 5. `RefCell<T>` : la mutabilité intérieure

```rust
use std::cell::RefCell;
let c = RefCell::new(vec![1]);
c.borrow_mut().push(2);          // mutable borrow through a shared reference
let r1 = c.borrow();
let r2 = c.borrow_mut();         // ❌ compiles, but PANICS at run time: "already borrowed"
```

Les mêmes règles d'emprunt, mais **vérifiées à l'exécution** plutôt qu'à la compilation. C'est le remplaçant sûr du `const_cast` de C++. `Cell<T>` en est la version légère pour les valeurs `Copy` (`get` / `set`, sans emprunt).

Le duo classique, c'est `Rc<RefCell<T>>` : plusieurs propriétaires, chacun capable de modifier.

---

## 6. `Weak<T>` : casser le cycle

```rust
use std::rc::{Rc, Weak};
use std::cell::RefCell;
struct Node {
    parent: RefCell<Weak<Node>>,        // child → parent: observes
    children: RefCell<Vec<Rc<Node>>>,   // parent → child: owns
}
// node.parent.borrow().upgrade() -> Option<Rc<Node>>: None if the parent is gone
```

Deux `Rc` qui pointent l'un vers l'autre n'atteignent jamais 0 : c'est une **fuite**. C'est la seule fuite « facile » du Rust sûr. Règle : **les liens qui possèdent descendent, les `Weak` remontent.**

---

## 7. Choisir

```text
Need heap / recursion / dyn Trait?            → Box<T>
Several owners, read-only, one thread?        → Rc<T>
… and they must mutate?                       → Rc<RefCell<T>>
Back-pointer (parent, observer)?              → Weak<T>
Several threads?                              → Arc<T>, Arc<Mutex<T>>
None of the above                             → plain ownership + borrowing (the default!)
```

> 🎤 **À dire en soutenance :** « `Box`, c'est `unique_ptr` ; `Rc`, un `shared_ptr` non atomique ; `Weak`, `weak_ptr`. `RefCell` déplace la vérification d'emprunt à l'exécution : si on viole la règle, le programme panique au lieu de corrompre la mémoire. »

➡️ Pratique : `LEARN_RUST/modules/m09_smart_pointers`.
