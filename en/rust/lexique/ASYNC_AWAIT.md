# `async`, `await`: Suspendable Functions

> **TL;DR.** `async` turns a function or block into one that returns a **future** instead of running. `.await`, written **postfix**, suspends the current async function until that future is ready, without blocking the thread. Both are keywords since edition 2018.

Related: [`../notions/async/ASYNC.md`](../notions/async/ASYNC.md) · [`FN.md`](FN.md) · [`MOVE.md`](MOVE.md)

---

## 1. C/C++ bridge

No equivalent in C or C++98. The closest is a **hand-written state machine** driven by `poll()`/`epoll` (webserv). C++20 later added `co_await`, built on the same idea.

---

## 2. Forms

```rust
async fn fetch(id: u32) -> String { … }   // signature says String; the call returns impl Future<Output = String>
let fut = async { 1 + 1 };                // async block: a future value
let fut = async move { use_owned(s) };    // takes ownership of captures (like a move closure)
let s = fetch(3).await;                   // postfix: chains well — fetch(3).await?.len()
```

---

## 3. What the compiler does

- `async fn f() -> T` is sugar for `fn f() -> impl Future<Output = T>`.
- The body becomes an enum with one variant per `.await` point, storing the locals that live across it.
- `.await` is allowed **only** inside `async` code. A plain `fn` must hand the future to an executor (`block_on`).

---

## 4. Pitfalls

| Symptom | Cause |
|---|---|
| Warning "futures do nothing unless you `.await` or poll them" | forgot `.await` |
| `await` is only allowed inside `async` functions and blocks | calling `.await` from a sync `fn` |
| Program hangs | a blocking call inside async code, or a future returning `Pending` without waking |
