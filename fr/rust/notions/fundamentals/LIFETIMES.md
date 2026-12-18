# ⏳ Les durées de vie (lifetimes) : combien de temps une référence est valide

> 🇬🇧 [English version](../../../../en/rust/notions/fundamentals/LIFETIMES.md)

> **En bref.** Une **durée de vie** (`'a`) nomme une région de code où une référence est valide. Le compilateur les déduit presque toutes. Tu ne les écris que quand une fonction **renvoie une référence** et que le compilateur ne peut pas savoir de quelle entrée elle vient, ou quand une **struct contient une référence**. Les durées de vie ne changent pas combien de temps quoi que ce soit vit. Elles ne font que *décrire* des relations, pour que le vérificateur puisse rejeter les références pendantes.

Voir aussi : [`BORROWING.md`](BORROWING.md) · [`OWNERSHIP.md`](OWNERSHIP.md) · [`../../lexique/CONST_STATIC.md`](../../lexique/CONST_STATIC.md) (`'static`)

---

## 1. Le bug qu'elles éliminent

En C++98, ceci compile, peut-être avec un avertissement, et c'est un UB :

```cpp
const std::string& pick() {
    std::string local = "temp";
    return local;            // reference to a dead stack frame
}
```

En Rust :

```rust,compile_fail
fn pick() -> &String {       // error[E0106]: missing lifetime specifier
    let local = String::from("temp");
    &local
}
fn main() { pick(); }
```

Le compilateur demande *« cette référence emprunte **à quoi** ? »*. Il n'y a aucune entrée à laquelle emprunter, et `local` meurt à `}`, donc il n'existe aucune réponse valide. La correction : **renvoyer la valeur possédée** : `fn pick() -> String`.

---

## 2. La notation

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() >= y.len() { x } else { y }
}

fn main() {
    let a = String::from("long string");
    let res;
    {
        let b = String::from("short");
        res = longest(&a, &b);
        println!("{res}");            // OK: a and b are both alive here
    }
    // println!("{res}");             // error: `b` does not live long enough
}
```

Lis `<'a>` comme *« pour une certaine région `'a`… »*. La signature dit : *le résultat est valide tant que **les deux** entrées le sont*. Chaque appel choisit `'a` comme le **chevauchement** des deux emprunts.

```
   a: ├──────────────────────────────────────┤
   b:        ├────────────┤
  'a:        ├────────────┤   ← the overlap: res can't be used past here
```

La durée de vie fait partie du **contrat**. L'appelant n'a pas besoin de lire le corps de la fonction pour savoir combien de temps le résultat est valide.

---

## 3. L'élision : pourquoi tu ne les écris presque jamais

Le compilateur complète les durées de vie des signatures de fonctions selon trois règles :

| Règle | Effet |
|---|---|
| 1 | Chaque paramètre référence reçoit sa propre durée de vie |
| 2 | S'il y a **exactement une** durée de vie en entrée, la sortie la reçoit |
| 3 | S'il y a un `&self` ou `&mut self`, la sortie reçoit la durée de vie de `self` |

```rust
fn first_word(s: &str) -> &str {           // rule 2: output tied to s
    s.split(' ').next().unwrap_or("")
}

struct Doc { text: String }
impl Doc {
    fn title(&self, _fallback: &str) -> &str { // rule 3: output tied to self
        self.text.lines().next().unwrap_or("")
    }
}

fn main() {
    let d = Doc { text: "Title\nbody".into() };
    println!("{} {}", first_word("hi there"), d.title("x"));
}
```

`longest` avait besoin de `'a` parce qu'elle a **deux** entrées références et pas de `self`, donc aucune règle ne tranche.

---

## 4. Les structs qui contiennent des références

Une struct qui emprunte doit dire pour combien de temps, et elle ne peut pas survivre à ce qu'elle emprunte :

```rust
struct Parser<'a> {
    input: &'a str,     // borrows the input; no copy made
    pos: usize,
}

impl<'a> Parser<'a> {
    fn next_token(&mut self) -> Option<&'a str> {
        let rest = &self.input[self.pos..];
        let rest = rest.trim_start();
        if rest.is_empty() { return None; }
        let start = self.input.len() - rest.len();
        let end = rest.find(' ').map_or(self.input.len(), |i| start + i);
        self.pos = end;
        Some(&self.input[start..end])
    }
}

fn main() {
    let src = String::from("let x = 5");
    let mut p = Parser { input: &src, pos: 0 };
    while let Some(t) = p.next_token() { print!("[{t}] "); }
    println!();
}
```

C'est de l'**analyse sans copie** : les tokens sont des slices du buffer d'origine, comme des paires `char *` + longueur pointant dans une grande chaîne en C, sauf que tu ne peux pas libérer le buffer tant qu'un token pointe encore dedans.

> Conseil de débutant : pendant l'apprentissage, fais **posséder** leurs données à tes structs (`String`, pas `&str`). Les structs qui empruntent sont une optimisation à ajouter une fois la conception stabilisée.

---

## 5. `'static`

`'static` = *« valide pendant tout le programme »*.

```rust
fn greeting() -> &'static str {
    "hello"                       // string literals live in the binary: always valid
}

fn main() {
    let s: &'static str = greeting();
    let leaked: &'static mut Vec<i32> = Box::leak(Box::new(vec![1])); // deliberately never freed
    leaked.push(2);
    println!("{s} {leaked:?}");
}
```

| Tu vois | Signifie |
|---|---|
| `&'static str` | Une référence valide pour toujours (littéraux, mémoire volontairement fuitée, éléments `static`) |
| `T: 'static` (une borne) | T **ne contient aucun emprunt non statique**. `String` y satisfait, car il possède ses données ! |

`thread::spawn` exige `F: 'static`. C'est pourquoi tu fais `move` des données dans les threads. Voir [`MOVE`](../../lexique/MOVE.md).

---

## 6. Modèle mental

```
  Ownership  → who frees it
  Borrowing  → who may look at it or change it right now
  Lifetimes  → for how long a look is valid
```

Les durées de vie sont **descriptives, pas prescriptives**. Si le compilateur se plaint, tu ne peux pas corriger en ajoutant des annotations jusqu'à ce qu'il se taise. La correction : faire vivre les données plus longtemps (remonter le propriétaire d'une portée), ou cesser d'emprunter (renvoyer une valeur possédée, ou cloner).
