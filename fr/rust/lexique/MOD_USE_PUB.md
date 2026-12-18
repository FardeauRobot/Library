# `mod`, `use`, `pub`, `crate`, `super` : modules et visibilité

> 🇬🇧 [English version](../../../en/rust/lexique/MOD_USE_PUB.md)

> **En bref.** Une **crate** est ce que tu compiles (une bibliothèque ou un binaire). À l'intérieur, les **modules** (`mod`) forment un arbre, qui est à la fois un espace de noms et une frontière de confidentialité. Tout est **privé à son module** par défaut ; `pub` l'ouvre. `use` amène un chemin dans la portée, comme `using`. Pas de headers, pas de gardes d'inclusion, pas de prototypes.

Voir aussi : [`../notions/tooling/CARGO.md`](../notions/tooling/CARGO.md) · [`IMPL_SELF.md`](IMPL_SELF.md)

---

## 1. Pont C/C++

| C / C++98 | Rust |
|---|---|
| Paire `.hpp` + `.cpp`, `#include`, gardes d'inclusion | Un `.rs` par module. Le compilateur lit l'arbre des modules ; aucune inclusion textuelle |
| `namespace ft { ... }` | `mod ft { ... }` |
| `ft::swap(a, b)` | `ft::swap(a, b)` : le même `::` |
| `using std::cout;` | `use std::io::Write;` |
| Fonction `static` (privée au fichier) | Tout élément sans `pub` |
| `public:` / `private:` dans une classe | `pub` sur chaque champ et élément ; l'unité de confidentialité est le **module**, pas le type |
| `friend` | Inutile : tout ce qui est dans le même module voit déjà les éléments privés |
| La liste des `.cpp` d'un Makefile | `mod foo;` déclare le fichier ; Cargo trouve le reste |

---

## 2. Modules en ligne

```rust
mod geometry {
    pub struct Point { pub x: f64, pub y: f64 }   // struct AND fields public

    pub fn dist(a: &Point, b: &Point) -> f64 {
        square(a.x - b.x).add(square(a.y - b.y)).sqrt()
    }

    fn square(v: f64) -> f64 { v * v }            // private: a helper

    trait Add2 { fn add(self, o: f64) -> f64; }
    impl Add2 for f64 { fn add(self, o: f64) -> f64 { self + o } }

    pub mod shapes {
        use super::Point;                         // super = the parent module
        pub fn origin() -> Point { Point { x: 0.0, y: 0.0 } }
    }
}

use geometry::{dist, shapes::origin, Point};      // a nested import list

fn main() {
    let p = Point { x: 3.0, y: 4.0 };
    println!("{}", dist(&origin(), &p));
    // geometry::square(2.0);   ← error[E0603]: function `square` is private
}
```

---

## 3. Les modules comme fichiers

```
my_app/
├── Cargo.toml
└── src/
    ├── main.rs          ← crate root: contains `mod parser;`
    ├── parser.rs        ← module `parser`: contains `pub mod token;`
    └── parser/
        └── token.rs     ← module `parser::token`
```

```text
// src/main.rs
mod parser;                   // "compile src/parser.rs as module parser"
use parser::token::Token;

// src/parser.rs
pub mod token;                // "compile src/parser/token.rs"
```

`mod x;` est la **seule** façon pour un fichier d'entrer dans le build. Un fichier `.rs` qu'aucun `mod` ne mentionne est ignoré, l'inverse d'un joker `*.cpp` dans un Makefile.

---

## 4. Les chemins : `crate`, `self`, `super`

```text
crate::parser::token::Token    // absolute: from the crate root
self::helper()                 // relative: in this module
super::Point                   // relative: in the parent module
```

Vois-les comme `/`, `./` et `../` dans le système de fichiers.

---

## 5. Les niveaux de `pub`

| Écrit | Visible par |
|---|---|
| *(rien)* | Ce module et ses enfants |
| `pub(super)` | Le module parent |
| `pub(crate)` | Toute la crate, mais pas les utilisateurs de ta bibliothèque |
| `pub` | Tout le monde, y compris les autres crates |

Pour une struct, `pub struct` rend le **type** public, mais chaque champ reste privé tant que tu ne le marques pas `pub` lui aussi. C'est la conception « champs privés + accesseurs publics » de CPP00, imposée par le compilateur.

---

## 6. Astuces avec `use`

```rust
use std::collections::HashMap;
use std::fmt::{self, Display};      // import `fmt` itself and `fmt::Display`
use std::io::Result as IoResult;    // rename on import

fn main() {
    let mut m: HashMap<&str, i32> = HashMap::new();
    m.insert("a", 1);
    let r: IoResult<()> = Ok(());
    let _ = (fmt::Error, r);
    fn show(x: impl Display) -> String { x.to_string() }
    println!("{} {:?}", show(1), m);
}
```

Le **prélude** (`Vec`, `String`, `Option`, `Some`, `Box`, `println!`…) est importé automatiquement dans chaque module, donc tu n'écris jamais de `use` pour eux.

---

## 7. Pièges

| Symptôme | Cause |
|---|---|
| `file not found for module` | `mod foo;` mais ni `foo.rs` ni `foo/mod.rs` n'existe |
| `function is private` (E0603) | `pub` manquant, sur l'élément ou sur l'un des modules du chemin |
| `field is private` alors que la struct est `pub` | Les champs ont besoin de leur propre `pub` |
| Ton nouveau fichier `.rs` est ignoré | Aucune déclaration `mod` ne pointe dessus |
