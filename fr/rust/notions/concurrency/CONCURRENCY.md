# 🧵 Concurrence : threads, `Send` / `Sync`, `Mutex`, canaux

> 🇬🇧 [English version](../../../../en/rust/notions/concurrency/CONCURRENCY.md)

> **En bref.** C'est la « concurrence sans crainte » : la règle d'emprunt (*plusieurs lecteurs XOR un seul écrivain*) exclut aussi les **data races**. Deux traits marqueurs la font tenir entre threads. `Send` veut dire « peut être déplacé vers un autre thread », `Sync` veut dire « peut être partagé par référence entre threads ». On partage un état avec `Arc<Mutex<T>>`, et on **ne peut pas** toucher la donnée sans tenir le verrou. Ou bien on ne partage rien et on envoie des messages par des canaux. Rust n'empêche **pas** les interblocages ni les erreurs de logique.

Voir aussi : [`../fundamentals/BORROWING.md`](../fundamentals/BORROWING.md) · [`../memory/SMART_POINTERS.md`](../memory/SMART_POINTERS.md) · [`../async/ASYNC.md`](../async/ASYNC.md) · [`../../lexique/MOVE.md`](../../lexique/MOVE.md)

---

## 1. Le problème, dans le C que tu connais (Philosophers)

```c
pthread_mutex_t lock;
int meals = 0;                        // the mutex and the data are unrelated, for the compiler
void *routine(void *arg) {
    meals++;                          // forgot to lock → data race, works 99 % of the time
    return NULL;
}
```

En C, le mutex **ne protège rien par lui-même** : c'est une convention. Helgrind ou `-fsanitize=thread` attraperont peut-être la race. Rust fait entrer la convention dans le type : la donnée vit **à l'intérieur** du `Mutex`.

---

## 2. Lancer et attendre un thread

```rust
use std::thread;
let v = vec![1, 2, 3];
let h = thread::spawn(move || v.iter().sum::<i32>());   // `move`: the thread owns v
let total = h.join().unwrap();                          // pthread_join, with the return value
```

Pourquoi `move` ? Le thread peut survivre à la fonction courante, donc il ne peut pas **emprunter** ses variables locales. C'est la contrainte `'static` de `spawn`.

Les **threads à portée** (`thread::scope`) peuvent emprunter, car la portée garantit que tous les threads sont attendus avant de rendre la main :

```rust
thread::scope(|s| {
    for chunk in data.chunks(100) {
        s.spawn(move || chunk.iter().sum::<i64>());     // borrows `data`, no copy
    }
});                                                     // all joined here
```

---

## 3. État partagé : `Arc<Mutex<T>>`

```rust
use std::sync::{Arc, Mutex};
let counter = Arc::new(Mutex::new(0));
let handles: Vec<_> = (0..8).map(|_| {
    let c = Arc::clone(&counter);                      // one owner per thread
    thread::spawn(move || { *c.lock().unwrap() += 1; })
}).collect();
for h in handles { h.join().unwrap(); }
```

- `Arc` est un `Rc` atomique : plusieurs threads peuvent posséder la valeur.
- `lock()` renvoie un **garde**. On n'atteint la donnée qu'à travers lui, et le déverrouillage se fait quand le garde est détruit (RAII).
- `RwLock` permet plusieurs lecteurs ou un seul écrivain. `AtomicU64` et ses cousins se passent de verrou, pour les compteurs.

---

## 4. `Send` et `Sync` : l'arbitre du compilateur

| Type | `Send` ? | `Sync` ? | Pourquoi |
|---|---|---|---|
| `i32`, `String`, `Vec<T>` | ✅ | ✅ | données possédées ordinaires |
| `Rc<T>` | ❌ | ❌ | compteur non atomique : deux threads pourraient le corrompre |
| `Arc<T>` | ✅ | ✅ (si `T` l'est) | compteur atomique |
| `RefCell<T>` | ✅ | ❌ | son drapeau d'emprunt n'est pas atomique |
| `Mutex<T>` | ✅ | ✅ | c'est tout son rôle |

Essaie `thread::spawn(move || rc.clone())` et tu obtiens `Rc<…> cannot be sent between threads safely`. Le bug est attrapé à la **compilation**.

---

## 5. Passage de messages : les canaux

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

`send` **déplace** la valeur : l'émetteur ne peut plus y toucher. C'est un transfert de propriété entre threads.

---

## 6. Philosophers, version Rust

```rust
let forks: Arc<Vec<Mutex<()>>> = Arc::new((0..n).map(|_| Mutex::new(())).collect());
// philosopher i takes forks i and (i+1)%n — ALWAYS lowest index first → no circular wait
let (a, b) = (i.min((i + 1) % n), i.max((i + 1) % n));
let _l = forks[a].lock().unwrap();
let _r = forks[b].lock().unwrap();     // both released at end of scope
```

La data race est impossible. L'**interblocage**, lui, reste à ta charge, avec la même astuce d'ordre de prise des ressources qu'en C.

---

## 7. Ce que Rust n'empêche PAS

Les interblocages, les livelocks, la famine, et la logique fausse (vérifier puis agir à travers deux verrous séparés). `lock().unwrap()` panique aussi si un autre thread a paniqué en tenant le verrou : c'est l'**empoisonnement** du verrou.

> 🎤 **À dire en soutenance :** « En C, le mutex et la donnée ne sont liés que par convention. En Rust, la donnée est dans le `Mutex`, et `Send` / `Sync` refusent à la compilation tout partage dangereux. Les data races disparaissent, pas les interblocages. »

➡️ Pratique : `LEARN_RUST/modules/m10_concurrency`.
