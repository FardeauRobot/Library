# `unsafe`, `extern` : les portes de sortie

> 🇬🇧 [English version](../../../en/rust/lexique/UNSAFE_EXTERN.md)

> **En bref.** `unsafe { … }` ne désactive pas le borrow checker. Il débloque **cinq opérations précises** que le compilateur ne peut pas vérifier, et tu en prends la responsabilité. `extern` déclare des fonctions venant d'un autre langage (presque toujours le C) et fixe leur convention d'appel. Ensemble, c'est ainsi que Rust parle à la libc, à l'OS et au matériel.

Voir aussi : [`../notions/PHILOSOPHY.md`](../notions/PHILOSOPHY.md) · [`CONST_STATIC.md`](CONST_STATIC.md) · [`../notions/tooling/CARGO.md`](../notions/tooling/CARGO.md)

---

## 1. Les cinq super-pouvoirs

Dans `unsafe`, et seulement là, tu peux :

| # | Opération | Pourquoi le compilateur ne peut pas la vérifier |
|---|---|---|
| 1 | Déréférencer un pointeur brut (`*const T` / `*mut T`) | Il peut être nul, pendant ou mal aligné, comme n'importe quel pointeur C |
| 2 | Appeler une `unsafe fn` (y compris toute fonction FFI) | La fonction a des préconditions que le compilateur ignore |
| 3 | Lire ou écrire un `static mut` | Ce pourrait être une data race |
| 4 | Implémenter un `unsafe trait` (`Send`, `Sync`…) | Tu te portes garant d'une propriété de tout le type |
| 5 | Lire un champ d'une `union` | Rien n'enregistre quel champ est actuellement valide |

Tout le reste (emprunts, types, durées de vie, vérification des bornes des slices) **reste vérifié** à l'intérieur d'`unsafe`.

---

## 2. Les pointeurs bruts : le retour des pointeurs C

```rust
fn main() {
    let mut x = 10;
    let p = &raw mut x;         // creating a raw pointer is safe...
    let q = &raw const x;
    unsafe {
        *p += 1;                // ...dereferencing it is not
        println!("{}", *q);
    }
    let null: *const i32 = std::ptr::null();
    println!("{}", null.is_null());
}
```

| Rust | C |
|---|---|
| `*const T` | `const T *` |
| `*mut T` | `T *` |
| `std::ptr::null()` | `NULL` |
| `p.add(n)` | `p + n` |
| `&raw const x` / `&raw mut x` | `&x` (sans créer de référence au préalable) |

Les pointeurs bruts sont `Copy`, peuvent être nuls, ne portent aucune durée de vie et ne sont pas suivis par le borrow checker. Ce sont exactement des pointeurs C.

---

## 3. `extern` : appeler du C

```rust
unsafe extern "C" {                          // 2024 edition: the block is marked unsafe
    fn abs(x: i32) -> i32;                   // from libc: calling it needs unsafe
    safe fn labs(x: i64) -> i64;             // `safe`: you vouch it can be called from safe code
}

fn main() {
    let a = unsafe { abs(-5) };
    let b = labs(-7);
    println!("{a} {b}");
}
```

`extern "C"` signifie *« utilise l'ABI C »* : la convention d'appel C de la plateforme et ses noms de symboles. La même chaîne, placée sur une fonction Rust, permet au **C d'appeler du Rust** :

```rust
#[unsafe(no_mangle)]                         // keep the symbol name plain: `rs_add`, not a mangled one
pub extern "C" fn rs_add(a: i32, b: i32) -> i32 {
    a + b
}
```

C'est le `extern "C"` d'un header C++, même mot-clé, même sens. L'édition de liens avec une vraie bibliothèque (`-lft`) se fait via un script `build.rs` ou `#[link(name = "ft")]`. Voir [`CARGO`](../notions/tooling/CARGO.md).

---

## 4. `unsafe fn` et le schéma de l'« enveloppe sûre »

```rust
/// # Safety
/// `ptr` must point to at least `len` valid, initialised `i32`s.
unsafe fn sum_raw(ptr: *const i32, len: usize) -> i32 {
    let mut s = 0;
    for i in 0..len {
        s += unsafe { *ptr.add(i) };         // 2024: an unsafe op still needs its own block
    }
    s
}

fn sum(v: &[i32]) -> i32 {
    unsafe { sum_raw(v.as_ptr(), v.len()) }   // a slice GUARANTEES the precondition
}

fn main() {
    println!("{}", sum(&[1, 2, 3]));
}
```

Ce schéma est le cœur de tout le langage. Mets le code unsafe dans une petite fonction, écris son contrat (`# Safety`), et expose une API **sûre** dont les types rendent le contrat impossible à violer. `Vec`, `String` et `HashMap` sont tous construits ainsi.

---

## 5. Comparaison avec le C

| | C | `unsafe` en Rust |
|---|---|---|
| Où est le danger | À chaque ligne | Seulement dans les blocs `unsafe`, qu'on peut retrouver avec grep |
| Borrow checker | aucun | Tourne toujours, pour les références |
| UB si tu te trompes | Oui | Oui. Mêmes conséquences |
| Où pointer valgrind / ASan | Partout | Surtout sur les blocs `unsafe`. Il y a aussi Miri (`cargo +nightly miri test`) |

> Règle empirique : pendant l'apprentissage, tu ne devrais presque jamais écrire `unsafe`. Si tu le dégaines pour passer une erreur d'emprunt, c'est la conception qui doit changer.
