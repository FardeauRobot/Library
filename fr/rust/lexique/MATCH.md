# `match`, `if let`, `while let`, `let … else` : le filtrage par motifs

> 🇬🇧 [English version](../../../en/rust/lexique/MATCH.md)

> **En bref.** `match`, c'est `switch` bien fait : il marche sur **n'importe quel** type, il **déstructure** ce qu'il filtre, c'est une **expression**, il n'a **pas de chute** (fall-through) et il doit être **exhaustif**. Oublie un cas et ça ne compile pas. `if let`, `while let` et `let … else` sont les raccourcis à un seul motif.

Voir aussi : [`ENUM.md`](ENUM.md) · [`LET_MUT.md`](LET_MUT.md) · [`../notions/errors/ERROR_HANDLING.md`](../notions/errors/ERROR_HANDLING.md)

---

## 1. Pont C/C++

| `switch` en C++98 | `match` en Rust |
|---|---|
| Entiers et enums seulement | N'importe quel type : tuples, structs, chaînes, plages, références… |
| Chute sans `break` | Ne chute jamais. Utilise `a \| b` pour partager une branche |
| `default:` facultatif ; un cas manquant passe en silence (ou avertissement `-Wswitch`) | Doit être exhaustif ; `_` attrape tout le reste |
| Une instruction | Une expression : `let x = match …` |
| `case 1: case 2: case 3:` | `1..=3 =>` |

Le flag `-Wswitch` des Makefiles de ce dépôt te donne une version affaiblie de la vérification d'exhaustivité de Rust. En Rust, elle est toujours active, et c'est une erreur.

---

## 2. Les formes d'un motif

```rust
#[derive(Debug)]
enum Shape { Circle { r: f64 }, Rect { w: f64, h: f64 }, Dot }

fn describe(n: i32) -> &'static str {
    match n {
        0 => "zero",
        1 | 2 => "small",                 // or
        3..=9 => "digit",                 // inclusive range
        x if x < 0 => "negative",         // guard: an extra `if` condition
        _ => "big",                       // catch-all
    }
}

fn area(s: &Shape) -> f64 {
    match s {
        Shape::Circle { r } => 3.14159 * r * r,       // destructure a struct-like variant
        Shape::Rect { w, h } if w == h => w * w,      // guard on the destructured fields
        Shape::Rect { w, h } => w * h,
        Shape::Dot => 0.0,
    }
}

fn main() {
    println!("{} {} {}", describe(2), describe(-4), describe(77));
    let shapes = [Shape::Circle { r: 1.0 }, Shape::Rect { w: 2.0, h: 3.0 }, Shape::Dot];
    for s in &shapes { println!("{s:?} → {}", area(s)); }

    let pair = (3, -3);
    match pair {
        (0, y) => println!("on the y axis at {y}"),
        (x, y) if x + y == 0 => println!("on the anti-diagonal"),
        (x, _) => println!("x = {x}, y ignored"),
    }

    let point = (1, 2, 3);
    let (a, .., c) = point;                // `..` skips the rest
    let n @ 1..=5 = a else { return };     // `@` binds and tests at once
    println!("{a} {c} {n}");
}
```

| Motif | Correspond à |
|---|---|
| `42`, `'c'`, `"text"` | Un littéral |
| `x` | N'importe quoi, et le lie à `x` |
| `_` | N'importe quoi, sans rien lier |
| `a \| b` | L'un ou l'autre |
| `1..=5` | Une plage inclusive |
| `(a, b)`, `[first, .., last]` | Un tuple ou une slice |
| `Point { x, y: 0 }` | Une struct avec `y == 0`, en liant `x` |
| `Some(v)`, `Err(e)` | Une variante d'enum |
| `n @ 1..=5` | Lie `n` et vérifie aussi la plage |
| `x if cond` | Un motif plus une garde |

---

## 3. L'exhaustivité

```rust,compile_fail
enum Dir { N, S, E, W }
fn turn(d: Dir) -> i32 {
    match d {  // error[E0004]: non-exhaustive patterns: `Dir::W` not covered
        Dir::N => 0,
        Dir::S => 180,
        Dir::E => 90,
    }
}
fn main() { turn(Dir::N); }
```

C'est pour ça qu'ajouter une variante à un enum est sans danger en Rust. Chaque `match` qui a oublié de la traiter devient une erreur de compilation visible, pas un `default:` silencieux.

> Astuce : ne dégaine pas `_` par réflexe sur tes propres enums. Lister toutes les variantes, c'est ce qui permet au compilateur de te prévenir quand tu en ajoutes une.

---

## 4. Les raccourcis à un seul motif

```rust
fn parse(s: &str) -> Option<i32> { s.parse().ok() }

fn first_even(v: &[i32]) -> Option<i32> {
    let Some(&x) = v.iter().find(|x| **x % 2 == 0) else {
        return None;              // let-else: must diverge (return/break/panic)
    };
    Some(x * 10)
}

fn main() {
    if let Some(n) = parse("42") {          // match one pattern, ignore the rest
        println!("got {n}");
    } else {
        println!("not a number");
    }

    let mut stack = vec![1, 2, 3];
    while let Some(top) = stack.pop() {     // loop while the pattern matches
        print!("{top} ");
    }
    println!();

    println!("{:?}", first_even(&[1, 3, 4, 5]));

    let is_small = matches!(parse("3"), Some(0..=9)); // a bool test
    println!("{is_small}");
}
```

| Tu veux | Utilise |
|---|---|
| Traiter tous les cas | `match` |
| Traiter un cas et ignorer le reste | `if let` |
| Boucler jusqu'à ce que le motif ne corresponde plus | `while let` |
| Déballer ou abandonner, sans indentation supplémentaire pour le chemin heureux | `let MOTIF = expr else { return … };` |
| Juste un `bool` | `matches!(expr, MOTIF)` |

---

## 5. Sous le capot

Un `match` sur des entiers ou sur l'étiquette d'un enum compile généralement en **table de sauts** ou en recherche dichotomique, comme un `switch` dense en C. La déstructuration ne coûte rien : elle lit des champs à des décalages connus. La vérification d'exhaustivité n'a lieu qu'à la compilation et n'existe pas à l'exécution.
