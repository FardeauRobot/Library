# 🪄 Macros: `macro_rules!`, and Why `println!` Has a `!`

> **TL;DR.** A Rust macro runs at **compile time** and works on **syntax trees**, not text. `macro_rules!` matches the call against patterns (`$x:expr`, `$name:ident`, repetitions `$(…),*`) and expands into code that is **hygienic**: no stray parentheses bug, no clash with the caller's variables. The `!` tells you "this is a macro". `println!` is one because it checks the format string against its arguments at compile time and takes any number of them.

Related: [`../traits/TRAITS_GENERICS.md`](../traits/TRAITS_GENERICS.md) (`#[derive]` is a macro too) · [`../../lexique/RESERVED.md`](../../lexique/RESERVED.md) · [`../../lexique/FN.md`](../../lexique/FN.md)

---

## 1. The problem, in C you already know

```c
#define SQUARE(x) x * x
SQUARE(1 + 2)          // → 1 + 2 * 1 + 2 = 5, not 9
#define MAX(a, b) ((a) > (b) ? (a) : (b))
MAX(i++, j)            // i incremented twice
int tmp = 1; SWAP(a, b) // if SWAP uses a variable named tmp internally… collision
```

The preprocessor pastes **text**. Rust macros paste **parsed expressions**, so `$x` stays one unit, and the identifiers a macro introduces live in their own scope (hygiene).

---

## 2. Anatomy

```rust
macro_rules! square {
    ($x:expr) => {{          // pattern => expansion; {{ }} makes the expansion a block expression
        let v = $x;          // evaluate ONCE (fixes MAX(i++, j))
        v * v
    }};
}
let n = square!(1 + 2);      // 9
```

| Fragment | Matches | Example |
|---|---|---|
| `$e:expr` | an expression | `1 + 2`, `f(x)` |
| `$i:ident` | an identifier | `my_var`, `Point` |
| `$t:ty` | a type | `Vec<i32>` |
| `$t:tt` | one token tree | anything, for advanced tricks |
| `$p:pat`, `$l:literal`, `$b:block` | pattern, literal, block | |

---

## 3. Several arms, repetition, recursion

```rust
macro_rules! max {
    ($x:expr) => { $x };                                  // base case
    ($x:expr, $($rest:expr),+) => {{                      // $( … ),+ : one or more, comma-separated
        let a = $x; let b = max!($($rest),+);
        if a > b { a } else { b }
    }};
}

macro_rules! hashmap {
    ($($k:expr => $v:expr),* $(,)?) => {{                 // $(,)? : optional trailing comma
        let mut m = ::std::collections::HashMap::new();
        $( m.insert($k, $v); )*                           // repeat once per matched pair
        m
    }};
}
```

Arms are tried **in order**, and the first match wins. `*` means zero or more, `+` one or more, `?` zero or one.

---

## 4. Using and exporting

- Defined in a file, a macro is usable **below** its definition in the same crate.
- `#[macro_export]` puts it at the crate root: `my_crate::max!`. Inside the macro, refer to your own crate as `$crate::…`.
- Debugging: `cargo expand` (an external tool) shows the expansion. Errors point inside the macro.

---

## 5. The other kind: procedural macros

`#[derive(Debug, Clone)]`, `#[test]` and the attributes of frameworks like `serde` are **procedural macros**: Rust functions that take a token stream and return one, compiled in their own crate. You'll **use** them constantly and write them rarely.

---

## 6. When to write one

| Use a… | When |
|---|---|
| function | almost always |
| generic + trait | same logic over several types |
| `macro_rules!` | variadic arguments, generating items (structs, impls) from a template, small DSLs, or when you need the code *itself* (`assert_eq!` shows the expression) |

> 🎤 **Defense line:** "`#define` substitutes text. `macro_rules!` substitutes syntax trees, hygienically. `println!` is a macro because it takes any number of arguments and checks the format string at compile time."

➡️ Practice: `LEARN_RUST/modules/m11_macros`.
