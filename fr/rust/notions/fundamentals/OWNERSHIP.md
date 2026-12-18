# 📦 Ownership : le RAII rendu obligatoire

> 🇬🇧 [English version](../../../../en/rust/notions/fundamentals/OWNERSHIP.md)

> **En bref.** Chaque valeur a **un seul propriétaire**. Quand le propriétaire sort de portée, la valeur est **libérée** (« dropped » : son destructeur s'exécute et sa mémoire est rendue). Affecter ou passer une valeur la **déplace** : l'ancien nom devient inutilisable. Les petits types simples (`i32`, `bool`, `char`, `&T`…) sont `Copy` et se dupliquent à la place. C'est tout, et ça supprime `delete`, les doubles libérations et les use-after-free.

Voir aussi : [`BORROWING.md`](BORROWING.md) · [`LIFETIMES.md`](LIFETIMES.md) · [`../../lexique/MOVE.md`](../../lexique/MOVE.md) · [`../../lexique/STRUCT.md`](../../lexique/STRUCT.md) · Côté C++ : [`MEMORY.md`](../../../cpp/notions/fundamentals/MEMORY.md), [`ORTHODOX_CANONICAL_FORM.md`](../../../cpp/notions/oop/ORTHODOX_CANONICAL_FORM.md)

---

## 1. Le problème, en C++98 que tu connais déjà

```cpp
class Buffer {
    char *_data;
public:
    Buffer() : _data(new char[64]) {}
    ~Buffer() { delete[] _data; }
    // forgot the copy constructor and operator=...
};

int main() {
    Buffer a;
    Buffer b = a;     // implicit shallow copy: both point at the same array
}                     // ~b deletes, then ~a deletes AGAIN → double free
```

La forme canonique orthodoxe existe exactement pour corriger ça. Soit tu écris une copie profonde, soit tu interdis la copie. Oublie une fois, et valgrind se plaint.

**La réponse de Rust :** `let b = a;` ne *copie* pas du tout. Il **déplace** `a` dans `b`, et `a` est mort à partir de là. Un seul propriétaire, donc une seule libération.

---

## 2. Les trois règles

```
 1. Each value has exactly one owner (a variable, a field, a Vec slot…).
 2. There can only be one owner at a time.
 3. When the owner goes out of scope, the value is dropped.
```

```rust
fn main() {
    {
        let s = String::from("hello");   // s owns a heap buffer
        println!("{s}");
    }                                    // s goes out of scope → buffer freed. No `delete`.
}
```

Le code généré est celui que te donnerait le RAII C++ : un appel à `drop` à l'accolade fermante. La différence, c'est que le compilateur **garantit** que personne n'utilise `s` après ce point.

---

## 3. Le déplacement (move)

```rust,compile_fail
fn main() {
    let a = String::from("hi");
    let b = a;              // ownership moves from a to b
    println!("{a}");        // error[E0382]: borrow of moved value: `a`
}
```

Ce qui se passe en mémoire :

```
 before `let b = a;`                  after
   stack            heap                stack            heap
 ┌────────────┐                       ┌────────────┐
 │ a: ptr ────┼──► "hi"               │ a: (dead)  │
 │    len 2   │                       ├────────────┤
 │    cap 2   │                       │ b: ptr ────┼──► "hi"
 └────────────┘                       │    len 2   │
                                      │    cap 2   │
                                      └────────────┘
```

Un déplacement est une **copie bit à bit de l'en-tête de 3 mots** (pointeur, longueur, capacité). Les données du tas ne sont pas touchées. `a` est ensuite marqué statiquement comme vidé, et aucun destructeur ne s'exécute pour lui. Tout le tour est là : bon marché comme une copie superficielle, sûr comme une copie profonde.

Les déplacements ont lieu à **chaque** transfert par valeur :

```rust
fn take(s: String) -> usize { s.len() }  // s is dropped at the end of take

fn give() -> String { String::from("new") } // ownership leaves through the return value

fn main() {
    let s = String::from("owned");
    let n = take(s);                     // s moved into the function
    // println!("{s}");                  // error: moved
    let t = give();                      // t owns what give() made
    let v = vec![t];                     // t moved into the Vec
    println!("{n} {v:?}");
}
```

---

## 4. Copy : quand dupliquer ne coûte rien

Les types qui ne sont **que des bits**, sans mémoire sur le tas ni ressource, implémentent `Copy`. Pour eux, `let b = a;` duplique la valeur et les deux restent utilisables, comme un `int` en C.

```rust
#[derive(Debug, Clone, Copy)]
struct Point { x: i32, y: i32 }   // every field is Copy → the struct can be too

fn main() {
    let a = 5;
    let b = a;                     // copy
    let p = Point { x: 1, y: 2 };
    let q = p;                     // copy
    println!("{a} {b} {p:?} {q:?}"); // all still usable
}
```

| `Copy` | Pas `Copy` (donc déplacé) |
|---|---|
| Entiers, flottants, `bool`, `char` | `String`, `Vec<T>`, `Box<T>` |
| `&T` (références partagées) | `&mut T` |
| Tuples et tableaux de types `Copy` | Tout ce qui implémente `Drop` |
| Tes structs avec `#[derive(Clone, Copy)]` | Les structs qui contiennent l'un des éléments ci-dessus |

Un type **ne peut pas être à la fois `Copy` et `Drop`**. S'il a besoin d'un destructeur, une copie bit à bit silencieuse ramènerait le bug du double free.

---

## 5. Clone : la copie profonde, écrite en toutes lettres

```rust
fn main() {
    let a = String::from("deep");
    let b = a.clone();           // a new heap buffer: explicit and visible in the code
    println!("{a} {b}");
}
```

`.clone()` est ton constructeur de copie, sauf que tu dois **l'appeler par son nom**. Une copie coûteuse ne peut pas se cacher derrière un `=` ou un paramètre par valeur.

> Habitude de débutant : saupoudrer des `.clone()` pour calmer le borrow checker. Ça marche, mais c'est généralement le signe que tu voulais un **emprunt** (`&`). Voir [`BORROWING.md`](BORROWING.md).

---

## 6. La forme canonique, côte à côte

| Forme canonique orthodoxe (C++98) | Rust |
|---|---|
| Constructeur par défaut | `fn new() -> Self` ou `#[derive(Default)]` |
| Constructeur de copie | `#[derive(Clone)]` / `impl Clone`, appelé explicitement |
| Affectation par copie `operator=` | `b = a.clone();`. L'ancien `b` est d'abord libéré automatiquement |
| Destructeur | `impl Drop` (et seulement pour les ressources autres que la mémoire) |
| « Ai-je oublié l'un des quatre ? » | Impossible : les comportements par défaut sont *déplacer* et *libérer*, et les deux sont toujours corrects |

---

## 7. L'ordre de libération

```rust
struct Tag(&'static str);
impl Drop for Tag { fn drop(&mut self) { println!("drop {}", self.0); } }

fn main() {
    let _a = Tag("a");
    let _b = Tag("b");
    let moved = Tag("c");
    drop(moved);             // explicit early drop: prints "drop c" now
    println!("end of main");
}                            // prints "drop b", then "drop a": reverse declaration order
```

Les champs d'une struct sont libérés dans l'ordre de **déclaration**, après le `drop` propre à la struct. Les variables locales sont libérées dans l'ordre **inverse** de déclaration. C'est la même chose qu'en C++.

---

## 8. Et valgrind ?

En Rust sûr, **les use-after-free, doubles libérations et lectures non initialisées ne compilent pas**. Les fuites sont *possibles* mais doivent être volontaires : `Box::leak`, `std::mem::forget`, ou des cycles de références `Rc`. Donc :

| Outil | Encore utile en Rust ? |
|---|---|
| valgrind `--leak-check` | Rarement. Surtout pour la FFI et le code `unsafe` |
| ASan / UBSan | Pour le code `unsafe` seulement. Il y a aussi Miri (`cargo +nightly miri test`) |
| Réfléchir à l'ownership | **Toujours.** C'est la nouvelle compétence |

➡️ Ensuite : [`BORROWING.md`](BORROWING.md). Comment *utiliser* une valeur sans la prendre ?
