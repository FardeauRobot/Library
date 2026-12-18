# `struct` : des données, sans classe autour

> 🇬🇧 [English version](../../../en/rust/lexique/STRUCT.md)

> **En bref.** Une `struct` n'est que des données : des champs nommés, sans constructeurs, destructeurs, héritage ni spécificateurs d'accès au-delà de `pub`. Le comportement va dans des blocs `impl` séparés, et la « forme canonique » se choisit élément par élément avec `#[derive(...)]`.

Voir aussi : [`IMPL_SELF.md`](IMPL_SELF.md) · [`ENUM.md`](ENUM.md) · [`../notions/fundamentals/OWNERSHIP.md`](../notions/fundamentals/OWNERSHIP.md)

---

## 1. Pont C/C++

| `class` C++98 | Rust |
|---|---|
| Champs + méthodes ensemble | `struct { champs }` + `impl { méthodes }`, séparés |
| Constructeur `Point(int x, int y)` | Pas de constructeurs. Par convention, une fonction associée `Point::new(x, y)` |
| Constructeur par défaut | `#[derive(Default)]` → `Point::default()` |
| Constructeur de copie + `operator=` | `#[derive(Clone)]` → `.clone()` explicite ; `Copy` si la copie bit à bit convient |
| Destructeur | `impl Drop for Point` (seulement si tu en as vraiment besoin) |
| `private:` par défaut dans une `class` | Les champs sont privés **au module** par défaut ; `pub` pour les exposer |
| Héritage | Aucun. Utilise la composition + les traits |

**La forme canonique en une ligne :** `#[derive(Debug, Clone, Default, PartialEq)]` demande au compilateur l'affichage, la copie profonde, la construction par défaut et `==`, tous corrects par construction. Tu n'écris pas de `Drop` pour la mémoire, car les champs qui possèdent des données sur le tas se libèrent eux-mêmes.

---

## 2. Trois variantes

```rust
#[derive(Debug, Clone, Copy, PartialEq, Default)]
struct Point { x: i32, y: i32 }            // named fields

#[derive(Debug)]
struct Meters(f64);                         // tuple struct: a "newtype" wrapper

#[derive(Debug)]
struct Marker;                              // unit struct: zero bytes

fn main() {
    let p = Point { x: 1, y: 2 };
    let x = 5;
    let q = Point { x, ..p };               // field shorthand + "rest from p"
    let o = Point::default();               // (0, 0)
    let Point { x: px, y: py } = q;         // destructure
    let d = Meters(3.5);
    println!("{p:?} {q:?} {o:?} {px} {py} {} {:?}", d.0, Marker);
    println!("{}", p == Point { x: 1, y: 2 });
    println!("{}", std::mem::size_of::<Marker>()); // 0: a ZST
}
```

Les **newtypes** (`struct Meters(f64)`) sont un moyen à coût nul d'éviter de mélanger les unités. `Meters` et `Seconds` sont des types différents même si les deux sont un `f64` en dessous. En C++98, il te faudrait toute une classe pour ça.

---

## 3. Les constructeurs ne sont que des fonctions

```rust
#[derive(Debug)]
pub struct Account {
    owner: String,   // private: only this module can touch it
    balance: i64,
}

impl Account {
    pub fn new(owner: &str) -> Self {
        Account { owner: owner.to_string(), balance: 0 }
    }
    pub fn balance(&self) -> i64 { self.balance }   // a getter
}

fn main() {
    let a = Account::new("ferris");
    println!("{a:?} {}", a.balance());
}
```

Un littéral de struct exige **tous les champs**, et hors du module tu ne peux pas nommer les champs privés. Donc la seule façon de construire un `Account` depuis l'extérieur passe par `new`, et c'est ainsi qu'on impose des invariants. Même rôle qu'un constructeur privé plus une fabrique.

---

## 4. `Drop` : le destructeur

```rust
struct Noisy(&'static str);

impl Drop for Noisy {
    fn drop(&mut self) { println!("drop {}", self.0); }
}

fn main() {
    let _a = Noisy("a");
    {
        let _b = Noisy("b");
    }                        // prints "drop b"
    let _c = Noisy("c");
}                            // prints "drop c", then "drop a": reverse order, like C++
```

Tu écris `Drop` pour les ressources **autres que la mémoire** : descripteurs de fichiers, verrous, sockets. Un champ `String` ou `Vec` se libère tout seul. Tu ne peux pas appeler `x.drop()` directement ; utilise `drop(x)`, qui déplace la valeur dedans et y met fin.

---

## 5. Disposition en mémoire

Rust **peut réordonner les champs** pour réduire le bourrage. Si tu as besoin de la disposition du C (pour la FFI), utilise `#[repr(C)]` :

```rust
#[repr(C)]
struct Header { tag: u8, len: u32, flag: u8 }   // C order, C padding → 12 bytes

struct Packed { tag: u8, len: u32, flag: u8 }   // Rust may reorder → 8 bytes

fn main() {
    println!("{} {}", std::mem::size_of::<Header>(), std::mem::size_of::<Packed>());
}
```

---

## 6. Pièges

| Symptôme | Cause |
|---|---|
| `missing field` dans un littéral de struct | Tous les champs sont requis. Utilise `..Default::default()` |
| `field is private` | Privé est le défaut hors du module. Ajoute `pub`, ou un constructeur |
| `` `Point` doesn't implement `Debug` `` | Ajoute `#[derive(Debug)]` pour utiliser `{:?}` |
| `use of moved value` après `let b = a;` | La struct n'est pas `Copy`. Dérive `Clone, Copy` si tous les champs sont `Copy`, ou appelle `.clone()` |
