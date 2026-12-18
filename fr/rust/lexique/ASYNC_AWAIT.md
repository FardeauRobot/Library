# `async`, `await` : les fonctions suspendables

> 🇬🇧 [English version](../../../en/rust/lexique/ASYNC_AWAIT.md)

> **En bref.** `async` transforme une fonction ou un bloc pour qu'il renvoie un **future** au lieu de s'exécuter. `.await`, écrit **en suffixe**, suspend la fonction async courante jusqu'à ce que ce future soit prêt, sans bloquer le thread. Ce sont des mots-clés depuis l'édition 2018.

Voir aussi : [`../notions/async/ASYNC.md`](../notions/async/ASYNC.md) · [`FN.md`](FN.md) · [`MOVE.md`](MOVE.md)

---

## 1. Pont C/C++

Aucun équivalent en C ni en C++98. Le plus proche, c'est une **machine à états écrite à la main**, pilotée par `poll()` / `epoll` (webserv). C++20 a ajouté plus tard `co_await`, sur la même idée.

---

## 2. Formes

```rust
async fn fetch(id: u32) -> String { … }   // signature says String; the call returns impl Future<Output = String>
let fut = async { 1 + 1 };                // async block: a future value
let fut = async move { use_owned(s) };    // takes ownership of captures (like a move closure)
let s = fetch(3).await;                   // postfix: chains well — fetch(3).await?.len()
```

---

## 3. Ce que fait le compilateur

- `async fn f() -> T` est du sucre pour `fn f() -> impl Future<Output = T>`.
- Le corps devient un enum avec une variante par point `.await`, qui stocke les variables locales vivant au-delà de ce point.
- `.await` n'est permis **qu'à l'intérieur** de code `async`. Une `fn` ordinaire doit confier le future à un exécuteur (`block_on`).

---

## 4. Pièges

| Symptôme | Cause |
|---|---|
| Avertissement « futures do nothing unless you `.await` or poll them » | `.await` oublié |
| `await` is only allowed inside `async` functions and blocks | `.await` appelé depuis une `fn` synchrone |
| Le programme se fige | un appel bloquant dans du code async, ou un future qui renvoie `Pending` sans réveil |
