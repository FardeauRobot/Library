# ⏳ Async: Futures, `poll`, `async`/`await`, Executors

> **TL;DR.** An `async fn` doesn't run when called. It returns a **future**, a state machine with one method: `poll`. Polling it either returns `Ready(value)` or `Pending`. In the second case the future has registered a **`Waker`** to say "poll me again when I can progress". An **executor** (tokio, smol, or 15 lines of your own) runs the poll loop. This is webserv's `poll()`/`epoll` loop, turned inside out: you write sequential code and the compiler builds the state machine.

Related: [`../concurrency/CONCURRENCY.md`](../concurrency/CONCURRENCY.md) · [`../../lexique/ASYNC_AWAIT.md`](../../lexique/ASYNC_AWAIT.md) · [`../traits/TRAITS_GENERICS.md`](../traits/TRAITS_GENERICS.md)

---

## 1. The problem, in C++98 you already know (webserv)

```cpp
while (true) {
    poll(fds, n, -1);                          // wait for ANY socket to be ready
    for (each fd ready) {
        Client &c = clients[fd];
        switch (c.state) {                     // hand-written state machine per client
            case READING_HEADERS: …; break;
            case READING_BODY:    …; break;
            case WRITING:         …; break;
        }
    }
}
```

One thread serves thousands of clients, but you write every client as an explicit `state` enum and resume it by hand. Threads would be simpler to write and heavier to run. `async` gives you the thread's simplicity at the event loop's cost.

---

## 2. The `Future` trait

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
pub enum Poll<T> { Ready(T), Pending }
```

- `Ready(v)`: done, here's the value.
- `Pending`: not yet. **Before** returning it, the future must arrange for `cx.waker().wake()` to be called once progress is possible (a socket became readable, a timer fired). Otherwise nobody polls it again.
- `Pin`: the generated state machine may hold references into itself, so it must not move in memory once polled.

---

## 3. `async` / `await`: the compiler writes the state machine

```rust
async fn handle(sock: Socket) -> Result<(), Error> {
    let req = read_request(&sock).await?;     // suspension point 1
    let body = load_file(&req.path).await?;   // suspension point 2
    sock.write_all(&body).await?;             // suspension point 3
    Ok(())
}
```

Each `.await` becomes a state of an enum the compiler generates, exactly your `READING_HEADERS / READING_BODY / WRITING` switch. Local variables that live across an `.await` are stored in that enum.

**Lazy:** `handle(sock);` without `.await` or an executor does **nothing**, and the compiler warns you.

---

## 4. The executor: the `poll()` loop

The standard library defines `Future` but ships **no runtime**. A minimal single-future executor:

```rust
fn block_on<F: Future>(fut: F) -> F::Output {
    let mut fut = std::pin::pin!(fut);
    let waker = Waker::from(Arc::new(ThreadWaker(thread::current())));   // wake = unpark this thread
    let mut cx = Context::from_waker(&waker);
    loop {
        match fut.as_mut().poll(&mut cx) {
            Poll::Ready(v) => return v,
            Poll::Pending => thread::park(),      // sleep until someone calls wake()
        }
    }
}
```

Real runtimes (tokio) add a task queue, an `epoll`/`kqueue` reactor that calls the wakers, timers, and a thread pool.

---

## 5. Async vs threads

| | Threads | Async |
|---|---|---|
| Cost per task | ~8 MB of stack reserved; OS scheduling | a few bytes (the state machine) |
| Good for | CPU-bound work | I/O-bound work: many sockets, waiting |
| Blocking call inside | fine | ❌ freezes every task on that thread |
| Needs | `std` only | a runtime (tokio…) for real I/O |

---

## 6. Pitfalls

- Calling a **blocking** function (`std::thread::sleep`, `std::fs::read`) inside async code: it blocks the whole executor thread.
- Holding a `std::sync::Mutex` guard across an `.await`.
- Forgetting `.await`: the future is built and then dropped without ever running.
- "Function coloring": `async fn` can only be awaited from async code. `main` needs a `block_on` (or `#[tokio::main]`).

> 🎤 **Defense line:** "An `async fn` compiles into a state machine implementing `Future`. The executor polls it, and `Pending` plus a `Waker` replace webserv's hand-written `poll()` loop and per-client state."

➡️ Practice: `LEARN_RUST/modules/m12_async` (std only, no tokio).
