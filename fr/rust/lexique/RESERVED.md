# Mots-clés réservés et faibles : les mots que Rust met de côté

> 🇬🇧 [English version](../../../en/rust/lexique/RESERVED.md)

> **En bref.** Les mots-clés **réservés** ne font rien aujourd'hui, mais tu ne peux pas les utiliser comme noms, parce que le langage pourrait en avoir besoin plus tard (ou s'en est servi il y a longtemps). Les mots-clés **faibles** n'ont un sens particulier qu'à certaines positions, et sont des identifiants ordinaires partout ailleurs. C'est le pendant des [`LEGACY_KEYWORDS`](../../cpp/lexique/LEGACY_KEYWORDS.md) du C++.

Voir aussi : [`INDEX.md`](INDEX.md) · [`TRAIT_DYN.md`](TRAIT_DYN.md)

---

## 1. Les mots-clés réservés

| Mot-clé | Statut | Pourquoi il est réservé |
|---|---|---|
| `abstract` | inutilisé | Hérité des premières conceptions ; il n'y a pas de classes abstraites. Utilise un `trait` |
| `become` | inutilisé | Prévu pour les **appels terminaux garantis** (`become f(x)` au lieu de `return f(x)`) |
| `box` | inutilisé | Signifiait autrefois l'allocation sur le tas (`box 5`), supprimée depuis. Utilise `Box::new(5)` |
| `do` | inutilisé | Il n'y a pas de `do…while`. Utilise `loop { …; if !c { break } }` |
| `final` | inutilisé | Pas d'héritage, donc rien à sceller |
| `gen` | réservé en **2024** | Pour les générateurs (`gen { yield x }`), encore en conception |
| `macro` | inutilisé en stable | « Macros 2.0 » (`macro m() {}`), encore instable |
| `override` | inutilisé | Les impl de traits n'ont pas besoin d'annoncer qu'elles redéfinissent |
| `priv` | inutilisé | Privé est le défaut ; `pub` est la seule chose que tu écris jamais |
| `try` | réservé en **2018** | Pour les blocs `try { … }` (instables). L'opérateur `?` est ce qu'on utilise aujourd'hui |
| `typeof` | inutilisé | Donnerait le type d'une expression, comme `decltype`. Pas prévu |
| `unsized` | inutilisé | Ancienne syntaxe de `?Sized` ; c'est la borne qu'on utilise |
| `virtual` | inutilisé | Pas de `virtual`. L'aiguillage dynamique, c'est `dyn Trait` |
| `yield` | inutilisé | Pour les générateurs et les coroutines, avec `gen` |

> ⚠️ Les réflexes C++ `virtual`, `override`, `final` et `abstract` donnent tous à la compilation *« expected identifier, found reserved keyword »*. Cette erreur signifie que tu modélises de l'héritage. Prends du recul et pense `trait` ou `enum`.

### En utiliser un comme nom quand même : les identifiants bruts

```rust
fn r#try(x: i32) -> i32 { x + 1 }     // r# lets any keyword be used as an identifier

fn main() {
    let r#type = "raw";               // handy for FFI or serialisation field names
    println!("{} {}", r#try(1), r#type);
}
```

---

## 2. Les mots-clés faibles

Spéciaux seulement en contexte. Tu peux toujours appeler une variable `union` ou `raw`.

| Mot-clé | Spécial quand… | Page |
|---|---|---|
| `union` | Il commence un élément : `union U { a: u32, b: f32 }`. Lire un champ est `unsafe` | [`UNSAFE_EXTERN`](UNSAFE_EXTERN.md) · ⏳ `UNION.md` *(à venir)* |
| `'static` | Utilisé comme durée de vie : `&'static str` | [`CONST_STATIC`](CONST_STATIC.md) §5 |
| `macro_rules` | Suivi de `!` : `macro_rules! name { … }` définit une macro déclarative | [`MACROS`](../notions/macros/MACROS.md) |
| `raw` | Dans `&raw const x` / `&raw mut x`, qui créent un pointeur brut sans référence | [`UNSAFE_EXTERN`](UNSAFE_EXTERN.md) §2 |
| `safe` | Sur un élément à l'intérieur d'un bloc `unsafe extern` (2024) | [`UNSAFE_EXTERN`](UNSAFE_EXTERN.md) §3 |

```rust
union IntOrFloat { i: u32, f: f32 }     // a C union: no tag

fn main() {
    let union = 3;                      // weak keyword: fine as a variable name
    let u = IntOrFloat { f: 1.0 };
    let bits = unsafe { u.i };          // reading a union field is unsafe
    println!("{union} {bits:#x}");      // 0x3f800000: the IEEE-754 bits of 1.0
}
```

---

## 3. Les mots-clés par édition

| Édition | Ajouts |
|---|---|
| 2015 | L'ensemble de base. `async`, `await`, `dyn` et `try` n'étaient pas encore des mots-clés |
| 2018 | `async`, `await`, `dyn` deviennent stricts ; `try` réservé |
| 2021 | Pas de nouveau mot-clé ; les closures capturent les champs individuellement |
| 2024 | `gen` réservé ; `unsafe extern`, `safe` et les attributs `unsafe` (`#[unsafe(no_mangle)]`) |

Les éditions se choisissent par crate dans `Cargo.toml`, et une crate 2015 se lie toujours avec une crate 2024. Voir [`CARGO`](../notions/tooling/CARGO.md).
