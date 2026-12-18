# `if` / `else` — branchement conditionnel

> 🇬🇧 [English version](../../../en/cpp/lexique/IF_ELSE.md)

> **En bref.** `if (condition)` exécute l'instruction/le bloc suivant quand la condition se convertit en `true`. `else` attrape l'autre chemin. Enchaîne avec `else if`. La condition est **n'importe quelle expression convertible en `bool`** — et c'est là que se cachent les bugs.

Voir aussi : [`SWITCH.md`](SWITCH.md) · [`BOOL.md`](BOOL.md) · [`LOOPS.md`](LOOPS.md)

---

## 1. La forme

```cpp
if (hp <= 0) {
    std::cout << "dead" << std::endl;
} else if (hp < 20) {
    std::cout << "critical" << std::endl;
} else {
    std::cout << "fine" << std::endl;
}
```

```
        condition ──true──►  branch A
            │
          false
            ▼
        else if ──true──►  branch B
            │
          false
            ▼
          else  ─────────►  branch C
```

Exactement **une** branche s'exécute. Les conditions sont testées de haut en bas ; le premier `true` gagne.

## 2. Ce qui compte comme vrai

Toute valeur arithmétique non nulle, tout pointeur non nul. `0`, `0.0` et les pointeurs nuls valent `false`.

```cpp
int *p = ft_find(x);
if (p)          // idiomatic: "p is not null"
    use(*p);
```

## 3. Les pièges classiques

**`=` au lieu de `==`** — une affectation dans une condition compile et c'est presque toujours un bug :

```cpp
if (x = 5)      // 💥 assigns 5, always true
if (x == 5)     // ✅ compares
```
`-Wall` l'attrape (`-Wparentheses`). `-Werror` la rend fatale — une des raisons pour lesquelles 42 impose ces flags.

**Le `else` pendant** — `else` se lie au `if` **le plus proche**, pas à celui que suggère ton indentation :

```cpp
if (a)
    if (b) f();
else g();       // 💥 belongs to `if (b)` despite the indent
```
Remède : toujours des accolades quand tu imbriques.

**Accolades manquantes + ligne ajoutée** :

```cpp
if (err)
    log(err);
    return 1;   // 💥 runs unconditionally — indentation lies
```

## 4. Le ternaire `?:`

Un `if/else` qui est une **expression** — il produit une valeur. Acceptable en C++ (seule la norminette du C l'interdit).

```cpp
int max = (a > b) ? a : b;
std::cout << (ok ? "yes" : "no");
```

Utilise-le pour un *choix de valeur*, jamais pour un *choix d'action* — les effets de bord dans un ternaire se lisent très mal.

## 5. Astuces

- Teste d'abord le cas d'erreur/limite et sors tôt — le chemin heureux reste sans indentation.
- Tu compares une variable à une constante ? `if (x == 42)`. Plusieurs constantes sur une même variable ? Pense à [`switch`](SWITCH.md).
- Une longue chaîne de `else if` qui aiguille selon le *type* est un mauvais signe — c'est le rôle de [`virtual`](VIRTUAL.md).
