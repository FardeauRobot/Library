# ⏳ Async : futures, `poll`, `async` / `await`, exécuteurs

> 🇬🇧 [English version](../../../../en/rust/notions/async/ASYNC.md)

> **En bref.** Une `async fn` ne s'exécute pas quand on l'appelle. Elle renvoie un **future** : une machine à états qui a une seule méthode, `poll`. Le sonder renvoie soit `Ready(valeur)`, soit `Pending`. Dans le second cas, le future a enregistré un **`Waker`** pour dire « sonde-moi à nouveau quand je pourrai avancer ». Un **exécuteur** (tokio, smol, ou une quinzaine de lignes de ta main) fait tourner la boucle de `poll`. C'est la boucle `poll()` / `epoll` de webserv, retournée : tu écris du code séquentiel, et le compilateur construit la machine à états.

Voir aussi : [`../concurrency/CONCURRENCY.md`](../concurrency/CONCURRENCY.md) · [`../../lexique/ASYNC_AWAIT.md`](../../lexique/ASYNC_AWAIT.md) · [`../traits/TRAITS_GENERICS.md`](../traits/TRAITS_GENERICS.md)

---

## 1. Le problème, dans le C++98 que tu connais (webserv)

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

Un seul thread sert des milliers de clients, mais tu écris chaque client comme un enum `state` explicite, et tu le reprends à la main. Des threads seraient plus simples à écrire et plus lourds à exécuter. `async` donne la simplicité du thread au coût de la boucle d'événements.

---

## 2. Le trait `Future`

```rust
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
pub enum Poll<T> { Ready(T), Pending }
```

- `Ready(v)` : terminé, voici la valeur.
- `Pending` : pas encore. **Avant** de le renvoyer, le future doit faire en sorte que `cx.waker().wake()` soit appelé dès qu'il pourra avancer (socket lisible, minuterie écoulée). Sinon, plus personne ne le sonde.
- `Pin` : la machine à états générée peut contenir des références vers elle-même, donc elle ne doit plus bouger en mémoire une fois sondée.

---

## 3. `async` / `await` : le compilateur écrit la machine à états

```rust
async fn handle(sock: Socket) -> Result<(), Error> {
    let req = read_request(&sock).await?;     // suspension point 1
    let body = load_file(&req.path).await?;   // suspension point 2
    sock.write_all(&body).await?;             // suspension point 3
    Ok(())
}
```

Chaque `.await` devient un état d'un enum généré par le compilateur : exactement ton `switch` `READING_HEADERS / READING_BODY / WRITING`. Les variables locales qui vivent au-delà d'un `.await` sont rangées dans cet enum.

**Paresseux :** `handle(sock);` sans `.await` ni exécuteur ne fait **rien**, et le compilateur te prévient.

---

## 4. L'exécuteur : la boucle `poll()`

La bibliothèque standard définit `Future` mais **ne fournit aucun runtime**. Un exécuteur minimal, pour un seul future :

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

Les vrais runtimes (tokio) y ajoutent une file de tâches, un réacteur `epoll` / `kqueue` qui appelle les wakers, des minuteries et un pool de threads.

---

## 5. Async ou threads ?

| | Threads | Async |
|---|---|---|
| Coût par tâche | ~8 Mo de pile réservés ; ordonnancement par l'OS | quelques octets (la machine à états) |
| Bon pour | le calcul (CPU) | les E/S : beaucoup de sockets, de l'attente |
| Un appel bloquant dedans | sans souci | ❌ fige toutes les tâches de ce thread |
| Nécessite | `std` seule | un runtime (tokio…) pour de vraies E/S |

---

## 6. Pièges

- Appeler une fonction **bloquante** (`std::thread::sleep`, `std::fs::read`) dans du code async : elle bloque tout le thread de l'exécuteur.
- Garder un garde de `std::sync::Mutex` à travers un `.await`.
- Oublier `.await` : le future est construit, puis détruit sans jamais s'exécuter.
- La « coloration » des fonctions : une `async fn` ne s'attend que depuis du code async. `main` a besoin d'un `block_on` (ou de `#[tokio::main]`).

> 🎤 **À dire en soutenance :** « Une `async fn` compile en une machine à états qui implémente `Future`. L'exécuteur la sonde, et `Pending` accompagné d'un `Waker` remplace la boucle `poll()` écrite à la main de webserv, avec son état par client. »

➡️ Pratique : `LEARN_RUST/modules/m12_async` (std seule, sans tokio).
