# `fn`, `return` : les fonctions et l'expression finale

> 🇬🇧 [English version](../../../en/rust/lexique/FN.md)

> **En bref.** `fn nom(param: Type) -> Ret { corps }`. Les types des paramètres sont **toujours** écrits ; l'inférence s'arrête aux frontières des fonctions. La dernière expression du corps, **sans point-virgule**, est la valeur de retour. `return` existe pour les sorties anticipées.

Voir aussi : [`CONTROL_FLOW.md`](CONTROL_FLOW.md) · [`IMPL_SELF.md`](IMPL_SELF.md) · [`../notions/fundamentals/LIFETIMES.md`](../notions/fundamentals/LIFETIMES.md)

---

## 1. Pont C/C++

| C++98 | Rust |
|---|---|
| `int add(int a, int b) { return a + b; }` | `fn add(a: i32, b: i32) -> i32 { a + b }` |
| `void f()` | `fn f()` : renvoie `()`, le type unité |
| Déclaration dans le `.hpp`, définition dans le `.cpp` | Une seule définition ; l'ordre dans le fichier n'a pas d'importance, et il n'y a pas de prototypes |
| Surcharge `f(int)` / `f(double)` | **Aucune.** Utilise des noms différents ou un trait |
| Arguments par défaut `f(int x = 0)` | **Aucun.** Utilise `Option<T>` ou un builder |
| `static void helper()` (local au fichier) | Privée par défaut ; `pub fn` pour exporter. Voir [`MOD_USE_PUB`](MOD_USE_PUB.md) |

---

## 2. Expressions vs instructions, et pourquoi le point-virgule compte

En Rust, presque tout est une **expression** qui produit une valeur : blocs, `if`, `match`, `loop`. Un point-virgule transforme une expression en instruction et jette la valeur, ne laissant que `()`.

```rust
fn square(x: i32) -> i32 {
    x * x              // no `;` → this value is returned
}

fn clamp(x: i32) -> i32 {
    if x < 0 {
        return 0;      // early exit: `return` is for this
    }
    if x > 100 { 100 } else { x }   // `if` is an expression, like C's ternary
}

fn main() {
    let y = {          // a block is an expression too
        let t = 3;
        t + 1
    };
    println!("{} {} {}", square(4), clamp(-5), y);
}
```

```rust,compile_fail
fn square(x: i32) -> i32 {
    x * x;   // error[E0308]: mismatched types, expected `i32`, found `()`
}
fn main() { square(2); }
```

Le compilateur te le dit même : *« remove this semicolon to return this value »*.

---

## 3. Les paramètres sont des motifs

```rust
fn dist((x1, y1): (f64, f64), (x2, y2): (f64, f64)) -> f64 {
    ((x2 - x1).powi(2) + (y2 - y1).powi(2)).sqrt()
}

fn main() {
    println!("{}", dist((0.0, 0.0), (3.0, 4.0)));
}
```

Le passage se fait toujours **par valeur** (un déplacement ou une copie). Pour passer par référence, tu écris `&T` / `&mut T` dans le type, et `&x` / `&mut x` au site d'appel, donc l'appel lui-même te montre ce qui peut être modifié :

```rust
fn bump(n: &mut i32) { *n += 1; }

fn main() {
    let mut a = 1;
    bump(&mut a);   // visible at the call site; C++'s `bump(a)` hides this
    println!("{a}");
}
```

---

## 4. `!` : la fonction qui ne revient jamais

```rust
fn fail(msg: &str) -> ! {
    panic!("{msg}");
}

fn main() {
    let n: i32 = if true { 1 } else { fail("unreachable") }; // `!` fits any type
    println!("{n}");
}
```

`!` est le type *never* (« jamais »). `panic!`, `std::process::exit` et une boucle infinie `loop {}` l'ont tous. C'est ce qu'est `[[noreturn]]` en C++11, ou `__attribute__((noreturn))` en C.

---

## 5. Pointeurs de fonctions

```rust
fn double(x: i32) -> i32 { x * 2 }

fn apply(f: fn(i32) -> i32, v: i32) -> i32 { f(v) }

fn main() {
    let ops: [fn(i32) -> i32; 1] = [double]; // a dispatch table, like Harl in CPP01
    println!("{}", apply(ops[0], 21));
}
```

`fn(i32) -> i32` est un simple pointeur de code, comme le `int (*)(int)` du C. Les closures (`|x| x * 2`) en sont la version enrichie. Voir [`MOVE.md`](MOVE.md).

---

## 6. Pièges

| Symptôme | Cause |
|---|---|
| `expected i32, found ()` | Un `;` égaré sur l'expression finale |
| `missing type for function argument` | Les paramètres ne sont jamais inférés |
| `this function takes 1 argument but 2 were supplied` | Pas de surcharge ni d'arguments par défaut |
| `-> ()` écrit à la main | Légal mais bruyant. Omets entièrement le `->` |
