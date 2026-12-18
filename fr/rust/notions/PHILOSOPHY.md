# 🦀 La philosophie de Rust

> 🇬🇧 [English version](../../../en/rust/notions/PHILOSOPHY.md)

> **En bref.** Rust fait un pari : la plupart des bugs mémoire en C et C++ viennent de la question *qui possède cette mémoire, et qui d'autre la regarde en ce moment ?* Si le compilateur peut répondre à cette question pour chaque valeur, tu obtiens la vitesse du C **sans** ramasse-miettes **et** sans use-after-free, double free, data race ni pointeur pendant. Le prix : tu dois convaincre le compilateur, en amont.

Voir aussi : [`OWNERSHIP`](fundamentals/OWNERSHIP.md) · [`BORROWING`](fundamentals/BORROWING.md) · [`../lexique/UNSAFE_EXTERN.md`](../lexique/UNSAFE_EXTERN.md)

---

## 1. Pourquoi il existe

Rust a commencé en 2006 comme projet personnel de Graydon Hoare chez Mozilla. Mozilla l'a parrainé à partir de 2009, et la 1.0 est sortie en mai 2015. Le problème visé, c'était Firefox : des millions de lignes de C++, et des failles de sécurité qui revenaient toujours des mêmes quelques catégories.

Environ **70 % des failles de sécurité graves** dans les grosses bases de code C/C++ (le chiffre publié à la fois par Microsoft et par l'équipe Chromium de Google) sont des bugs de sûreté mémoire :

| Catégorie de bug | Tu l'as croisée dans… | Ce que fait Rust |
|---|---|---|
| Use-after-free | `delete p; p->x;` | Ne compile pas : la valeur a été déplacée ou libérée |
| Double free | Copier une classe à pointeur brut sans forme canonique | Une valeur a un seul propriétaire, donc elle est libérée exactement une fois |
| Référence pendante | Renvoyer `&local` | Rejeté par la vérification des durées de vie |
| Débordement de buffer | `tab[i]` avec `i` hors limites | L'indexation est vérifiée et panique |
| Data race | Philosophers sans mutex | Rejeté : `Send`/`Sync` + règles d'emprunt |
| Déréférencement nul | `ptr->x` sur `NULL` | Il n'y a pas de null. Utilise `Option<T>`, et tu dois le vérifier |
| Lecture non initialisée | `int x; printf("%d", x);` | Ne compile pas : toute variable doit être initialisée avant usage |

Ce qui *n'est pas* empêché : les bugs de logique, les interblocages, le débordement d'entiers en build release (il boucle ; il est vérifié en debug), les fuites via des cycles de `Rc` ou `std::mem::forget`, et tout ce que tu as mal fait dans un bloc `unsafe`.

---

## 2. Les quatre piliers

```
   ┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐  ┌──────────────────────┐
   │ 1. OWNERSHIP         │  │ 2. ZERO-COST         │  │ 3. EXPLICIT          │  │ 4. THE COMPILER      │
   │    one owner,        │  │    abstractions      │  │    over implicit     │  │    IS YOUR MENTOR    │
   │    freed at scope end│  │    compile to C speed│  │    no hidden magic   │  │    fight it early    │
   └──────────────────────┘  └──────────────────────┘  └──────────────────────┘  └──────────────────────┘
```

### Pilier 1 : l'ownership remplace à la fois `delete` et le ramasse-miettes

En C, tu fais `free` à la main. Java et Go ont un GC qui libère pour toi à l'exécution. Le C++ a le RAII : le destructeur libère en fin de portée. Rust prend le RAII et le rend **obligatoire et vérifié**. Chaque valeur a exactement un propriétaire, et quand le propriétaire sort de portée, la valeur est libérée (« dropped »). Le compilateur suit tout ça statiquement, donc sans coût à l'exécution.

C'est le problème de la forme canonique orthodoxe résolu au niveau du langage : tu n'écris jamais de constructeur de copie pour éviter un double free, parce que le comportement par défaut n'est pas du tout la copie, c'est le *déplacement*.

### Pilier 2 : des abstractions à coût nul

La règle de Bjarne Stroustrup, dont Rust hérite : *« Ce que tu n'utilises pas, tu ne le paies pas. Ce que tu utilises, tu ne pourrais pas mieux le coder à la main. »* Une chaîne d'itérateurs comme `v.iter().map(f).filter(g).sum()` compile vers la même boucle que tu aurais écrite en C. Les génériques sont monomorphisés comme les templates C++ : pas de boxing, pas de vtable, sauf si tu en demandes une avec `dyn`.

### Pilier 3 : l'explicite plutôt que l'implicite

Le C++ fait beaucoup de choses dans ton dos : conversions implicites, constructeurs de copie implicites, `this` implicite, exceptions qui peuvent sortir de n'importe quel appel. Rust te fait tout écrire :

| Implicite en C++ | Explicite en Rust |
|---|---|
| `int` → `long`, `double` → `int` | `x as i64`. Aucune conversion numérique implicite |
| Constructeur de copie appelé en silence | `.clone()` écrit en toutes lettres ; seuls les types `Copy` triviaux se copient implicitement |
| N'importe quelle fonction peut lancer | L'échec est dans le type de retour : `Result<T, E>` |
| `this` est implicite | `self` est le premier paramètre, écrit explicitement |
| Modifiable par défaut | Immuable par défaut : `mut` pour l'activer |

### Pilier 4 : le compilateur est un mentor, pas un videur

`-Wall -Wextra -Werror`, c'est la façon 42 de dire *« laisse le compilateur l'attraper »*. Rust pousse ça au maximum. Ses erreurs sont longues, ont des codes (`rustc --explain E0382`) et suggèrent généralement la correction.

La trajectoire classique d'un programmeur C++ :

```
 week 1: "the borrow checker hates me"
 week 3: "oh, that WAS a bug"
 month 2: you start designing so that ownership is obvious. Your C++ gets better too.
```

---

## 3. Rust sûr et Rust unsafe

Rust, ce sont en réalité deux langages en un :

```
 ┌─────────────────────────────────────────────┐
 │  SAFE RUST: the compiler proves memory      │
 │  safety. 99% of your code.                  │
 │   ┌─────────────────────────────────────┐   │
 │   │ unsafe { ... }: YOU promise the     │   │
 │   │ invariants hold. Raw pointers, FFI, │   │
 │   │ hardware. Small and audited.        │   │
 │   └─────────────────────────────────────┘   │
 └─────────────────────────────────────────────┘
```

`Vec`, `String` et `HashMap` sont construits avec de l'`unsafe` à l'intérieur et exposent une API sûre à l'extérieur. C'est le schéma : enfermer le danger dans une petite boîte, la vérifier à fond, et l'envelopper. Voir [`UNSAFE_EXTERN.md`](../lexique/UNSAFE_EXTERN.md).

---

## 4. À quoi sert Rust

- **Systèmes** : des parties du noyau Linux (pilotes, depuis la 6.1), Android, le noyau Windows, Firefox.
- **Infra et cloud** : AWS Firecracker (les microVM derrière Lambda), les proxys de Cloudflare, le backend de Discord.
- **Outils en ligne de commande** : `ripgrep`, `fd`, `bat`, `uv`. Rust convient bien aux petits binaires rapides.
- **WebAssembly** : Rust est l'un des langages les mieux supportés pour compiler vers Wasm.
- **Embarqué** : le Rust `no_std` tourne sur des microcontrôleurs sans OS.

---

## 5. Le changement d'état d'esprit, en un tableau

| Réflexe C++ | Réflexe Rust |
|---|---|
| « Qui supprime ça ? » | « Qui **possède** ça ? » Le propriétaire le libère ; personne d'autre n'a à y penser. |
| « Passer par `const&` pour éviter une copie » | Passe `&T`. Même idée, mais le compilateur vérifie qu'il ne peut pas pendre. |
| « Faire une hiérarchie de classes » | Fais un `enum` si l'ensemble des cas est fermé, un `trait` s'il est ouvert. |
| « Lancer une exception » | Renvoie un `Result`, propage-le avec `?`. |
| « Vérifier `NULL` » | Le type est `Option<T>`, donc tu ne peux pas oublier. |
| « Faire taire l'avertissement » | Lis l'erreur. Elle a généralement raison. |

> 🔁 Relis cette page après [`BORROWING.md`](fundamentals/BORROWING.md). Le pilier 4 aura alors beaucoup plus de sens.
