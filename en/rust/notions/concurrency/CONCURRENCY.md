# 🧵 Concurrency: Threads, `Send`/`Sync`, `Mutex`, Channels

> **TL;DR.** "Fearless concurrency": the borrowing rule (*many readers XOR one writer*) also rules out **data races**. Two marker traits make it work across threads. `Send` means "may be moved to another thread" and `Sync` means "may be shared by reference between threads". Share state with `Arc<Mutex<T>>`: you **can't** touch the data without holding the lock. Or don't share at all and send messages through channels. Rust does **not** prevent deadlocks or logic races.

Related: [`../fundamentals/BORROWING.md`](../fundamentals/BORROWING.md) · [`../memory/SMART_POINTERS.md`](../memory/SMART_POINTERS.md) · [`../async/ASYNC.md`](../async/ASYNC.md) · [`../../lexique/MOVE.md`](../../lexique/MOVE.md)

---

## 1. The problem, in C you already know (Philosophers)

```c
pthread_mutex_t lock;
int meals = 0;                        // the mutex and the data are unrelated, for the compiler
void *routine(void *arg) {
    meals++;                          // forgot to lock → data race, works 99 % of the time
    return NULL;
}
```

In C the mutex **protects nothing by itself**. It's a convention. Helgrind or `-fsanitize=thread` might catch the race. Rust makes the convention part of the type: the data lives **inside** the `Mutex`.

---

## 2. Spawning and joining

```rust
use std::thread;
let v = vec![1, 2, 3];
let h = thread::spawn(move || v.iter().sum::<i32>());   // `move`: the thread owns v
let total = h.join().unwrap();                          // pthread_join, with the return value
```

Why `move`? The thread may outlive the current function, so it can't **borrow** locals. That is the `'static` bound on `spawn`.

**Scoped threads** may borrow, because the scope guarantees every thread is joined before it returns:

```rust
thread::scope(|s| {
    for chunk in data.chunks(100) {
        s.spawn(move || chunk.iter().sum::<i64>());     // borrows `data`, no copy
    }
});                                                     // all joined here
```

---

## 3. Shared state: `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
let counter = Arc::new(Mutex::new(0));
let handles: Vec<_> = (0..8).map(|_| {
    let c = Arc::clone(&counter);                      // one owner per thread
    thread::spawn(move || { *c.lock().unwrap() += 1; })
}).collect();
for h in handles { h.join().unwrap(); }
```

- `Arc` is an atomic `Rc`, so several threads can own the value.
- `lock()` returns a **guard**. The data is reachable only through the guard, and the unlock happens when the guard is dropped (RAII).
- `RwLock` gives many readers or one writer. `AtomicU64` and friends need no lock, for counters.

---

## 4. `Send` and `Sync`: the compiler's referee

| Type | `Send`? | `Sync`? | Why |
|---|---|---|---|
| `i32`, `String`, `Vec<T>` | ✅ | ✅ | plain owned data |
| `Rc<T>` | ❌ | ❌ | non-atomic refcount: two threads could corrupt it |
| `Arc<T>` | ✅ | ✅ (if `T` is) | atomic refcount |
| `RefCell<T>` | ✅ | ❌ | its borrow flag isn't atomic |
| `Mutex<T>` | ✅ | ✅ | that's its whole job |

Try `thread::spawn(move || rc.clone())` and you get `Rc<…> cannot be sent between threads safely`. The bug is caught at **compile** time.

---

## 5. Message passing: channels

```rust
use std::sync::mpsc;                  // multi-producer, single-consumer
let (tx, rx) = mpsc::channel();
for id in 0..3 {
    let tx = tx.clone();
    thread::spawn(move || tx.send(id * id).unwrap());
}
drop(tx);                             // otherwise the loop below waits forever
for v in rx { println!("{v}"); }      // ends when every sender is dropped
```

`send` **moves** the value, so the sender can't touch it afterwards. That's ownership transfer between threads.

---

## 6. Philosophers, the Rust way

```rust
let forks: Arc<Vec<Mutex<()>>> = Arc::new((0..n).map(|_| Mutex::new(())).collect());
// philosopher i takes forks i and (i+1)%n — ALWAYS lowest index first → no circular wait
let (a, b) = (i.min((i + 1) % n), i.max((i + 1) % n));
let _l = forks[a].lock().unwrap();
let _r = forks[b].lock().unwrap();     // both released at end of scope
```

The data race is impossible. The **deadlock** is still yours to avoid, with the same resource-ordering trick you used in C.

---

## 7. What Rust does NOT prevent

Deadlocks, livelocks, starvation, and wrong logic (check-then-act across two separate locks). `lock().unwrap()` also panics if another thread panicked while it held the lock: this is lock **poisoning**.

> 🎤 **Defense line:** "In C the mutex and the data are linked only by convention. In Rust the data is inside the `Mutex` and `Send`/`Sync` reject unsafe sharing at compile time. Data races are gone, deadlocks are not."

➡️ Practice: `LEARN_RUST/modules/m10_concurrency`.
