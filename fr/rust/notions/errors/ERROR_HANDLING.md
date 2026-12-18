# 🚨 Gestion des erreurs : pas d'exceptions, juste des valeurs

> 🇬🇧 [English version](../../../../en/rust/notions/errors/ERROR_HANDLING.md)

> **En bref.** Rust n'a **pas d'exceptions**. Une fonction qui peut échouer renvoie `Result<T, E>` (`Ok(valeur)` ou `Err(erreur)`), et une valeur qui peut être absente est un `Option<T>`. L'opérateur `?` propage une erreur à l'appelant en un caractère. `panic!` est réservé aux **bugs** (invariants brisés), pas aux échecs attendus. Dans tous les cas, la possibilité d'échec est **dans le type**.

Voir aussi : [`../../lexique/ENUM.md`](../../lexique/ENUM.md) · [`../../lexique/MATCH.md`](../../lexique/MATCH.md) · Côté C++ : [`ERROR_MANAGEMENT.md`](../../../cpp/notions/io-errors/ERROR_MANAGEMENT.md), [`TRY_CATCH_THROW.md`](../../../cpp/lexique/TRY_CATCH_THROW.md)

---

## 1. C, C++ et Rust

| | C | C++98 | Rust |
|---|---|---|---|
| Mécanisme | `return -1;` + `errno` | `throw` / `try` / `catch` | `return Err(e);` |
| Visible dans la signature ? | Non (convention) | Non (une spécification `throw()` est à peine vérifiée) | **Oui** : `-> Result<T, E>` |
| Peut-on l'ignorer ? | Facilement | Facilement : elle se propage toute seule | Avertissement : `unused Result that must be used` |
| Propagation | `if (r < 0) return r;` à la main | Automatique et invisible | `?` : automatique et **visible** |
| Coût quand rien n'échoue | Nul | ~nul (déroulement par tables) | Nul (c'est une valeur de retour) |
| Coût en cas d'échec | Faible | Élevé (déroulement) | Faible (un branchement) |

Rust reprend le **les erreurs sont des valeurs de retour** du C, y ajoute le **tu ne peux pas les oublier** du C++, et rend le tout concis à écrire avec `?`.

---

## 2. `Result` et `?`

```rust
use std::num::ParseIntError;

fn parse_pair(s: &str) -> Result<(i32, i32), ParseIntError> {
    let mut it = s.split(',');
    let a = it.next().unwrap_or("").trim().parse::<i32>()?;  // on Err: return it right away
    let b = it.next().unwrap_or("").trim().parse::<i32>()?;
    Ok((a, b))
}

fn main() {
    match parse_pair("3, 4") {
        Ok((a, b)) => println!("sum = {}", a + b),
        Err(e) => println!("error: {e}"),
    }
    match parse_pair("3, x") {
        Ok(p) => println!("{p:?}"),
        Err(e) => println!("error: {e}"),     // invalid digit found in string
    }
}
```

Ce que fait `?` :

```
  let a = expr?;
      ≡
  let a = match expr {
      Ok(v)  => v,
      Err(e) => return Err(e.into()),   // .into() converts to the function's error type
  };
```

Ça marche aussi sur `Option` dans les fonctions qui renvoient un `Option` : un `None` fait renvoyer `None` à la fonction.

---

## 3. Ton propre type d'erreur

Le remplacement idiomatique d'une hiérarchie d'exceptions C++ est un **enum**, pas un arbre de classes :

