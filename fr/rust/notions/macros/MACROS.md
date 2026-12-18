# 🪄 Macros : `macro_rules!`, et pourquoi `println!` a un `!`

> 🇬🇧 [English version](../../../../en/rust/notions/macros/MACROS.md)

> **En bref.** Une macro Rust s'exécute **à la compilation** et travaille sur des **arbres syntaxiques**, pas sur du texte. `macro_rules!` compare l'appel à des motifs (`$x:expr`, `$name:ident`, répétitions `$(…),*`) et le développe en un code **hygiénique** : pas de bug de parenthèses oubliées, pas de collision avec les variables de l'appelant. Le `!` signale « ceci est une macro ». `println!` en est une parce qu'il vérifie la chaîne de format contre ses arguments à la compilation et en accepte un nombre quelconque.

Voir aussi : [`../traits/TRAITS_GENERICS.md`](../traits/TRAITS_GENERICS.md) (`#[derive]` est aussi une macro) · [`../../lexique/RESERVED.md`](../../lexique/RESERVED.md) · [`../../lexique/FN.md`](../../lexique/FN.md)

---

## 1. Le problème, dans le C que tu connais

```c
#define SQUARE(x) x * x
SQUARE(1 + 2)          // → 1 + 2 * 1 + 2 = 5, not 9
#define MAX(a, b) ((a) > (b) ? (a) : (b))
MAX(i++, j)            // i incremented twice
int tmp = 1; SWAP(a, b) // if SWAP uses a variable named tmp internally… collision
```

Le préprocesseur colle du **texte**. Les macros Rust collent des **expressions déjà analysées** : `$x` reste une unité, et les identifiants qu'une macro introduit vivent dans leur propre portée (l'hygiène).

---

## 2. Anatomie

```rust
macro_rules! square {
    ($x:expr) => {{          // pattern => expansion; {{ }} makes the expansion a block expression
        let v = $x;          // evaluate ONCE (fixes MAX(i++, j))
        v * v
    }};
}
let n = square!(1 + 2);      // 9
```

| Fragment | Reconnaît | Exemple |
|---|---|---|
| `$e:expr` | une expression | `1 + 2`, `f(x)` |
| `$i:ident` | un identifiant | `my_var`, `Point` |
| `$t:ty` | un type | `Vec<i32>` |
| `$t:tt` | un arbre de jetons | n'importe quoi, pour les astuces avancées |
| `$p:pat`, `$l:literal`, `$b:block` | motif, littéral, bloc | |

---

## 3. Plusieurs bras, répétition, récursion

```rust
macro_rules! max {
    ($x:expr) => { $x };                                  // base case
    ($x:expr, $($rest:expr),+) => {{                      // $( … ),+ : one or more, comma-separated
        let a = $x; let b = max!($($rest),+);
        if a > b { a } else { b }
    }};
}

macro_rules! hashmap {
    ($($k:expr => $v:expr),* $(,)?) => {{                 // $(,)? : optional trailing comma
        let mut m = ::std::collections::HashMap::new();
        $( m.insert($k, $v); )*                           // repeat once per matched pair
        m
    }};
}
```

Les bras sont essayés **dans l'ordre**, et le premier qui correspond gagne. `*` signifie zéro ou plus, `+` un ou plus, `?` zéro ou un.

---

## 4. Utiliser et exporter

- Définie dans un fichier, une macro est utilisable **en dessous** de sa définition, dans le même crate.
- `#[macro_export]` la place à la racine du crate : `my_crate::max!`. Dans la macro, désigne ton propre crate par `$crate::…`.
- Pour déboguer, `cargo expand` (un outil externe) montre le développement. Les erreurs pointent à l'intérieur de la macro.

---

## 5. L'autre sorte : les macros procédurales

`#[derive(Debug, Clone)]`, `#[test]` et les attributs de bibliothèques comme `serde` sont des **macros procédurales** : des fonctions Rust qui prennent un flux de jetons et en rendent un, compilées dans leur propre crate. Tu t'en **serviras** sans arrêt, et tu en écriras rarement.

---

## 6. Quand en écrire une

| Utilise… | Quand |
|---|---|
| une fonction | presque toujours |
| un générique + un trait | la même logique pour plusieurs types |
| `macro_rules!` | arguments variadiques, générer des éléments (structs, impls) à partir d'un modèle, petits DSL, ou quand il te faut le *code lui-même* (`assert_eq!` affiche l'expression) |

> 🎤 **À dire en soutenance :** « `#define` substitue du texte. `macro_rules!` substitue des arbres syntaxiques, de façon hygiénique. `println!` est une macro parce qu'il prend un nombre quelconque d'arguments et vérifie la chaîne de format à la compilation. »

➡️ Pratique : `LEARN_RUST/modules/m11_macros`.
