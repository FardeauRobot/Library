# 🔢 Les types : scalaires, chaînes, tableaux et slices

> 🇬🇧 [English version](../../../../en/rust/notions/fundamentals/TYPES.md)

> **En bref.** Chaque type entier indique sa largeur exacte (`i32`, `u8`, `usize`…) ; il n'y a pas d'`int` ou de `long` dépendant de la plateforme. Le débordement **panique en build debug** et boucle en release. Le texte est toujours en UTF-8 et existe sous deux formes : `String` (possédé, extensible, sur le tas) et `&str` (une vue empruntée). Les tableaux `[T; N]` ont une taille fixe ; les slices `&[T]` sont des vues munies d'une longueur.

Voir aussi : [`../../lexique/TYPE_AS.md`](../../lexique/TYPE_AS.md) · [`../../lexique/BOOL.md`](../../lexique/BOOL.md) · [`BORROWING.md`](BORROWING.md) · Côté C++ : [`STRING.md`](../../../cpp/notions/fundamentals/STRING.md)

---

## 1. Les scalaires

| Rust | Équivalent C | Remarque |
|---|---|---|
| `i8` `i16` `i32` `i64` `i128` | `int8_t` … `int64_t` | `i32` est le type par défaut des littéraux entiers |
| `u8` `u16` `u32` `u64` `u128` | `uint8_t` … | `u8` est un octet, **pas** un caractère |
| `isize` / `usize` | `ssize_t` / `size_t` | Taille d'un pointeur. **Les indices et longueurs sont toujours des `usize`** |
| `f32` / `f64` | `float` / `double` | `f64` est le type par défaut des littéraux flottants |
| `bool` | `bool` | Voir [`BOOL`](../../lexique/BOOL.md) |
| `char` | *(aucun)* | **4 octets**, une valeur scalaire Unicode. `'é'` et `'🦀'` sont chacun un seul `char` |
| `()` | `void` | Le type unité : une vraie valeur de taille 0 |

```rust
fn main() {
    let big = 1_000_000u64;           // _ separators, type suffix
    let hex = 0xff;
    let bin = 0b1010;
    let byte = b'A';                  // u8 = 65
    let crab = '🦀';
    println!("{big} {hex} {bin} {byte} {crab} {}", std::mem::size_of::<char>());
    println!("{} {}", i32::MAX, u8::MIN);
}
```

---

## 2. Le débordement d'entiers : jamais un UB silencieux

En C, le débordement signé est un UB. En Rust, il est toujours défini, et tu choisis ce qui se passe :

```rust
fn main() {
    let x: u8 = 250;
    println!("{:?}", x.checked_add(10));    // None: detect it
    println!("{}", x.wrapping_add(10));     // 4: modular arithmetic, on purpose
    println!("{}", x.saturating_add(10));   // 255: clamp
    println!("{:?}", x.overflowing_add(10));// (4, true): the value plus a flag
    // let y = x + 10;   // debug build: panic "attempt to add with overflow"
    //                   // release build: wraps to 4
}
```

---

## 3. Les chaînes : `String` vs `&str`

```
 let s: String = String::from("héllo");

   stack (String)            heap (UTF-8 bytes)
 ┌──────────┐              ┌──┬──┬──┬──┬──┬──┐
 │ ptr ─────┼─────────────►│h │é    │l │l │o │   6 bytes, 5 chars
 │ len  6   │              └──┴──┴──┴──┴──┴──┘
 │ cap  6   │                    ▲
 └──────────┘                    │
 let w: &str = &s[3..];  ────────┘   &str = (ptr, len): a borrowed view
```

| | `String` | `&str` |
|---|---|---|
| Analogue C++ | `std::string` | `const char *` + longueur (`string_view` du C++17) |
| Possède sa mémoire ? | Oui, sur le tas | Non, c'est un emprunt |
| Extensible ? | Oui (`push_str`) | Non |
| Littéraux | — | `"abc"` est un `&'static str` |
| En paramètre | Rarement | ✅ Prends `&str` ; un `&String` se convertit automatiquement |

```rust
fn greet(name: &str) -> String {          // borrow in, owned out
    format!("hello, {name}")              // format! = sprintf, returns a String
}

fn main() {
    let mut s = String::from("rust");
    s.push_str("acean");
    s.push('!');
    let lit: &str = "ferris";
    println!("{} / {}", greet(&s), greet(lit));
    println!("{} bytes, {} chars", "héllo".len(), "héllo".chars().count()); // 6 bytes, 5 chars
    let owned: String = lit.to_string();  // &str → String (allocates)
    let view: &str = &owned;              // String → &str (free)
    println!("{view}");
}
```

### Pas d'indexation avec `s[i]`

```rust,compile_fail
fn main() {
    let s = String::from("héllo");
    let c = s[1];   // error[E0277]: the type `str` cannot be indexed by `{integer}`
}
```

Les caractères UTF-8 prennent de 1 à 4 octets, donc « le i-ème caractère » n'est pas une opération en O(1), et Rust ne fait pas semblant. Utilise `s.chars().nth(i)`, `s.as_bytes()[i]` pour les octets, ou une plage d'octets `&s[0..1]` (qui panique si elle coupe un caractère en deux).

---

## 4. Tableaux, `Vec`, slices

```rust
fn main() {
    let arr: [i32; 4] = [1, 2, 3, 4];     // fixed size, on the stack: like int arr[4]
    let zeros = [0u8; 16];                // 16 zero bytes
    let mut v: Vec<i32> = Vec::new();     // growable, on the heap: like std::vector
    v.push(10);
    v.extend([20, 30]);
    let v2 = vec![1, 2, 3];               // the vec! macro

    let slice: &[i32] = &arr[1..3];       // a view: [2, 3]
    println!("{arr:?} {} {v:?} {v2:?} {slice:?}", zeros.len());
    println!("{:?} {:?}", v.get(99), v.first()); // None, Some(10): no crash
    // v[99];                             // panics: index out of bounds (never a silent overrun)
}
```

| | `[T; N]` | `Vec<T>` | `&[T]` |
|---|---|---|---|
| Taille | Fixée à la compilation | Grandit à l'exécution | Celle de ce qu'elle emprunte |
| Où | En ligne (pile ou dans une struct) | En-tête sur la pile, données sur le tas | Pointeur + longueur |
| C / C++ | `T arr[N]` | `std::vector<T>` | `(T *, size_t)` |

**Vérification des bornes :** `v[i]` vérifie l'indice et **panique** s'il est hors limites. Tu obtiens un plantage propre avec un message au lieu d'un débordement silencieux du tas. Les itérateurs (`for x in &v`) n'ont pas besoin de cette vérification : boucle de cette façon.

---

## 5. Les tuples

```rust
fn min_max(v: &[i32]) -> (i32, i32) {
    let mut lo = v[0];
    let mut hi = v[0];
    for &x in v { lo = lo.min(x); hi = hi.max(x); }
    (lo, hi)                              // several return values, no out-pointers
}

fn main() {
    let (lo, hi) = min_max(&[3, 9, 1]);
    let t = (1, "two", 3.0);
    println!("{lo} {hi} {} {}", t.1, t.2);
}
```

Ça remplace le `void min_max(int *v, int *lo, int *hi)` du C et ses pointeurs de sortie.
