# 🔗 L'emprunt (borrowing) : des références vérifiées par le compilateur

> 🇬🇧 [English version](../../../../en/rust/notions/fundamentals/BORROWING.md)

> **En bref.** Au lieu de déplacer une valeur, tu peux l'**emprunter** : `&T` pour lire, `&mut T` pour écrire. À tout instant, tu peux avoir **soit** un nombre quelconque de `&T`, **soit** exactement un `&mut T`, jamais les deux. Une référence ne peut **jamais survivre** à ce vers quoi elle pointe. Ces deux règles éliminent à la compilation les pointeurs pendants, l'invalidation d'itérateurs et les data races.

Voir aussi : [`OWNERSHIP.md`](OWNERSHIP.md) · [`LIFETIMES.md`](LIFETIMES.md) · [`../../lexique/IMPL_SELF.md`](../../lexique/IMPL_SELF.md) · Côté C++ : [`REFERENCE.md`](../../../cpp/notions/fundamentals/REFERENCE.md)

---

## 1. Pont avec le C++

| C++98 | Rust | Différence |
|---|---|---|
| `const T&` | `&T` | Garantit en plus que personne **d'autre** ne le modifie pendant que tu regardes |
| `T&` | `&mut T` | Garantit en plus que personne d'autre ne peut même le **lire** pendant que tu le tiens |
| `f(x)` avec `void f(T&)` (modification invisible au site d'appel) | `f(&mut x)` | La modification se voit à l'appel |
| Une référence vers une locale morte compile (UB) | Refusé | Durées de vie |
| `const_cast` | Aucun (voir la *mutabilité intérieure* : [`SMART_POINTERS`](../memory/SMART_POINTERS.md) §5) | |

---

## 2. Emprunter au lieu de déplacer

```rust
fn len(s: &String) -> usize { s.len() }        // borrow for reading
fn shout(s: &mut String) { s.push('!'); }      // borrow for writing

fn main() {
    let mut s = String::from("hey");
    let n = len(&s);        // lend it; s is still mine
    shout(&mut s);          // lend it for mutation
    println!("{s} ({n})");  // hey! (3)
}
```

`&` crée une référence et `*` la déréférence, exactement comme en C. L'opérateur `.` déréférence automatiquement, donc tu écriras rarement `*`, sauf pour des choses comme `*n += 1` sur un `&mut i32`.

---

## 3. La règle centrale : aliasing XOR mutation

```
         many readers                      one writer
   ┌─────┐ ┌─────┐ ┌─────┐                 ┌──────────┐
   │ &T  │ │ &T  │ │ &T  │     OR          │  &mut T  │     never both
   └──┬──┘ └──┬──┘ └──┬──┘                 └────┬─────┘
      └───────┼───────┘                         │
              ▼                                 ▼
          ┌───────┐                         ┌───────┐
          │ value │                         │ value │
          └───────┘                         └───────┘
```

```rust,compile_fail
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];          // shared borrow of v...
    v.push(4);                  // error[E0502]: cannot borrow `v` as mutable because it is also borrowed as immutable
    println!("{first}");        // ...still in use here
}
```

**C'est un vrai bug C++.** `push` peut réallouer le buffer, et alors `first` pointe dans de la mémoire libérée. C'est l'invalidation d'itérateurs de `std::vector`, et le C++98 le compile sans broncher. Rust le rejette.

### Pourquoi exactement cette règle ?

Presque tous les bugs mémoire ont deux ingrédients : l'**aliasing** (deux chemins vers la même mémoire) et la **mutation** (un chemin la modifie). L'un sans l'autre est inoffensif :

| Aliasing | Mutation | Sûr ? | Exemple |
|---|---|---|---|
| ✅ | ❌ | ✅ | Plusieurs threads qui lisent une configuration |
| ❌ | ✅ | ✅ | Une fonction qui modifie son propre buffer |
| ✅ | ✅ | 💥 | Invalidation d'itérateurs, data races, `memcpy` sur des buffers qui se chevauchent |

Rust interdit la dernière ligne, et il le fait dans le système de types.

---

## 4. Durées de vie non lexicales : un emprunt se termine à sa dernière utilisation

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    let first = &v[0];
    println!("{first}");        // last use of `first` → the borrow ends HERE
    v.push(4);                  // fine: nobody is borrowing v anymore
    println!("{v:?}");
}
```

Le borrow checker raisonne sur **l'endroit où les références sont réellement utilisées**, pas sur les accolades. Déplacer une ligne suffit souvent à corriger une erreur.

---

## 5. Corrections courantes

| Erreur | Correction typique |
|---|---|
| `cannot borrow as mutable because it is also borrowed as immutable` (E0502) | Termine d'utiliser le lecteur avant d'écrire. Copie la valeur (`let x = v[0];`), ou restructure |
| `cannot borrow as mutable more than once at a time` (E0499) | Découpe le travail, ou utilise `split_at_mut`, ou emprunte des *champs* distincts (autorisé) |
| `cannot move out of borrowed content` (E0507) | Tu as essayé de prendre la propriété à travers un `&`. Clone, `std::mem::take`, ou change la signature |
| `borrowed value does not live long enough` (E0597) | Le propriétaire meurt en premier. Voir [`LIFETIMES.md`](LIFETIMES.md) |

```rust
struct Player { hp: i32, mana: i32 }

fn main() {
    let mut p = Player { hp: 10, mana: 5 };
    let hp = &mut p.hp;        // borrowing two DIFFERENT fields mutably: OK
    let mana = &mut p.mana;
    *hp -= 1;
    *mana += 1;
    println!("{} {}", p.hp, p.mana);

    let mut arr = [1, 2, 3, 4];
    let (left, right) = arr.split_at_mut(2);  // two &mut to disjoint halves
    left[0] = right[1];
    println!("{arr:?}");
}
```

---

## 6. Les slices : des vues empruntées

Une **slice** est l'emprunt d'une partie d'une collection : `&[T]` ou `&str`. C'est un pointeur large (pointeur + longueur), comme une paire `(ptr, len)` en C, mais vérifié.

```rust
fn sum(xs: &[i32]) -> i32 { xs.iter().sum() }      // accepts arrays, Vecs, sub-ranges

fn first_word(s: &str) -> &str {
    s.split(' ').next().unwrap_or("")
}

fn main() {
    let v = vec![1, 2, 3, 4, 5];
    let a = [10, 20];
    println!("{} {} {}", sum(&v), sum(&v[1..3]), sum(&a));
    println!("{}", first_word("hello world"));
}
```

> Règle empirique pour les paramètres : prends `&str`, pas `&String`, et `&[T]`, pas `&Vec<T>`. Ça accepte plus d'appelants et ne coûte rien de plus.

---

## 7. Ce que ça t'apporte au-delà de la sûreté mémoire

La même règle te donne la **concurrence sans crainte**. Un `&mut` est unique, donc deux threads ne peuvent pas écrire dans les mêmes données via du code sûr. La discipline de mutex de Philosophers que tu devais respecter à la main en C est imposée par le vérificateur de types. (L'histoire complète, avec `Send`, `Sync`, `Mutex` et `Arc`, est sur la page [`CONCURRENCY`](../concurrency/CONCURRENCY.md).)

➡️ Ensuite : [`LIFETIMES.md`](LIFETIMES.md). Comment le compilateur sait-il qu'une référence ne survit pas à son propriétaire ?
