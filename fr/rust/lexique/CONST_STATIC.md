# `const`, `static` : valeurs de compilation et globales

> 🇬🇧 [English version](../../../en/rust/lexique/CONST_STATIC.md)

> **En bref.** `const` est une **valeur de compilation** copiée à chaque endroit où elle est utilisée, comme un `#define` typé. `static` est **un emplacement mémoire fixe** qui vit pendant tout le programme, comme une globale C. Un `static mut` ne peut être touché que dans un bloc `unsafe`. Rust rend volontairement les globales modifiables pénibles.

Voir aussi : [`LET_MUT.md`](LET_MUT.md) · [`UNSAFE_EXTERN.md`](UNSAFE_EXTERN.md) · [`../notions/fundamentals/LIFETIMES.md`](../notions/fundamentals/LIFETIMES.md)

---

## 1. Pont C/C++

| C / C++98 | Rust | Remarque |
|---|---|---|
| `#define MAX 42` | `const MAX: u32 = 42;` | Typée et avec une portée |
| `const int N = 10;` (portée fichier) | `const N: i32 = 10;` | |
| `static int counter;` (une globale) | `static COUNTER: AtomicU32 = ...;` | Thread-safe par construction |
| `int g_count;` (une globale modifiable) | `static mut G: i32 = 0;` + `unsafe` | Déconseillé |
| `const char *msg = "hi";` | `static MSG: &str = "hi";` | |
| Locale `static` (garde sa valeur entre les appels) | Un `static` dans la fonction | Pareil |
| `static` sur une fonction (privée au fichier) | N'écris simplement pas `pub` | Un autre sens du `static` du C que Rust n'utilise pas |
| Une fonction membre `const` | `&self` | Voir [`IMPL_SELF`](IMPL_SELF.md). Rien à voir |

L'annotation de type est **obligatoire** pour les deux : `const X = 5;` ne compile pas.

---

## 2. `const`

```rust
const SECONDS_PER_DAY: u64 = 24 * 60 * 60;      // evaluated at compile time
const PRIMES: [u32; 5] = [2, 3, 5, 7, 11];

const fn cube(x: u64) -> u64 { x * x * x }      // callable at compile time
const BIG: u64 = cube(1000);

struct Grid;
impl Grid { const WIDTH: usize = 80; }          // an associated const

fn main() {
    let buf = [0u8; Grid::WIDTH];               // array sizes need a const
    println!("{SECONDS_PER_DAY} {} {BIG} {}", PRIMES[4], buf.len());
}
```

Un `const` n'a **pas d'adresse unique**. Chaque utilisation est une nouvelle copie, ce qui explique qu'un `const` ne peut pas être modifiable, et que `&CONST` à deux endroits peut donner deux pointeurs différents.

`const fn` ressemble au `constexpr` du C++11 : la même fonction peut s'exécuter à la compilation ou à l'exécution.

---

## 3. `static`

```rust
use std::sync::atomic::{AtomicU32, Ordering};

static GREETING: &str = "hello";                 // one location, 'static lifetime
static CALLS: AtomicU32 = AtomicU32::new(0);     // a thread-safe mutable global

fn tracked() {
    CALLS.fetch_add(1, Ordering::Relaxed);       // no unsafe needed: atomics are Sync
}

fn main() {
    tracked();
    tracked();
    println!("{GREETING}: {} calls", CALLS.load(Ordering::Relaxed));
}
```

Un `static` doit être `Sync` (partageable sans danger entre threads), puisque n'importe quel thread peut l'atteindre. C'est pourquoi un simple `static X: Cell<i32>` ne compile pas, alors qu'un atomique ou un `Mutex` oui.

---

## 4. `static mut` : la porte de sortie

```rust
static mut COUNTER: u32 = 0;

fn bump() {
    unsafe { COUNTER += 1; }   // you promise: no other thread is doing this right now
}

fn main() {
    bump();
    bump();
    let n = unsafe { COUNTER };   // copy the value out; don't take a reference
    println!("{n}");
}
```

Depuis l'édition 2024, prendre une **référence** vers un `static mut` (`&COUNTER`, et donc `println!("{}", COUNTER)`, qui emprunte) est une erreur par défaut. Chaque accès est une data race potentielle, et le compilateur ne peut pas le vérifier. Utilise plutôt un atomique, un `Mutex` ou `std::sync::OnceLock`.

---

## 5. `'static` : la durée de vie, pas le mot-clé

`'static` signifie *« valide pendant tout le programme »*. Les littéraux de chaîne sont des `&'static str` parce qu'ils vivent dans la section de données en lecture seule du binaire. Une borne `T: 'static` signifie *« T ne contient aucune donnée empruntée susceptible d'expirer »*. Ça ne veut **pas** dire que T est une variable statique. Voir [`LIFETIMES`](../notions/fundamentals/LIFETIMES.md).

---

## 6. Lequel choisir ?

```
 Do I need ONE address that persists (a counter, a table, a lock)?
   ├─ no  → const
   └─ yes → static
             └─ mutable? → an atomic / Mutex / OnceLock inside the static
                           (static mut only for FFI or embedded, with care)
```
