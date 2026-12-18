# 🛠️ Cargo : le Makefile que tu n'écris pas

> 🇬🇧 [English version](../../../../en/rust/notions/tooling/CARGO.md)

> **En bref.** `cargo` est à la fois le système de build, le gestionnaire de paquets, le lanceur de tests et le générateur de documentation de Rust. `cargo new` crée un projet, `cargo run` le compile et l'exécute, `cargo test` lance les tests, et `cargo clippy` est ton `-Wall -Wextra` sous stéroïdes. Les dépendances vont dans `Cargo.toml`, une ligne chacune. Aucun équivalent de Makefile à maintenir.

Voir aussi : [`../../lexique/MOD_USE_PUB.md`](../../lexique/MOD_USE_PUB.md) · [`../../lexique/UNSAFE_EXTERN.md`](../../lexique/UNSAFE_EXTERN.md) · Côté C++ : [`MAKEFILE_CPP.md`](../../../cpp/notions/tooling/MAKEFILE_CPP.md), [`FLAGS.md`](../../../meta/FLAGS.md)

---

## 1. Makefile ↔ Cargo

| Makefile 42 | Cargo | Remarque |
|---|---|---|
| Copier un template, éditer `NAME`/`SRCS` | `cargo new my_app` | Crée `Cargo.toml`, `src/main.rs` et un dépôt git |
| `make` / `make all` | `cargo build` | Build debug → `target/debug/my_app` |
| `make && ./my_app` | `cargo run -- arg1 arg2` | Les arguments viennent après `--` |
| `-O2` | `cargo build --release` | → `target/release/my_app` |
| `make clean` / `fclean` | `cargo clean` | Supprime `target/` |
| `make re` | `cargo clean && cargo build` | Rarement nécessaire : les builds incrémentaux sont fiables |
| `-Wall -Wextra -Werror` | Avertissements actifs par défaut ; `cargo clippy -- -D warnings` | Clippy ajoute des centaines de lints |
| `norminette` | `cargo fmt` | Formate le code au lieu de juste se plaindre |
| Dépendances de headers `-MMD -MP` | Automatique | Cargo suit lui-même l'arbre des modules |
| `make asan` | Presque inutile en code sûr ; `cargo +nightly miri test` pour l'`unsafe` | |
| libft vendorisée en sous-module | `cargo add some_crate` | Téléchargée depuis crates.io et figée dans `Cargo.lock` |
| écrire un `main.cpp` de test | `cargo test` | Les tests vivent à côté du code |
| Doxygen | `cargo doc --open` | Transforme les commentaires `///` en HTML |

---

## 2. Organisation d'un projet

```
my_app/
├── Cargo.toml        ← manifest: name, edition, dependencies
├── Cargo.lock        ← exact resolved versions (commit it for binaries)
├── src/
│   ├── main.rs       ← binary crate root (fn main)
│   ├── lib.rs        ← optional library crate root
│   └── parser.rs     ← a module, declared with `mod parser;`
├── tests/            ← integration tests (each file is its own crate)
└── target/           ← build output (gitignored automatically)
```

```toml
[package]
name = "my_app"
version = "0.1.0"
edition = "2024"          # language edition: like -std=, but set per crate

[dependencies]
rand = "0.9"              # semver: any compatible 0.9.x

[profile.release]
opt-level = 3
debug = true              # keep symbols in release builds (for perf/lldb)
```

---

## 3. La boucle quotidienne

```sh
cargo new sandbox && cd sandbox   # scratch project for trying out snippets
cargo run                         # build + run
cargo check                       # type-check only, much faster than build: use it constantly
cargo clippy                      # lints: "you could write this more simply…"
cargo fmt                         # format everything
cargo test                        # run all #[test] functions
rustc --explain E0382             # a long explanation of any error code
```

`cargo check` est la commande que tu lanceras le plus. Il fait toute la vérification des emprunts sans générer de code, donc les erreurs de compilation apparaissent en une seconde environ.

---

## 4. Les tests vivent à côté du code

```rust
pub fn add(a: i32, b: i32) -> i32 { a + b }

#[cfg(test)]                      // only compiled for `cargo test`
mod tests {
    use super::*;

    #[test]
    fn adds() {
        assert_eq!(add(2, 2), 4);
    }

    #[test]
    #[should_panic]
    fn index_out_of_bounds_panics() {
        let v: Vec<i32> = Vec::new();
        let _ = v[0];
    }
}
```

Aucun framework à installer, aucun binaire de test séparé à écrire. `assert_eq!` affiche les deux valeurs en cas d'échec. Les exemples de code dans les commentaires de documentation `///` sont aussi compilés et exécutés comme tests, donc la documentation ne peut pas dériver du code.

---

## 5. Gestion de la chaîne d'outils : `rustup`

```sh
rustup update                  # update stable
rustup toolchain install nightly
cargo +nightly miri test       # use a toolchain for one command
rustup component add clippy rustfmt
rustup doc --book              # "The Rust Programming Language", offline
```

Rust publie une nouvelle version stable **toutes les 6 semaines**. Les éditions (2015, 2018, 2021, 2024) sont les changements plus importants, à activer volontairement, et une crate garde l'édition qu'elle déclare, donc le vieux code continue de compiler.

---

## 6. Où apprendre ensuite

| Ressource | Ce que c'est |
|---|---|
| `rustup doc --book` | *The Rust Programming Language* : le livre officiel, gratuit et hors ligne |
| [Rustlings](https://github.com/rust-lang/rustlings) | De petits exercices où tu corriges des erreurs de compilation. Très dans l'esprit de la piscine 42 |
| *Rust for C++ Programmers* / *Rust by Example* | Par l'exemple d'abord, adapté à ton bagage |
| `rustc --explain EXXXX` | Chaque code d'erreur est accompagné d'un essai |
