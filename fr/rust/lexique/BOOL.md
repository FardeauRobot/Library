# `true`, `false` : un vrai booléen

> 🇬🇧 [English version](../../../en/rust/lexique/BOOL.md)

> **En bref.** `bool` est un type à part entière, d'un octet, avec exactement deux valeurs. Ce n'est **pas** un entier : pas de `if (n)`, pas de `while (ptr)`, pas d'arithmétique `bool` + `int`. Les conversions sont à sens unique et explicites : `b as i32` marche, `n as bool` non.

Voir aussi : [`CONTROL_FLOW.md`](CONTROL_FLOW.md) · [`TYPE_AS.md`](TYPE_AS.md)

---

## 1. Pont C/C++

| C / C++98 | Rust |
|---|---|
| C : `int`, toute valeur non nulle est vraie | `bool` : seulement `true` / `false` |
| `if (count)` | `if count != 0` |
| `if (!ptr)` | `if opt.is_none()` (il n'y a pas de null) |
| `bool b = 42;` → true | ❌ `let b: bool = 42;` ne compile pas |
| `int n = true;` → 1 | `let n = true as i32;` → 1 |
| `int n = (bool)x;` | `let b = x != 0;` |

---

## 2. Opérateurs

```rust
fn main() {
    let a = true;
    let b = false;
    println!("{} {} {}", a && b, a || b, !a);     // short-circuit, like C
    println!("{} {} {}", a & b, a | b, a ^ b);    // non-short-circuit, and XOR
    println!("{}", 3 > 2 && "a" < "b");
    println!("{}", a as u8 + b as u8);             // 1: explicit casts
    let flag: bool = "true".parse().unwrap();      // from a string
    println!("{flag} {}", flag.then_some(7).unwrap_or(0));
}
```

`!` est le NON logique pour les `bool` **et** le NON bit à bit pour les entiers (le `~` du C). Rust n'a pas d'opérateur `~`.

---

## 3. Méthodes utiles

```rust
fn main() {
    let adult = 20 >= 18;
    let label = adult.then(|| "adult");   // Option<&str>: Some if true
    println!("{label:?}");
    let b = true;
    println!("{}", std::mem::size_of::<bool>()); // 1
    println!("{}", u8::from(b));                 // lossless conversion to an int
}
```

---

## 4. Sous le capot

`bool` fait un octet et doit contenir **exactement** `0x00` ou `0x01`. Tout autre motif de bits est un UB, qu'on ne peut produire qu'avec `unsafe`. Le compilateur utilise les 254 autres valeurs comme **niche**, donc `Option<bool>` tient toujours sur un seul octet. Voir [`ENUM`](ENUM.md) §4.
