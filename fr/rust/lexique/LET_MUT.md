# `let`, `mut`, `ref` : des liaisons immuables par défaut

> 🇬🇧 [English version](../../../en/rust/lexique/LET_MUT.md)

> **En bref.** `let` crée une *liaison* : un nom pour une valeur. Elle est **immuable sauf si tu écris `mut`**, l'inverse du C++, où tu écris `const` pour renoncer à la modification. `ref` fait qu'un motif lie par référence au lieu de déplacer. Tu en auras rarement besoin.

Voir aussi : [`../notions/fundamentals/OWNERSHIP.md`](../notions/fundamentals/OWNERSHIP.md) · [`CONST_STATIC.md`](CONST_STATIC.md) · [`MATCH.md`](MATCH.md)

---

## 1. Pont C/C++

| C++98 | Rust | Remarque |
|---|---|---|
| `const int x = 5;` | `let x = 5;` | L'immuable est le défaut |
| `int x = 5;` | `let mut x = 5;` | La modification est à activer |
| `int x;` (déchets) | `let x: i32;` puis affectation avant usage | La lire avant l'affectation ne compile pas |
| `const int N = 10;` (à la compilation) | `const N: i32 = 10;` | C'est `const`, pas `let`. Voir [`CONST_STATIC`](CONST_STATIC.md) |

---

## 2. `let` : de l'inférence de types, pas la roulette d'`auto`

```rust
fn main() {
    let a = 5;          // i32: the default integer type
    let b = 2.5;        // f64: the default float type
    let c: u8 = 255;    // annotation when you want a specific type
    let d = 10u64;      // or a literal suffix
    let (x, y) = (1, 2); // let takes a PATTERN, here a tuple
    println!("{a} {b} {c} {d} {x} {y}");
}
```

L'inférence porte sur toute la fonction, pas seulement sur la ligne (à la Hindley–Milner). Un `let v = Vec::new();` reçoit son type d'élément du premier `v.push(3u8)` plus bas.

### Toujours initialiser avant usage

```rust
fn main() {
    let x: i32;
    let cond = true;
    if cond { x = 1; } else { x = 2; }  // deferred init is fine...
    println!("{x}");                    // ...as long as every path assigns
}
```

---

## 3. `mut`

```rust,compile_fail
fn main() {
    let count = 0;
    count += 1; // error[E0384]: cannot assign twice to immutable variable `count`
}
```

```rust
fn main() {
    let mut count = 0;
    count += 1;
    println!("{count}");
}
```

`mut` appartient à la **liaison**, pas au type. Déplacer une valeur dans une liaison `mut` la rend modifiable :

```rust
fn main() {
    let v = vec![1, 2];
    let mut w = v;   // same Vec, new owner, now mutable
    w.push(3);
    println!("{w:?}");
}
```

Le même mot apparaît dans les types de références : `&mut T` est un *emprunt modifiable*. Position différente, sens apparenté. Voir [`BORROWING`](../notions/fundamentals/BORROWING.md).

---

## 4. Le masquage (shadowing) : `let` à nouveau

```rust
fn main() {
    let input = "42";
    let input: i32 = input.parse().unwrap(); // new binding, new type, same name
    let input = input * 2;
    println!("{input}");
}
```

Ce n'est **pas** une modification. Chaque `let` crée une nouvelle variable, et l'ancienne est masquée. C'est idiomatique pour « la même chose, à l'étape suivante du traitement », et ça t'évite des noms comme `input_str` / `input_num`. Le C++98 ne permet ça que dans une portée intérieure.

---

## 5. `ref` : lier par référence dans un motif

Normalement, les motifs *déplacent* la valeur filtrée dans la nouvelle liaison. `ref` l'emprunte à la place :

```rust
fn main() {
    let name = Some(String::from("Ferris"));
    match name {
        Some(ref n) => println!("hi {n}"), // n: &String, name is NOT moved
        None => {}
    }
    println!("{name:?}"); // still usable
}
```

Depuis l'édition 2018, l'**ergonomie du match** le fait pour toi quand tu filtres une référence, et c'est la forme que tu verras dans le code moderne :

```rust
fn main() {
    let name = Some(String::from("Ferris"));
    if let Some(n) = &name {      // matching on &Option<String> → n: &String
        println!("hi {n}");
    }
    println!("{name:?}");
}
```

> `ref` est à gauche du `=`, dans le motif. `&` est à droite, dans l'expression. `let ref x = y;` et `let x = &y;` font la même chose.

---

## 6. Pièges

| Erreur | Signification | Correction |
|---|---|---|
| `E0384` cannot assign twice to immutable variable | `mut` oublié | Ajoute `mut`, ou utilise le masquage si tu crées vraiment une nouvelle valeur |
| `E0381` used binding isn't initialized | Un chemin ne l'affecte pas | Affecte-la dans chaque branche |
| warning: variable does not need to be mutable | Un `mut` jamais utilisé | Retire-le. La version Rust de `-Wunused` |
| `unused variable: x` | Le `-Wunused` de Rust | Préfixe par `_x` si c'est voulu |
