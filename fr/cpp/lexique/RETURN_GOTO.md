# `return` / `goto` — sortir plus tôt

> 🇬🇧 [English version](../../../en/cpp/lexique/RETURN_GOTO.md)

> **En bref.** `return` termine la fonction courante, rend une valeur à l'appelant et — point crucial en C++ — **les destructeurs de toutes les locales s'exécutent** en sortant. `goto` saute vers une étiquette dans la même fonction ; il existe toujours en C++98, et tu n'en écriras pour ainsi dire jamais.

Voir aussi : [`LOOPS.md`](LOOPS.md) · [`TRY_CATCH_THROW.md`](TRY_CATCH_THROW.md) · [`VOID.md`](VOID.md)

---

## 1. `return`

```cpp
int abs(int x) {
    if (x < 0)
        return -x;      // early return — done, exit now
    return x;
}

void log(const std::string& s) {
    if (s.empty())
        return;         // void functions: bare return
    std::cout << s << std::endl;
}
```

Ce qui se passe vraiment au `return` :

```
   return expr;
      │
      ├─ 1. expr is evaluated (maybe copied into the return slot)
      ├─ 2. destructors of locals run, reverse order of creation
      └─ 3. control jumps back to the caller
```

L'étape 2 est la différence du C++ : grâce au RAII, un `return` anticipé **ne peut pas faire fuir** les ressources gérées sur la pile. C'est pourquoi le dogme du « point de sortie unique » hérité du C compte moins ici.

## 2. Style à retour anticipé (clauses de garde)

```cpp
int process(File& f) {
    if (!f.isOpen())   return ERR_CLOSED;   // guards first,
    if (f.empty())     return 0;            // flat and readable
    // happy path, unindented
    return doWork(f);
}
```

## 3. Pièges

**Renvoyer une référence/un pointeur vers une locale** — la locale meurt à `}`, l'appelant reçoit un cadavre :

```cpp
std::string& bad() {
    std::string s = "hi";
    return s;            // 💥 dangling reference — UB
}
```

**Un chemin sans `return`** — UB, pas une erreur par défaut. `-Werror` + `-Wall` le rendent fatal. Un [`switch`](SWITCH.md) sur un enum avec tous les cas + sans `default` aide `-Wswitch` à prouver la couverture.

**`return` dans `main`** : `return 0;` = succès. Atteindre le `}` de `main` sans `return` est légal (`return 0` implicite) — mais le style 42 l'écrit explicitement.

## 4. `goto` — la pièce de musée

```cpp
    if (err1) goto cleanup;
    ...
cleanup:
    close(fd);
```

C'est l'idiome **C** pour centraliser le nettoyage. En C++, le destructeur fait ce travail automatiquement — le RAII a remplacé `goto cleanup`. Usage restant, légal mais rare : sortir de boucles profondément imbriquées, et même là une fonction + `return` est plus propre.

Règles si tu en croises un : même fonction uniquement, impossible de sauter par-dessus l'initialisation d'un objet doté d'un constructeur (erreur de compilation), et c'est interdit par la plupart des guides de style, y compris tout ce qui gravite autour de 42.

> **Modèle mental :** `return` = sortir par la porte d'entrée, les destructeurs te serrent la main au passage. `goto` = sortir par la fenêtre ; le C++ les a presque toutes murées.
