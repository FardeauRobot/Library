# 📖 GLOSSAIRE — les concepts de Rust, de A à Z

> 🇬🇧 [English version](../../../en/rust/lexique/GLOSSAIRE.md)

Les mots qui apparaissent dans les erreurs et la documentation de Rust sans être des mots-clés. Un paragraphe chacun, avec l'idée C/C++ la plus proche. Pour les mots-clés, voir [`INDEX.md`](INDEX.md).

> Les termes restent en anglais (c'est sous cette forme que tu les croiseras dans les messages du compilateur), avec la traduction française entre parenthèses quand elle existe.

---

| Terme | Sens | Idée C/C++ la plus proche |
|---|---|---|
| **Associated function** (fonction associée) | Une fonction d'un bloc `impl` qui n'a pas de `self`, appelée via `Type::f()`. `new` n'est qu'une convention, pas un mot-clé. | Fonction membre `static` |
| **Associated type** (type associé) | Un type déclaré dans un trait (`type Item;`) que chaque implémenteur fixe. | Un `typedef` dans un template de classe, comme `vector<T>::value_type` |
| **Borrow** (emprunt) | Une référence `&T` ou `&mut T` vers une valeur possédée par quelqu'un d'autre. Elle ne peut pas survivre au propriétaire. | `const T&` / `T&`, mais vérifiées |
| **Borrow checker** (vérificateur d'emprunts) | La passe du compilateur qui fait respecter les règles d'emprunt et les durées de vie. | Rien. C'est ce que tu faisais de tête en C |
| **Box** | `Box<T>` : un pointeur propriétaire vers de la mémoire du tas, libérée quand il est détruit. | `new T` plus un `delete` automatique |
| **Clone** | Un trait pour une copie explicite, potentiellement coûteuse : `.clone()`. | Constructeur de copie, mais tu dois l'appeler par son nom |
| **Copy** | Un trait marqueur pour les types copiés bit à bit implicitement (entiers, `bool`, `char`, `&T`). | Types trivialement copiables, POD |
| **Crate** | Une unité de compilation : une bibliothèque ou un binaire. Ce que construit `cargo`. | Un `.a` / `.so` ou un exécutable |
| **Deref coercion** (coercition par déréférencement) | `&String` devient `&str`, `&Box<T>` devient `&T` automatiquement quand une fonction le demande. | Conversion implicite, mais seulement de ce genre-là |
| **Derive** | `#[derive(Debug, Clone, PartialEq)]` demande au compilateur de générer l'implémentation du trait. | Les membres de la forme canonique générés par le compilateur, mais tu choisis lesquels |
| **Drop** | Le trait dont la méthode `drop(&mut self)` s'exécute quand une valeur sort de portée. | Destructeur |
| **DST** (dynamically sized type, type de taille dynamique) | Un type dont la taille n'est pas connue à la compilation, comme `str`, `[T]` ou `dyn Trait`. On ne l'utilise jamais que derrière un pointeur. | Un type incomplet |
| **Edition** (édition) | Une version du langage (`2015`, `2018`, `2021`, `2024`) choisie par crate. Des crates d'éditions différentes se lient ensemble. | `-std=c++98` vs `-std=c++11`, sauf qu'on peut les mélanger |
| **Fat pointer** (pointeur large) | Un pointeur plus des métadonnées : une longueur pour les slices, un pointeur de vtable pour `dyn Trait`. Large de deux mots. | Une paire `(char *, size_t)` |
| **Interior mutability** (mutabilité intérieure) | Modifier à travers un `&T` de façon contrôlée (`Cell`, `RefCell`, `Mutex`). | `mutable` |
| **Lifetime** (durée de vie) | La région de code où une référence est valide, notée `'a`. | La portée sur laquelle tu devais raisonner à la main |
| **Macro** | Du code qui écrit du code, appelé avec `!` : `println!`, `vec!`. Elle agit sur la syntaxe, pas sur le texte. | `#define`, mais hygiénique et typé |
| **Monomorphisation** | Générer une copie séparée d'une fonction générique pour chaque type concret avec lequel elle est utilisée. | Instanciation de template |
| **Move** (déplacement) | Transférer la propriété. La source est inutilisable ensuite. C'est le comportement par défaut des types non `Copy`. | `std::move` (C++11), sauf qu'ici c'est le défaut et que le compilateur vérifie |
| **NLL** (non-lexical lifetimes, durées de vie non lexicales) | Un emprunt se termine à sa dernière utilisation, pas à l'accolade fermante `}`. | aucune |
| **Orphan rule** (règle de l'orphelin) | Tu ne peux faire `impl Trait for Type` que si ta crate définit le trait ou le type. | aucune (le C++ te laisse spécialiser n'importe quoi) |
| **Owner** (propriétaire) | L'unique liaison responsable de la libération d'une valeur. | Celui qui est censé appeler `delete` |
| **Panic** (panique) | Une erreur irrécupérable : le thread se déroule (ou s'arrête) et affiche un message. | `abort()` ou une exception non attrapée |
| **Pattern** (motif) | Une forme contre laquelle on filtre : `Some(x)`, `(a, b)`, `Point { x, .. }`. Utilisé dans `let`, `match`, `if let` et les paramètres de fonctions. | aucune (les structured bindings sont du C++17) |
| **Prelude** (prélude) | Les noms importés automatiquement dans chaque fichier : `Vec`, `String`, `Option`, `Some`, `None`, `Ok`, `Err`… | Les headers que tu `#include` partout |
| **Shadowing** (masquage) | Refaire `let x = ...;` dans la même portée crée une *nouvelle* liaison qui masque l'ancienne. | Légal dans une portée intérieure en C++, mais pas dans la même portée |
| **Slice** | `&[T]` ou `&str` : une vue empruntée sur de la mémoire contiguë, stockée comme pointeur + longueur. | `(T *ptr, size_t len)` |
| **Trait** | Un ensemble de méthodes qu'un type peut implémenter. Sert au polymorphisme statique comme dynamique. | Une classe de base abstraite *et* un concept de template à la fois |
| **Trait object** (objet trait) | `dyn Trait` derrière un pointeur (`&dyn Trait`, `Box<dyn Trait>`) : aiguillé via une vtable à l'exécution. | Un `Base*` qui pointe vers un objet dérivé |
| **UB** (undefined behaviour, comportement indéfini) | Même sens qu'en C. Le Rust sûr ne peut pas en provoquer ; le code `unsafe`, si. | UB |
| **Unit** (unité) | `()` : le tuple vide. Ce que renvoie une fonction qui ne renvoie « rien ». | `void`, mais c'est une vraie valeur |
| **Unwinding** (déroulement) | Remonter la pile lors d'une panique, en exécutant `Drop` pour chaque valeur. | Le déroulement de pile des exceptions |
| **ZST** (zero-sized type, type de taille nulle) | Un type qui occupe 0 octet, comme `()` ou `struct Marker;`. Il disparaît à l'optimisation. | aucune (en C++, une classe vide prend au moins 1 octet) |
