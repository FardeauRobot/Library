# `trait`, `dyn`, `where`, `impl Trait` : le polymorphisme de Rust

> 🇬🇧 [English version](../../../en/rust/lexique/TRAIT_DYN.md)

> **En bref.** Un `trait` est un ensemble nommé de méthodes qu'un type promet d'implémenter, un peu comme une classe de base abstraite. Tu peux l'utiliser de deux façons : **statiquement** avec les génériques (`T: Trait` ou `impl Trait`), où chaque type obtient sa propre copie comme un template C++, ou **dynamiquement** avec `dyn Trait`, qui passe par une vtable comme `virtual`. `where` n'est qu'un endroit plus propre pour écrire les bornes.

Voir aussi : [`../notions/traits/TRAITS_GENERICS.md`](../notions/traits/TRAITS_GENERICS.md) (l'histoire complète) · [`IMPL_SELF.md`](IMPL_SELF.md)

---

## 1. Pont C/C++

| C++98 | Rust |
|---|---|
| `class Animal { virtual void speak() = 0; };` | `trait Animal { fn speak(&self); }` |
| `class Dog : public Animal` | `impl Animal for Dog` |
| `virtual` avec un corps par défaut | Une méthode de trait avec un corps par défaut |
| `Animal* a = new Dog;` puis `a->speak()` | `let a: Box<dyn Animal> = Box::new(Dog);` puis `a.speak()` |
| `template<typename T> void f(T x)` | `fn f<T: Animal>(x: T)`, mais la borne est **vérifiée à la définition du générique**, pas à son instanciation |
| Hériter de champs | **Rien de tel.** Les traits portent du comportement, jamais de données |
| `virtual`, `override`, `final` | Des mots réservés qui ne font rien. Voir [`RESERVED`](RESERVED.md) |

---

## 2. Définir et implémenter un trait

```rust
trait Animal {
    fn name(&self) -> String;               // required
    fn speak(&self) -> String {             // provided (a default body)
        format!("{} makes a sound", self.name())
    }
}

struct Dog;
struct Cat { lives: u8 }

impl Animal for Dog {
    fn name(&self) -> String { "Dog".into() }
    fn speak(&self) -> String { "Woof".into() }   // overrides the default
}

impl Animal for Cat {
    fn name(&self) -> String { format!("Cat({})", self.lives) }
}

fn main() {
    println!("{} / {}", Dog.speak(), Cat { lives: 9 }.speak());
}
```

---

## 3. Aiguillage statique : génériques, `impl Trait`, `where`

```rust
use std::fmt::Display;

fn shout<T: Display>(x: T) -> String {           // bound written inline
    format!("{x}!")
}

fn shout2(x: impl Display) -> String {           // same thing, shorter
    format!("{x}!")
}

fn pair<A, B>(a: A, b: B) -> String
where                                            // bounds moved out of the way
    A: Display + Clone,
    B: Display,
{
    format!("({a}, {b})")
}

fn evens() -> impl Iterator<Item = u32> {        // return position: "some type, I won't name it"
    (0..10).filter(|n| n % 2 == 0)
}

fn main() {
    println!("{} {} {}", shout(3), shout2("hi"), pair(1, 'x'));
    println!("{:?}", evens().collect::<Vec<_>>());
}
```

Le compilateur génère `shout::<i32>` et `shout::<&str>` séparément (**monomorphisation**). Les appels sont directs et peuvent être insérés en ligne, comme pour les templates. Le prix est la taille du binaire.

---

## 4. Aiguillage dynamique : `dyn Trait`

Quand il te faut une **collection mixte** ou que le type n'est connu qu'à l'exécution :

```rust
trait Animal { fn speak(&self) -> String; }
struct Dog;
struct Cat;
impl Animal for Dog { fn speak(&self) -> String { "Woof".into() } }
impl Animal for Cat { fn speak(&self) -> String { "Meow".into() } }

fn main() {
    let zoo: Vec<Box<dyn Animal>> = vec![Box::new(Dog), Box::new(Cat)]; // the CPP04 Animal array
    for a in &zoo {
        println!("{}", a.speak());                // vtable call
    }
    let r: &dyn Animal = &Dog;                    // no heap needed; a borrow works too
    println!("{}", r.speak());
}
```

```
 Box<dyn Animal>  =  fat pointer (2 words)
 ┌──────────┬──────────┐        ┌────────── vtable for Dog ─────────┐
 │ data ptr │ vtbl ptr │ ─────► │ drop_in_place · size · align       │
 └────┬─────┴──────────┘        │ speak → <Dog as Animal>::speak     │
      ▼                         └────────────────────────────────────┘
    Dog (zero bytes here)
```

La différence avec le C++ : le pointeur de vtable vit **dans le pointeur**, pas dans l'objet. Un `Dog` ne porte aucun vptr caché. Tu ne paies la vtable que là où tu utilises vraiment `dyn`, et tu n'as jamais besoin d'un destructeur `virtual`, puisque `drop` est toujours dans la vtable.

**Compatibilité dyn** (autrefois appelée « object safety ») : tous les traits ne peuvent pas être utilisés en `dyn`. Une méthode qui renvoie `Self` ou prend des paramètres génériques l'exclut, car une vtable a besoin d'une signature concrète par méthode.

---

## 5. Lequel choisir ?

| Situation | Choix |
|---|---|
| Le type est connu à la compilation, et la vitesse compte | Génériques / `impl Trait` |
| Une collection hétérogène (un `Vec` d'animaux différents) | `Box<dyn Trait>` |
| Un ensemble ouvert façon plugins, connu seulement à l'exécution | `dyn Trait` |
| Un ensemble fermé de variantes que tu contrôles | Souvent ni l'un ni l'autre : utilise un [`enum`](ENUM.md) |

---

## 6. Pièges

| Symptôme | Cause |
|---|---|
| `the trait bound T: Display is not satisfied` | Ajoute la borne : `T: Display` |
| `the trait cannot be made into an object` | Le trait n'est pas compatible dyn (voir §4) |
| `size for values of type dyn Animal cannot be known` | `dyn` doit se trouver derrière `&`, `Box`, `Rc`… |
| `only traits defined in the current crate can be implemented for types defined outside` | La règle de l'orphelin. Enveloppe le type dans un newtype |
