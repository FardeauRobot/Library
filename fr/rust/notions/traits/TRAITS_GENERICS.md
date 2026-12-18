# 🧬 Traits et génériques : templates et virtual, unifiés

> 🇬🇧 [English version](../../../../en/rust/notions/traits/TRAITS_GENERICS.md)

> **En bref.** Un **trait** est une interface : un ensemble de méthodes. Les **génériques** (`fn f<T: Trait>`) sont des templates C++ dont les exigences sont **écrites dans la signature et vérifiées à la définition du générique**, pas à chaque instanciation. Le même trait peut aussi s'utiliser **dynamiquement** sous la forme `dyn Trait`, l'équivalent de `virtual`. Rust n'a pas d'héritage de données. Tu composes des structs et tu implémentes des traits.

Voir aussi : [`../../lexique/TRAIT_DYN.md`](../../lexique/TRAIT_DYN.md) · [`../../lexique/IMPL_SELF.md`](../../lexique/IMPL_SELF.md) · Côté C++ : [`TEMPLATES.md`](../../../cpp/notions/advanced/TEMPLATES.md), [`POLYMORPHISM.md`](../../../cpp/notions/oop/POLYMORPHISM.md)

---

## 1. Le problème C++ que corrigent les génériques

```cpp
template<typename T>
T max(T a, T b) { return a > b ? a : b; }

struct Foo {};
max(Foo(), Foo());   // error appears INSIDE max, pages of template noise
```

Les templates du C++98 sont **typés « canard »**. Que `T` supporte `>` n'est vérifié qu'à l'instanciation du template, et l'erreur sort des entrailles du template. (Les concepts du C++20 corrigent ça, 22 ans plus tard.)

Rust met l'exigence **dans la signature** :

```rust
fn max<T: PartialOrd>(a: T, b: T) -> T {   // "T must support comparison"
    if a > b { a } else { b }
}

fn main() {
    println!("{} {} {}", max(3, 7), max(2.5, 1.0), max("a", "b"));
}
```

`max(Foo, Foo)` échoue **au site d'appel** avec *« the trait `PartialOrd` is not implemented for `Foo` »*. Une seule ligne qui pointe le problème. Et le corps de `max` ne peut utiliser que ce que fournit `PartialOrd`, donc il est vérifié une seule fois, de façon générique.

---

## 2. Définir, implémenter et utiliser un trait

```rust
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> String { "shape".to_string() }   // default method
}

struct Circle { r: f64 }
struct Square { side: f64 }

impl Shape for Circle {
    fn area(&self) -> f64 { 3.14159 * self.r * self.r }
    fn name(&self) -> String { "circle".into() }
}
impl Shape for Square {
    fn area(&self) -> f64 { self.side * self.side }
}

fn report<S: Shape>(s: &S) -> String {                 // static dispatch
    format!("{} of area {:.2}", s.name(), s.area())
}

fn total(shapes: &[Box<dyn Shape>]) -> f64 {           // dynamic dispatch
    shapes.iter().map(|s| s.area()).sum()
}

fn main() {
    println!("{}", report(&Circle { r: 1.0 }));
    println!("{}", report(&Square { side: 2.0 }));
    let all: Vec<Box<dyn Shape>> = vec![Box::new(Circle { r: 1.0 }), Box::new(Square { side: 2.0 })];
    println!("{:.2}", total(&all));
}
```

---

## 3. Aiguillage statique vs dynamique

```
            generic  fn report<S: Shape>(s: &S)             dyn  fn total(&[Box<dyn Shape>])
            ─────────────────────────────────              ─────────────────────────────────
 compiled:  report::<Circle>, report::<Square>             one function
 call:      direct, inlinable                              through a vtable (like virtual)
 size:      one copy per type                              one copy total
 mix types in one Vec?  no                                 yes
 C++ analogue: template                                    Base* + virtual
```

Rust te laisse **choisir à chaque site d'utilisation** avec le même trait. En C++, tu choisis en concevant la classe, en écrivant `virtual` ou non.

---

## 4. Les traits standard que tu implémenteras ou dériveras

Ces traits remplacent les fonctions membres spéciales implicites et les surcharges d'opérateurs du C++ :

