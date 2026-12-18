# `if` `else` `loop` `while` `for` `in` `break` `continue` : le flot de contrôle

> 🇬🇧 [English version](../../../en/rust/lexique/CONTROL_FLOW.md)

> **En bref.** Les mêmes mots qu'en C, avec trois différences : les conditions doivent être des `bool` (pas de `if (ptr)`), `if` et `loop` sont des **expressions** qui produisent des valeurs, et `for` ne parcourt que des **itérateurs**. Il n'y a pas de `for (i = 0; i < n; i++)` à la C.

Voir aussi : [`MATCH.md`](MATCH.md) · [`BOOL.md`](BOOL.md) · [`FN.md`](FN.md)

---

## 1. En un coup d'œil

| C / C++98 | Rust |
|---|---|
| `if (x > 0) {...}` | `if x > 0 {...}` : pas de parenthèses, accolades **obligatoires** |
| `if (ptr)` / `if (n)` | ❌ Tu dois écrire `if n != 0`. Les conditions doivent être des `bool` |
| `c ? a : b` | `if c { a } else { b }` |
| `while (1)` / `for (;;)` | `loop { }` |
| `for (int i = 0; i < n; i++)` | `for i in 0..n` |
| `for (i = n - 1; i >= 0; i--)` | `for i in (0..n).rev()` |
| `do { } while (c);` | `loop { ...; if !c { break; } }` |
| `goto` pour sortir de boucles imbriquées | Étiquettes de boucle : `break 'outer;` |

---

## 2. `if` / `else` est une expression

```rust
fn main() {
    let n = 7;
    let parity = if n % 2 == 0 { "even" } else { "odd" }; // both arms must have the same type
    println!("{n} is {parity}");

    if n < 0 {
        println!("negative");
    } else if n == 0 {
        println!("zero");
    } else {
        println!("positive");
    }
}
```

```rust,compile_fail
fn main() {
    let n = 3;
    if n { println!("C habit"); } // error[E0308]: expected `bool`, found integer
}
```

---

## 3. `loop` : infini, et peut renvoyer une valeur

```rust
fn main() {
    let mut tries = 0;
    let found = loop {
        tries += 1;
        if tries * tries > 50 {
            break tries;        // `break value` → that's the value of the `loop` expression
        }
    };
    println!("{found}");
}
```

Seul `loop` peut faire `break` avec une valeur. Un `while` ou un `for` peut s'exécuter zéro fois, il n'aurait alors rien à rendre.

Préfère `loop` à `while true`. Le compilateur sait que `loop` ne sort que par `break`, ce qui aide à la fois la vérification d'initialisation et le type `!`.

---

## 4. `while`

```rust
fn main() {
    let mut n = 27u64;
    let mut steps = 0;
    while n != 1 {
        n = if n % 2 == 0 { n / 2 } else { 3 * n + 1 };
        steps += 1;
    }
    println!("collatz: {steps} steps");
}
```

`while let` boucle tant qu'un motif continue de correspondre. Voir [`MATCH.md`](MATCH.md).

---

## 5. `for … in …` : uniquement des itérateurs

```rust
fn main() {
    for i in 0..3 { print!("{i} "); }        // 0 1 2   (half-open, like i < n)
    for i in 0..=3 { print!("{i} "); }       // 0 1 2 3 (inclusive)
    for i in (0..10).step_by(3) { print!("{i} "); }
    println!();

    let v = vec![10, 20, 30];
    for x in &v { print!("{x} "); }           // borrow: v still usable after
    for (i, x) in v.iter().enumerate() { print!("[{i}]={x} "); }
    println!();
    for x in v { print!("{x} "); }            // by value: v is MOVED into the loop
    println!();
}
```

| Tu écris | Parcourt | `v` ensuite |
|---|---|---|
| `for x in &v` | `&T` | toujours utilisable |
| `for x in &mut v` | `&mut T` (tu peux modifier les éléments) | toujours utilisable |
| `for x in v` | `T` (prend la propriété) | **déplacé**, disparu |

`for` utilise des itérateurs, donc il est aussi rapide que l'indexation et n'a pas de vérification de bornes dans la boucle. `for i in 0..v.len() { v[i] }` marche, mais vérifie les bornes à chaque accès et n'est pas idiomatique.

---

## 6. `break` / `continue` et étiquettes

```rust
fn main() {
    'outer: for y in 0..5 {
        for x in 0..5 {
            if x == y { continue 'outer; } // jump to the next y
            if y == 4 { break 'outer; }    // leave both loops: no goto needed
            print!("({x},{y}) ");
        }
    }
    println!();
}
```

Les étiquettes commencent par une apostrophe, comme les durées de vie. C'est une chose différente qui partage la même syntaxe.

---

## 7. Pièges

| Symptôme | Cause |
|---|---|
| `expected bool, found integer` | `if n` / `while n`. Compare explicitement |
| `borrow of moved value: v` après un `for` | Tu as bouclé avec `for x in v`. Boucle sur `&v` |
| `if` sans `else` utilisé comme valeur | `if c { 1 }` a le type `()` dans sa branche absente, donc ça ne typecheck pas |
| `mismatched types` entre les branches du `if` | Les deux branches doivent produire le même type |
