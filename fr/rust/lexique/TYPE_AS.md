# `type`, `as` : alias et conversions explicites

> 🇬🇧 [English version](../../../en/rust/lexique/TYPE_AS.md)

> **En bref.** `type Nom = Existant;` crée un **alias**, comme `typedef`, pas un nouveau type. `x as T` est le seul cast intégré de Rust, et il marche sur les primitifs et les pointeurs bruts. Il n'y a **aucune conversion numérique implicite**, donc `as` apparaît là où le C aurait converti en silence.

Voir aussi : [`../notions/fundamentals/TYPES.md`](../notions/fundamentals/TYPES.md) · [`STRUCT.md`](STRUCT.md) (newtypes)

---

## 1. `type` : un alias, comme `typedef`

```rust
type Kilometers = u32;                      // an alias: interchangeable with u32
type Grid = Vec<Vec<char>>;
type Res<T> = Result<T, String>;            // aliases can be generic

fn parse(s: &str) -> Res<u32> {
    s.parse().map_err(|e| format!("{e}"))
}

fn main() {
    let d: Kilometers = 5;
    let x: u32 = d + 1;                     // no error: it's the same type
    let g: Grid = vec![vec!['.'; 3]; 2];
    println!("{x} {:?} {}", parse("12"), g.len());
}
```

| C / C++98 | Rust |
|---|---|
| `typedef unsigned int km;` | `type Km = u32;` |
| `typedef struct s_node t_node;` (le style C de 42) | Inutile : `struct Node` est déjà un nom |
| Un type *distinct* | Un **newtype** : `struct Km(u32);`. Voir [`STRUCT`](STRUCT.md) |

`type` apparaît aussi **dans les traits** comme *type associé* : `type Item;` dans `Iterator`. Voir [`TRAITS_GENERICS`](../notions/traits/TRAITS_GENERICS.md).

---

## 2. Aucune conversion implicite

```rust,compile_fail
fn main() {
    let a: i32 = 5;
    let b: i64 = a;          // error[E0308]: expected `i64`, found `i32`
    let c: f64 = a * 1.5;    // error: cannot multiply `i32` by `{float}`
}
```

Le C élargirait `a` en silence et promouvrait en `double`. Rust t'oblige à choisir, parce que certaines de ces conversions perdent de l'information.

---

## 3. `as` : l'unique opérateur de cast

```rust
fn main() {
    let a: i32 = 300;
    println!("{}", a as i64);        // 300: widening, lossless
    println!("{}", a as u8);         // 44: TRUNCATION (300 mod 256), no warning
    println!("{}", -1i32 as u32);    // 4294967295: two's-complement reinterpretation
    println!("{}", 3.99f64 as i32);  // 3: truncates toward zero
    println!("{}", 1e20f64 as i32);  // 2147483647: SATURATES (in C this is UB!)
    println!("{}", f64::NAN as i32); // 0
    println!("{}", 'A' as u8);       // 65
    println!("{}", 97u8 as char);    // 'a' (only u8 → char is allowed)
    println!("{}", true as i32);     // 1
}
```

| `as` en Rust | Le cast C++98 le plus proche |
|---|---|
| Numérique ↔ numérique | `static_cast`, mais flottant → entier **sature** au lieu d'être un UB |
| Pointeur brut ↔ pointeur brut | `reinterpret_cast` |
| Pointeur ↔ entier (`p as usize`) | `reinterpret_cast<uintptr_t>` |
| Retirer `const` | `ptr as *mut T`, l'équivalent de `const_cast` (pointeurs bruts seulement) |
| `dynamic_cast` | Aucun. Utilise `enum` + `match`, ou `Any::downcast_ref` |

---

## 4. Préfère les conversions vérifiées

`as` peut tronquer en silence. Pour les conversions qui peuvent échouer, utilise les traits de conversion :

```rust
fn main() {
    let big: i64 = 300;
    let small: Result<u8, _> = u8::try_from(big);   // Err: it doesn't fit
    let fine: i64 = i64::from(42i32);               // From: only lossless conversions exist
    let also: i64 = 42i32.into();                   // the same, through Into
    println!("{small:?} {fine} {also}");
}
```

| Tu veux | Utilise |
|---|---|
| Un élargissement sans perte | `From` / `.into()` |
| Une conversion qui peut ne pas tenir | `TryFrom` / `.try_into()` → `Result` |
| Une troncature ou un bouclage voulus | `as`, avec un commentaire qui le dit |

Lien avec le `ScalarConverter` de CPP06 : en C++, tu vérifies la plage à la main avant le `static_cast`. En Rust, `try_from` fait cette vérification pour toi.
