# `enum` : unions étiquetées, et la fin de NULL

> 🇬🇧 [English version](../../../en/rust/lexique/ENUM.md)

> **En bref.** Un `enum` Rust est un `enum` C dont les variantes peuvent **porter des données**. C'est une union étiquetée, et le compilateur vérifie l'étiquette pour toi. `Option<T>` et `Result<T, E>` sont de simples enums de la bibliothèque standard, et à eux deux ils remplacent à la fois `NULL` et les exceptions.

Voir aussi : [`MATCH.md`](MATCH.md) · [`STRUCT.md`](STRUCT.md) · [`../notions/errors/ERROR_HANDLING.md`](../notions/errors/ERROR_HANDLING.md)

---

## 1. Pont C/C++

La façon C de dire « c'est soit un cercle, soit un rectangle » :

```c
enum kind { CIRCLE, RECT };
struct shape {
    enum kind kind;                     // the tag, which YOU must keep in sync
    union { double r; struct { double w, h; } rect; } u;
};
// read s.u.r while kind == RECT → garbage, no error
```

La façon Rust :

```rust
enum Shape {
    Circle(f64),
    Rect { w: f64, h: f64 },
}

fn area(s: &Shape) -> f64 {
    match s {                         // you can't reach the data without checking the tag
        Shape::Circle(r) => 3.14159 * r * r,
        Shape::Rect { w, h } => w * h,
    }
}

fn main() {
    println!("{}", area(&Shape::Rect { w: 2.0, h: 3.0 }));
}
```

| C / C++98 | Rust |
|---|---|
| `enum` = des entiers nommés, convertis en `int` en silence | Un type à part ; `as i32` seulement pour les enums sans champs |
| Étiquette + `union`, synchronisées à la main | Un seul type ; le compilateur garde l'étiquette et tu *dois* la vérifier |
| `NULL` | `Option<T>` : `Some(v)` ou `None` |
| Exceptions ou code d'erreur | `Result<T, E>` : `Ok(v)` ou `Err(e)` |
| Une hiérarchie de classes pour un ensemble fermé de cas | Généralement un `enum` + `match` |

---

## 2. Trois sortes de variantes, toutes dans un même enum

```rust
#[derive(Debug)]
enum Message {
    Quit,                       // unit
    Move { x: i32, y: i32 },    // struct-like
    Write(String),              // tuple-like
}

impl Message {                  // enums get impl blocks too
    fn is_quit(&self) -> bool { matches!(self, Message::Quit) }
}

fn main() {
    let msgs = vec![Message::Write("hi".into()), Message::Move { x: 1, y: 2 }, Message::Quit];
    for m in &msgs {
        println!("{m:?} quit? {}", m.is_quit());
    }
}
```

Les enums à la C marchent toujours, et peuvent avoir des valeurs explicites :

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum Level { Debug = 0, Info = 1, Warning = 2, Error = 3 }  // Harl, CPP01

fn main() {
    let l = Level::Warning;
    println!("{:?} = {}", l, l as i32);
}
```

---

## 3. `Option<T>` : la correction à un milliard de dollars

Tony Hoare a appelé la référence nulle son « erreur à un milliard de dollars ». Rust n'en a pas. Une valeur qui peut manquer a le type `Option<T>` :

```rust
fn find(v: &[i32], target: i32) -> Option<usize> {
    for (i, x) in v.iter().enumerate() {
        if *x == target { return Some(i); }
    }
    None
}

fn main() {
    let v = [4, 8, 15];
    match find(&v, 8) {
        Some(i) => println!("found at {i}"),
        None => println!("absent"),
    }
    let i = find(&v, 99).unwrap_or(usize::MAX); // provide a default
    println!("{i}");
}
```

`Option<usize>` et `usize` sont des **types différents**. Tu ne peux pas faire d'arithmétique sur un `Option` sans l'avoir déballé, donc « j'ai oublié de vérifier NULL » ne compile pas.

---

## 4. Sous le capot

```
 Shape::Rect { w, h }        size = tag + largest variant (+ padding)
 ┌──────┬─────────┬─────────┐
 │ tag  │    w    │    h    │   8 + 8 + 8 = 24 bytes
 └──────┴─────────┴─────────┘
```

**Optimisation de niche :** quand un type a des motifs de bits impossibles, Rust y range l'étiquette. Une référence ne peut jamais être nulle, donc `Option<&T>` fait **exactement la taille d'un pointeur** et `None` est stocké comme `0`. C'est le pointeur nul du C, sauf que le système de types t'oblige à le vérifier.

```rust
fn main() {
    use std::mem::size_of;
    println!("{} {}", size_of::<&u8>(), size_of::<Option<&u8>>());       // 8 8
    println!("{} {}", size_of::<Box<u8>>(), size_of::<Option<Box<u8>>>()); // 8 8
}
```

---

## 5. Pièges

| Symptôme | Cause |
|---|---|
| `non-exhaustive patterns` | Il manque une variante à un `match`. C'est la fonctionnalité qui marche |
| `expected i32, found Option<i32>` | Déballe-le : `match`, `if let`, `?`, `unwrap_or` |
| Écrire `Shape::Circle` encore et encore | `use Shape::*;` dans la fonction, ou `Self::Circle` dans l'`impl` |
| Appeler `.unwrap()` partout | Tu as ramené NULL sous forme de plantage. Voir [`ERROR_HANDLING`](../notions/errors/ERROR_HANDLING.md) |
