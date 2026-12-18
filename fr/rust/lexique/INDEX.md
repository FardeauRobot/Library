# 🔑 LEXIQUE — chaque mot-clé de Rust, à un clic

> 🇬🇧 [English version](../../../en/rust/lexique/INDEX.md)

Une page par mot-clé (ou groupe de mots-clés étroitement liés) : ce qu'il fait, sa correspondance en C/C++98, ce que le compilateur en fait, et les pièges. **Tous les mots-clés stricts de Rust sont listés ci-dessous.** Trouve le tien dans le tableau A→Z, clique, lis, et retourne au travail.

> Tu cherches un *concept* plutôt qu'un mot-clé (ownership, emprunt, objet trait, monomorphisation…) ? C'est le [`GLOSSAIRE.md`](GLOSSAIRE.md).
> Les pages thématiques vues de haut vivent dans [`../notions/`](../notions/INDEX.md).

---

## 🔤 A→Z — mots-clés stricts

| Mot-clé | Page | | Mot-clé | Page |
|---|---|---|---|---|
| `as` | [`TYPE_AS.md`](TYPE_AS.md) | | `loop` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) |
| `async` | [`ASYNC_AWAIT.md`](ASYNC_AWAIT.md) | | `match` | [`MATCH.md`](MATCH.md) |
| `await` | [`ASYNC_AWAIT.md`](ASYNC_AWAIT.md) | | `mod` | [`MOD_USE_PUB.md`](MOD_USE_PUB.md) |
| `break` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) | | `move` | [`MOVE.md`](MOVE.md) |
| `const` | [`CONST_STATIC.md`](CONST_STATIC.md) | | `mut` | [`LET_MUT.md`](LET_MUT.md) |
| `continue` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) | | `pub` | [`MOD_USE_PUB.md`](MOD_USE_PUB.md) |
| `crate` | [`MOD_USE_PUB.md`](MOD_USE_PUB.md) | | `ref` | [`LET_MUT.md`](LET_MUT.md) |
| `dyn` | [`TRAIT_DYN.md`](TRAIT_DYN.md) | | `return` | [`FN.md`](FN.md) |
| `else` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) | | `self` | [`IMPL_SELF.md`](IMPL_SELF.md) |
| `enum` | [`ENUM.md`](ENUM.md) | | `Self` | [`IMPL_SELF.md`](IMPL_SELF.md) |
| `extern` | [`UNSAFE_EXTERN.md`](UNSAFE_EXTERN.md) | | `static` | [`CONST_STATIC.md`](CONST_STATIC.md) |
| `false` | [`BOOL.md`](BOOL.md) | | `struct` | [`STRUCT.md`](STRUCT.md) |
| `fn` | [`FN.md`](FN.md) | | `super` | [`MOD_USE_PUB.md`](MOD_USE_PUB.md) |
| `for` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) | | `trait` | [`TRAIT_DYN.md`](TRAIT_DYN.md) |
| `if` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) | | `true` | [`BOOL.md`](BOOL.md) |
| `impl` | [`IMPL_SELF.md`](IMPL_SELF.md) | | `type` | [`TYPE_AS.md`](TYPE_AS.md) |
| `in` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) | | `unsafe` | [`UNSAFE_EXTERN.md`](UNSAFE_EXTERN.md) |
| `let` | [`LET_MUT.md`](LET_MUT.md) | | `use` | [`MOD_USE_PUB.md`](MOD_USE_PUB.md) |
| `where` | [`TRAIT_DYN.md`](TRAIT_DYN.md) | | `while` | [`CONTROL_FLOW.md`](CONTROL_FLOW.md) |

**Réservés** (ils ne font encore rien mais tu ne peux pas les utiliser comme noms) : `abstract` `become` `box` `do` `final` `gen` `macro` `override` `priv` `try` `typeof` `unsized` `virtual` `yield`. **Faibles** (mots-clés seulement à certaines positions) : `union` `'static` `macro_rules` `raw` `safe`. Tous sont couverts dans [`RESERVED.md`](RESERVED.md).