| Trait | Te donne | Équivalent C++98 | Dérivable ? |
|---|---|---|---|
| `Debug` | Affichage `{:?}` | Un `operator<<` de débogage | ✅ |
| `Display` | Affichage `{}` | `operator<<` | ❌ à écrire |
| `Clone` | `.clone()` | Constructeur de copie | ✅ |
| `Copy` | Copie implicite bit à bit | Trivialement copiable | ✅ |
| `Default` | `T::default()` | Constructeur par défaut | ✅ |
| `PartialEq` / `Eq` | `==`, `!=` | `operator==` | ✅ |
| `PartialOrd` / `Ord` | `<`, `>`, tri | `operator<` | ✅ |
| `Hash` | Utilisable comme clé de `HashMap` | Spécialisation de `std::hash` | ✅ |
| `Drop` | Destructeur | `~T()` | ❌ |
| `Add`, `Sub`, `Mul`, `Neg`… | `+`, `-`, `*`, `-` unaire | `operator+`… (l'exercice `Fixed` de CPP02 !) | ❌ |
| `Index` | `x[i]` | `operator[]` | ❌ |
| `From` / `Into` | Conversions | Constructeurs de conversion | ❌ |
| `Iterator` | `for x in thing` | Classes d'itérateurs | ❌ |

```rust
use std::fmt;
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq, PartialOrd, Default)]
struct Fixed { raw: i32 }                          // CPP02, reborn

impl Fixed {
    const FRAC_BITS: i32 = 8;
    fn from_f32(f: f32) -> Self { Fixed { raw: (f * (1 << Self::FRAC_BITS) as f32).round() as i32 } }
    fn to_f32(self) -> f32 { self.raw as f32 / (1 << Self::FRAC_BITS) as f32 }
}

impl Add for Fixed {                                // operator+
    type Output = Fixed;
    fn add(self, o: Fixed) -> Fixed { Fixed { raw: self.raw + o.raw } }
}

impl fmt::Display for Fixed {                       // operator<<
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result { write!(f, "{}", self.to_f32()) }
}

fn main() {
    let a = Fixed::from_f32(1.5);
    let b = Fixed::from_f32(2.25);
    println!("{} {} {:?}", a + b, a < b, Fixed::default());
}
```

Tout l'exercice forme canonique + opérateurs tient en une ligne `derive` et deux petits impl.

---

## 5. Types associés et traits génériques

```rust
struct Countdown(u32);

impl Iterator for Countdown {
    type Item = u32;                         // associated type: "what I yield"
    fn next(&mut self) -> Option<u32> {
        if self.0 == 0 { None } else { self.0 -= 1; Some(self.0 + 1) }
    }
}

fn main() {
    let v: Vec<u32> = Countdown(3).collect();       // every iterator adapter is free
    let s: u32 = Countdown(4).filter(|n| n % 2 == 0).sum();
    println!("{v:?} {s}");
}
```

Implémente une seule méthode, `next`, et tu obtiens gratuitement environ 70 méthodes adaptatrices (`map`, `filter`, `zip`, `sum`…), sous forme de **méthodes par défaut** du trait. C'est le `<algorithm>` du C++, mais attaché à l'itérateur lui-même.

---

## 6. Pas d'héritage : la composition à la place

| Usage de l'héritage en C++ | Remplacement en Rust |
|---|---|
| Partager une **interface** (méthodes `virtual`) | Un trait |
| Partager du **code** (méthodes de la classe de base) | Méthodes par défaut du trait, ou une fonction utilitaire |
| Partager des **données** (champs de la classe de base) | Composition : mettre une struct dans une struct |
| Un ensemble fermé de sous-classes (`Animal` = Dog \| Cat) | Un `enum` + `match` |
| Exigence « est-un » entre interfaces | Supertraits : `trait Pet: Animal { … }` |

Le problème du diamant de CPP03 (`DiamondTrap`) ne peut pas se produire, puisqu'il n'y a pas de données à hériter deux fois.

---

## 7. Pièges

| Symptôme | Cause |
|---|---|
| `the trait bound T: X is not satisfied` | Ajoute `T: X` aux bornes du générique, ou implémente X pour le type |
| `binary operation > cannot be applied to type T` | Même chose : ajoute `T: PartialOrd` |
| `the trait X cannot be made into an object` | Le trait a des méthodes génériques ou renvoie `Self`, il ne peut donc pas être `dyn` |
| `conflicting implementations` | Deux impl se chevauchent. Rust n'a pas de spécialisation en version stable |
| `only traits defined in the current crate…` | La règle de l'orphelin. Enveloppe le type étranger dans un newtype |
