# `move` : des closures qui prennent la propriété

> 🇬🇧 [English version](../../../en/rust/lexique/MOVE.md)

> **En bref.** Les closures (`|x| x + 1`) capturent les variables qui les entourent, et par défaut elles les **empruntent** le plus légèrement possible. Écrire `move |x| …` fait **prendre la propriété** de tout ce que la closure capture. Tu en as besoin quand la closure survit à la portée courante, généralement parce que tu lances un thread ou que tu renvoies la closure.

Voir aussi : [`../notions/fundamentals/OWNERSHIP.md`](../notions/fundamentals/OWNERSHIP.md) · [`FN.md`](FN.md) · [`TRAIT_DYN.md`](TRAIT_DYN.md)

---

## 1. Pont C/C++

Le C++98 n'a pas de closures. Ce qui s'en rapproche le plus est un **foncteur**, une classe qui contient des copies ou des références plus un `operator()`. Une lambda du C++11 repose sur la même idée :

| Lambda C++11 | Closure Rust |
|---|---|
| `[&](int x){ return x + n; }` | `\|x\| x + n` (emprunte `n`, le défaut) |
| `[=](int x){ return x + n; }` | `move \|x\| x + n` (déplace `n` dedans ; pour les types `Copy`, c'est une copie) |
| `[&]` qui capture une locale qui meurt ensuite | **Ne compile pas.** Les durées de vie attrapent la référence pendante |
| `std::function<int(int)>` | `Box<dyn Fn(i32) -> i32>` |

La « sémantique de déplacement » existe aussi comme idée générale : en Rust, **toute** affectation ou tout passage par valeur d'un type non `Copy` est un déplacement. Le mot-clé `move` ne concerne que les closures. Voir [`OWNERSHIP`](../notions/fundamentals/OWNERSHIP.md).

---

## 2. Capture par défaut vs `move`

```rust
fn main() {
    let name = String::from("ferris");

    let greet = || println!("hi {name}");   // borrows name (&String)
    greet();
    println!("still mine: {name}");          // fine: only borrowed

    let own = move || println!("bye {name}"); // name is MOVED into the closure
    own();
    // println!("{name}");                    // error[E0382]: borrow of moved value
}
```

La closure choisit la capture la plus légère qui fonctionne : `&` si elle ne fait que lire, `&mut` si elle modifie, et par valeur si elle consomme. `move` force la capture par valeur pour tout ce qu'elle capture.

---

## 3. Quand tu as besoin de `move`

### Les threads

```rust
use std::thread;

fn main() {
    let data = vec![1, 2, 3];
    let handle = thread::spawn(move || {       // without `move`: error[E0373]
        let sum: i32 = data.iter().sum();      // the thread might outlive main's stack frame
        sum
    });
    println!("{}", handle.join().unwrap());
}
```

C'est la catégorie de bugs de Philosophers : un thread qui garde un pointeur vers un cadre de pile déjà terminé. En C, tu devais faire attention à la main. Rust refuse de compiler sauf si les données sont déplacées dedans, ou partagées via `Arc`.

### Renvoyer une closure

```rust
fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n      // n would die when make_adder returns, so it has to be moved
}

fn main() {
    let add5 = make_adder(5);
    println!("{}", add5(10));
}
```

---

## 4. Les trois traits de closures

| Trait | La closure… | Peut être appelée |
|---|---|---|
| `Fn` | ne fait que lire ce qu'elle a capturé | autant de fois qu'on veut, même en parallèle |
| `FnMut` | modifie ce qu'elle a capturé | plusieurs fois, mais a besoin de `&mut` |
| `FnOnce` | consomme ce qu'elle a capturé | **une seule fois** |

```rust
fn main() {
    let mut count = 0;
    let mut inc = || count += 1;         // FnMut
    inc();
    inc();
    println!("{count}");

    let s = String::from("gone");
    let consume = move || s;             // FnOnce: returns the String it owns
    let back = consume();
    println!("{back}");
    // consume();                        // error: closure cannot be invoked more than once
}
```

`move` décide **comment les choses sont capturées**, et `Fn` / `FnMut` / `FnOnce` décrivent **ce que le corps en fait**. Ce sont deux questions distinctes. Une closure `move` qui ne fait que lire reste `Fn`.

---

## 5. Sous le capot

Une closure est une struct anonyme qui contient ses captures, avec la méthode d'appel implémentée dessus. C'est un foncteur C++, généré pour toi :

```
 move |x| x + n        ≈   struct __closure { n: i32 }
                           impl Fn(i32) -> i32 for __closure { fn call(&self, x) { x + self.n } }
```

Chaque closure a son propre type unique. C'est pourquoi on passe les closures en `impl Fn(...)` ou via un générique `F: Fn(...)`, monomorphisé et à coût nul, ou en `Box<dyn Fn(...)>`, qui passe par une vtable.
