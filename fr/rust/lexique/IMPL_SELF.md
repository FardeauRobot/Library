# `impl`, `self`, `Self` : des méthodes sans classes

> 🇬🇧 [English version](../../../en/rust/lexique/IMPL_SELF.md)

> **En bref.** `impl Type { ... }` attache des fonctions à un type. Une fonction dont le premier paramètre est `self` est une **méthode** (`x.f()`). Une fonction sans `self` est une **fonction associée** (`Type::f()`), l'équivalent Rust d'un membre `static`. `Self` (S majuscule) est un raccourci pour « le type auquel s'applique cet `impl` ».

Voir aussi : [`STRUCT.md`](STRUCT.md) · [`TRAIT_DYN.md`](TRAIT_DYN.md) · [`../notions/fundamentals/BORROWING.md`](../notions/fundamentals/BORROWING.md)

---

## 1. Pont C/C++

| C++98 | Rust | Ce que la méthode peut faire |
|---|---|---|
| `int get() const;` | `fn get(&self) -> i32` | Lire les champs |
| `void set(int v);` | `fn set(&mut self, v: i32)` | Modifier les champs |
| *(pas d'équivalent)* | `fn into_name(self) -> String` | **Prendre la propriété.** L'objet est consommé et inutilisable ensuite |
| `static Foo create();` | `fn new() -> Self` | Pas de receveur : `Foo::new()` |
| `this->x` | `self.x`. Il n'y a pas de `self` implicite, tu l'écris toujours |

Le paramètre `self` **est** `this`, écrit explicitement, et son type dit ce dont la méthode a besoin :

```
  self       → I take the object (a move). The caller loses it.
  &self      → I read it.        ≈ a const member function
  &mut self  → I modify it.      ≈ a non-const member function
```

---

## 2. Exemple

```rust
#[derive(Debug)]
struct Counter { name: String, n: u32 }

impl Counter {
    pub fn new(name: &str) -> Self {         // Self == Counter
        Self { name: name.to_string(), n: 0 }
    }
    pub fn get(&self) -> u32 { self.n }
    pub fn tick(&mut self) -> &mut Self {    // returning &mut Self allows chaining
        self.n += 1;
        self
    }
    pub fn finish(self) -> String {          // consumes the counter
        format!("{} ended at {}", self.name, self.n)
    }
}

fn main() {
    let mut c = Counter::new("hits");
    c.tick().tick().tick();
    println!("{}", c.get());
    let report = c.finish();
    println!("{report}");
    // c.get();   ← error[E0382]: borrow of moved value: `c`
}
```

### Référencement automatique

Tu écris `c.get()`, pas `(&c).get()`. L'opérateur point ajoute `&`, `&mut` ou `*` selon les besoins pour correspondre au receveur. C'est pourquoi il n'y a pas de `->` en Rust : `.` fonctionne aussi bien à travers les références que les pointeurs intelligents.

### Les méthodes sont des fonctions

`c.get()` est du sucre pour `Counter::get(&c)`. C'est exactement la façon dont le C++ passe `this` comme premier argument caché ; Rust te le montre simplement.

---

## 3. Plusieurs blocs `impl`, et des impl de traits

```rust
use std::fmt;

struct Temp(f64);

impl Temp {                                   // inherent methods
    fn celsius(&self) -> f64 { self.0 }
}

impl Temp {                                   // you can split them across several blocks
    fn fahrenheit(&self) -> f64 { self.0 * 9.0 / 5.0 + 32.0 }
}

impl fmt::Display for Temp {                  // a trait impl: like overloading operator<<
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{:.1}°C", self.0)
    }
}

fn main() {
    let t = Temp(21.5);
    println!("{t} = {:.1}°F ({})", t.fahrenheit(), t.celsius());
}
```

`impl Display for Temp` est ce qui fait marcher `println!("{t}")`, le même rôle que `std::ostream& operator<<(std::ostream&, const Temp&)`. Voir [`TRAIT_DYN.md`](TRAIT_DYN.md).

---

## 4. `self` / `Self` / `super` / `crate` dans les chemins

Les mêmes mots servent aussi de préfixes de **chemins**, ce qui est un autre rôle :

| Dans un chemin | Signifie |
|---|---|
| `self::foo` | `foo` dans le module courant |
| `super::foo` | `foo` dans le module parent (`../`) |
| `crate::foo` | `foo` depuis la racine de la crate (un chemin absolu) |
| `Self::CONST` | Un élément associé du type courant |

Voir [`MOD_USE_PUB.md`](MOD_USE_PUB.md).

---

## 5. Pièges

| Symptôme | Cause |
|---|---|
| `cannot borrow *self as mutable, as it is behind a & reference` | La méthode prend `&self` mais modifie un champ. Passe à `&mut self` |
| `cannot borrow c as mutable` | Il manque `mut` à la **liaison** (`let mut c`) |
| `use of moved value` après `c.finish()` | La méthode prend `self` par valeur. C'est son rôle |
| `no function or associated item named new` | `new` n'a rien de magique. Tu dois l'écrire |