> ⚠️ `virtual`, `override` et `final` sont réservés mais **ne veulent rien dire**. Si tu les cherches, c'est que tu penses en héritage C++. Lis [`TRAIT_DYN.md`](TRAIT_DYN.md).

---

## 🗂️ Par thème

| Thème | Pages |
|---|---|
| **Liaisons et valeurs** | [`LET_MUT`](LET_MUT.md) · [`BOOL`](BOOL.md) · [`CONST_STATIC`](CONST_STATIC.md) · [`TYPE_AS`](TYPE_AS.md) |
| **Flot de contrôle** | [`CONTROL_FLOW`](CONTROL_FLOW.md) · [`MATCH`](MATCH.md) · [`FN`](FN.md) |
| **Modélisation des données** | [`STRUCT`](STRUCT.md) · [`ENUM`](ENUM.md) · [`IMPL_SELF`](IMPL_SELF.md) |
| **Polymorphisme** | [`TRAIT_DYN`](TRAIT_DYN.md) |
| **Ownership** | [`MOVE`](MOVE.md) · `ref` dans [`LET_MUT`](LET_MUT.md) |
| **Modules et visibilité** | [`MOD_USE_PUB`](MOD_USE_PUB.md) |
| **Portes de sortie** | [`UNSAFE_EXTERN`](UNSAFE_EXTERN.md) |
| **Pas (encore) des mots-clés** | [`RESERVED`](RESERVED.md) |

---

## 🗺️ Carrefour mots-clés ↔ notions

| En lisant la notion… | Zoome sur ces mots-clés |
|---|---|
| [`fundamentals/OWNERSHIP.md`](../notions/fundamentals/OWNERSHIP.md) | [`LET_MUT`](LET_MUT.md) · [`MOVE`](MOVE.md) · [`STRUCT`](STRUCT.md) |
| [`fundamentals/BORROWING.md`](../notions/fundamentals/BORROWING.md) | [`LET_MUT`](LET_MUT.md) (`ref`, `mut`) · [`IMPL_SELF`](IMPL_SELF.md) (`&self` / `&mut self`) |
| [`fundamentals/LIFETIMES.md`](../notions/fundamentals/LIFETIMES.md) | [`FN`](FN.md) · [`CONST_STATIC`](CONST_STATIC.md) (`'static`) |
| [`fundamentals/TYPES.md`](../notions/fundamentals/TYPES.md) | [`TYPE_AS`](TYPE_AS.md) · [`BOOL`](BOOL.md) |
| [`traits/TRAITS_GENERICS.md`](../notions/traits/TRAITS_GENERICS.md) | [`TRAIT_DYN`](TRAIT_DYN.md) · [`IMPL_SELF`](IMPL_SELF.md) |
| [`errors/ERROR_HANDLING.md`](../notions/errors/ERROR_HANDLING.md) | [`ENUM`](ENUM.md) · [`MATCH`](MATCH.md) · [`FN`](FN.md) |
| [`tooling/CARGO.md`](../notions/tooling/CARGO.md) | [`MOD_USE_PUB`](MOD_USE_PUB.md) · [`UNSAFE_EXTERN`](UNSAFE_EXTERN.md) |

---

## 📐 Ce que couvre chaque page

Chaque page de mot-clé a le même squelette, pour que tu saches toujours où regarder :

1. **En bref** : une phrase pour ancrer le reste.
2. **Pont C/C++** : ce que tu connais déjà de plus proche, et où l'analogie casse.
3. **Ce qu'il fait** : le sens au niveau du langage, avec des extraits qui compilent (édition 2024).
4. **Sous le capot** : ce que le compilateur émet, où vivent les données.
5. **Pièges** : les erreurs de compilation que tu rencontreras vraiment, et ce qu'elles veulent dire.