```rust
use std::fmt;

#[derive(Debug)]
enum BureauError {
    GradeTooHigh(u8),
    GradeTooLow(u8),
}

impl fmt::Display for BureauError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            BureauError::GradeTooHigh(g) => write!(f, "grade {g} is too high"),
            BureauError::GradeTooLow(g) => write!(f, "grade {g} is too low"),
        }
    }
}

impl std::error::Error for BureauError {}   // makes it a "real" error type

#[derive(Debug)]
struct Bureaucrat { name: String, grade: u8 }

impl Bureaucrat {
    fn new(name: &str, grade: u8) -> Result<Self, BureauError> {   // CPP05, reborn
        match grade {
            0 => Err(BureauError::GradeTooHigh(grade)),
            151.. => Err(BureauError::GradeTooLow(grade)),
            _ => Ok(Bureaucrat { name: name.into(), grade }),
        }
    }
    fn promote(&mut self) -> Result<(), BureauError> {
        if self.grade == 1 { return Err(BureauError::GradeTooHigh(0)); }
        self.grade -= 1;
        Ok(())
    }
}

fn main() {
    for g in [0, 42, 200] {
        match Bureaucrat::new("Bob", g) {
            Ok(b) => println!("{} hired at {}", b.name, b.grade),
            Err(e) => println!("rejected: {e}"),
        }
    }
    let mut top = Bureaucrat::new("Ann", 1).unwrap();
    if let Err(e) = top.promote() { println!("{e}"); }
}
```

Compare avec le `GradeTooHighException : public std::exception` de CPP05 et son `what()`. L'enum est la hiérarchie, `Display` joue le rôle de `what()`, et chaque appelant *voit* dans la signature que `new` peut échouer.

---

## 4. `panic!` : pour les bugs

```rust
fn main() {
    let v = vec![1, 2, 3];
    let r = std::panic::catch_unwind(|| v[10]);  // catching is possible, but not for control flow
    println!("panicked: {}", r.is_err());
}
```

| Utilise `Result` quand… | Utilise `panic!` quand… |
|---|---|
| L'échec est **attendu** (mauvaise entrée, fichier absent, erreur réseau) | C'est un **bug** : un invariant est brisé (« ça ne peut pas arriver ») |
| L'appelant peut y faire quelque chose | Personne ne peut raisonnablement récupérer |
| Tu écris une bibliothèque | Prototypes, tests, `main` de petits outils |

Une panique déroule le thread (en exécutant chaque `Drop`, comme le déroulement de pile du C++) et affiche un message. L'indexation hors limites, le débordement d'entiers en build debug, `unwrap()` sur `None`, et les `panic!`/`unreachable!`/`todo!` explicites paniquent tous.

---

## 5. `unwrap` et compagnie

| Méthode | Sur `None` / `Err` | Quand l'utiliser |
|---|---|---|
| `.unwrap()` | panique avec un message générique | Tests, prototypes |
| `.expect("pourquoi ça ne peut pas échouer")` | panique avec **ton** message | Quand tu *sais* que ça ne peut pas échouer. Dis pourquoi |
| `.unwrap_or(default)` | Renvoie la valeur par défaut | Une solution de repli sensée existe |
| `.unwrap_or_else(\|\| compute())` | Appelle la closure | Le repli est coûteux à construire |
| `.unwrap_or_default()` | `T::default()` | 0, "", un Vec vide |
| `?` | Propage | Dans une fonction qui renvoie `Result` ou `Option` |
| `.ok()` / `.ok_or(err)` | Convertit `Result` ↔ `Option` | Changer de « langage d'échec » |
| `.map(f)` / `.and_then(f)` | Transforme la valeur de succès | Enchaîner sans `match` |

```rust
fn main() {
    let port: u16 = std::env::var("PORT").ok()
        .and_then(|s| s.parse().ok())
        .unwrap_or(8080);                        // webserv-style config fallback
    let n: i32 = "12".parse().expect("literal is a valid number");
    println!("{port} {n}");
}
```

---

## 6. `main` peut renvoyer un `Result`

```rust
use std::fs;

fn main() -> Result<(), Box<dyn std::error::Error>> {   // any error type fits in the Box
    let text = fs::read_to_string("Cargo.toml").unwrap_or_default();
    let first: i32 = "7".parse()?;                        // ? works in main too
    println!("{} bytes, {first}", text.len());
    Ok(())
}
```

Si `main` renvoie `Err`, le programme affiche l'erreur et se termine avec le code 1. `Box<dyn Error>` est le type « n'importe quelle erreur » rapide pour les binaires. Pour de vrais projets, les crates `anyhow` (applications) et `thiserror` (bibliothèques) suppriment le code répétitif.
