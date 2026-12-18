# `switch` / `case` / `default` / `break` — le branchement multiple

> 🇬🇧 [English version](../../../en/cpp/lexique/SWITCH.md)

> **En bref.** `switch (expr)` saute à l'étiquette `case` dont la constante correspond à `expr`. L'exécution continue ensuite *à travers* toutes les instructions suivantes jusqu'à un `break` ou la fin du bloc — c'est le **fall-through** (la chute), et c'est le piège qui mord tout le monde. `default:` est le repli quand rien ne correspond.

Voir aussi : [`ENUM.md`](ENUM.md) · [`BOOL.md`](BOOL.md) · [`MEMBER_FUNCTION_POINTERS.md`](../notions/advanced/MEMBER_FUNCTION_POINTERS.md) (le schéma alternatif)

---

## 1. La forme

```cpp
switch (level) {
    case 0:
        std::cout << "DEBUG"   << std::endl;
        break;
    case 1:
        std::cout << "INFO"    << std::endl;
        break;
    case 2:
        std::cout << "WARNING" << std::endl;
        break;
    case 3:
        std::cout << "ERROR"   << std::endl;
        break;
    default:
        std::cout << "unknown" << std::endl;
}
```

Lis-le ainsi : *« évalue `level` une fois, puis saute au `case` correspondant. »* Sans `break`, l'exécution continue dans le cas suivant — il n'y a aucune barrière implicite entre les cas.

---

## 2. Ce que peut être `expr`

L'expression de `switch (expr)` doit être de **type entier** (ou implicitement convertible en un type entier) :

- `int`, `short`, `long`, `char`, `bool`
- des valeurs d'`enum` (elles se convertissent en `int`)
- tout ce qui a une conversion définie par l'utilisateur vers un type entier

**Interdit en C++98 :**

- `std::string` — pas de conversion entière. C'est pourquoi l'exercice Harl utilise des tableaux parallèles de chaînes + une boucle `for`, pas un `switch`.
- `float` / `double` — l'égalité sur des flottants n'a pas de sens.
- Les types classe sans conversion entière.

```cpp
switch (std::string("hi")) { ... }     // ❌ won't compile
```

Les étiquettes `case` elles-mêmes doivent être des **expressions constantes entières** — des valeurs que le compilateur peut calculer à la compilation. Les variables ne marchent pas :

```cpp
int x = 3;
switch (n) {
    case x: ...        // ❌ x is not a constant
    case 3: ...        // ✅
    case 1 + 2: ...    // ✅ constant arithmetic
}
```

---

## 3. Le fall-through — la caractéristique déterminante

`switch` est un `goto` amélioré. Une fois l'exécution arrivée sur un `case` correspondant, elle avance à travers *chaque instruction* jusqu'à un `break`, un `return`, un `throw` ou l'accolade fermante `}`.

```cpp
switch (n) {
    case 1:
        std::cout << "one ";        // n==1 prints: "one two three "
    case 2:
        std::cout << "two ";        // n==2 prints: "two three "
    case 3:
        std::cout << "three ";      // n==3 prints: "three "
}
```

C'est **voulu** en C++ — parfois tu le veux :

```cpp
switch (level) {
    case 0:  debug();      // fall through
    case 1:  info();       // fall through
    case 2:  warning();    // fall through
    case 3:  error();      break;
    default: complainUnknown();
}
```

C'est le schéma du **filtre Harl** (CPP01 ex06) : « se plaindre à ce niveau **et à chaque niveau au-dessus** ». Le fall-through te donne le comportement en cascade gratuitement.

Mais la même caractéristique cause le bug le plus courant du C — oublier un `break`, si bien que deux cas fusionnent en silence. Les compilateurs modernes avertissent (`-Wimplicit-fallthrough` en C++17+), mais le C++98 ne te donne rien. **La discipline est ton seul filet de sécurité.**

---

## 4. `default` — le repli

`default:` est l'étiquette atteinte quand **aucun** `case` ne correspond. Elle peut apparaître n'importe où dans le switch (le compilateur s'en moque), mais par convention elle va à la fin.

```cpp
switch (c) {
    case 'y': case 'Y': accept(); break;
    case 'n': case 'N': reject(); break;
    default:            askAgain();
}
```

Si tu omets `default` et que rien ne correspond, tout le switch ne fait rien.

Note : plusieurs étiquettes `case` peuvent s'empiler sur une même instruction (`case 'y': case 'Y':` ci-dessus). Chaque étiquette n'est qu'une cible de saut ; l'instruction s'exécute une fois quand on l'atteint.

---

## 5. Vue implémentation / matériel — les tables de saut

Un `switch` sur des valeurs entières **denses et contiguës** se compile généralement en **table de saut** : un tableau d'adresses de code indexé par la valeur du switch. C'est plus rapide qu'une chaîne de `if` parce que c'est `O(1)`, pas `O(n)` :

```
  switch (level)         ──┐
                            │   table lookup
                            ▼
              level →   [ &case_0, &case_1, &case_2, &case_3 ]
                            │
                            └──▶ jmp *table[level]
```

Pour des valeurs **clairsemées** (`case 1: case 7: case 100:`) ou des intervalles non contigus, le compilateur peut se rabattre sur un arbre de comparaisons en recherche binaire, voire une chaîne de `if/else` s'il n'y a que quelques cas. Tu ne peux pas imposer une stratégie — c'est la décision de l'optimiseur.

Dans tous les cas, `switch` est au moins aussi rapide que la chaîne de `if/else` équivalente, et souvent plus. De l'optimisation *prématurée*, certes — mais un vrai gain sur les chemins critiques.

---

## 6. Portée des variables dans un switch

Tout le corps du switch est **une seule portée**. Les cas n'introduisent pas de nouvelle portée par eux-mêmes. Tu ne peux donc pas déclarer une variable dans un cas et la voir mourir avant le suivant :

```cpp
switch (n) {
    case 1:
        int x = 10;            // ⚠ this declaration is visible in case 2!
        std::cout << x;
        break;
    case 2:
        std::cout << x;        // x exists but was never initialized for this path
        break;
}
```

C'est un vrai piège. Le compilateur peut même **rejeter** le code si tu sautes par-dessus une initialisation non triviale. La correction : **entoure le cas d'accolades** pour lui donner sa propre portée :

```cpp
switch (n) {
    case 1: {
        int x = 10;
        std::cout << x;
        break;
    }
    case 2:
        std::cout << "no x here";
        break;
}
```

Prends l'habitude des `{ }` autour d'un cas à plusieurs instructions — ça ne coûte rien et ça évite le piège.

---

## 7. `switch` vs `if/else` vs tables de dispatch

Trois outils, trois zones de confort :

| Schéma | Quand le dégainer |
|---|---|
| `if/else` | Deux ou trois cas ; conditions complexes (pas juste une égalité) ; intervalles, prédicats, types mélangés. |
| `switch` | Beaucoup de cas sur une seule valeur entière/enum ; le fall-through est souhaitable ou sans danger. |
| table de dispatch | Associer une valeur (de n'importe quel type) à une *fonction*. Voir [`MEMBER_FUNCTION_POINTERS.md`](../notions/advanced/MEMBER_FUNCTION_POINTERS.md). |

L'exercice Harl est intéressant parce que **les trois** s'appliquent à différents moments :

- **ex05** utilise une table de dispatch (chaîne → méthode).
- **ex06** utilise une table de dispatch pour *trouver* l'index du niveau, puis un `switch` pour piloter la cascade de fall-through.

---

## 8. Astuces et techniques

### Associe `switch` et `enum`

L'usage le plus propre de `switch` est sur un `enum`. Le compilateur peut vérifier que tu as traité chaque énumérateur — c'est ce que fait le flag `-Wswitch` de ton Makefile :

```cpp
enum Level { DEBUG, INFO, WARNING, ERROR };

switch (lv) {
    case DEBUG:   ...; break;
    case INFO:    ...; break;
    case WARNING: ...; break;
    // case ERROR missing → -Wswitch warns
}
```

N'ajoute `default:` que si tu veux vraiment un fourre-tout ; l'omettre rend `-Wswitch` plus bavard.

### Des commentaires `// fallthrough` explicites

Quand tu veux tomber dans le cas suivant, **dis-le dans un commentaire**. Sinon, toi dans le futur (ou ton évaluateur) supposera qu'un `break` manquant est un bug :

```cpp
case 0: debug();   // fallthrough
case 1: info();    break;
```

### `break` ne sort que du `switch` (ou de la boucle) le plus proche

Un `break` dans un `switch` dans un `for` sort du `switch`, **pas** de la boucle. Si tu dois quitter la boucle depuis un cas, utilise un drapeau ou `return`/`goto` :

```cpp
for (int i = 0; i < n; ++i) {
    switch (a[i]) {
        case 0: break;           // exits the switch, NOT the for
        case 1: ...; break;
    }
    // execution continues here after the switch's break
}
```

---

## 9. Erreurs courantes

| Erreur | Résultat | Correction |
|---|---|---|
| `break` oublié | Deux cas fusionnent en silence | Ajoute `break;` ou un commentaire `// fallthrough` |
| Variable déclarée dans un cas sans `{}` | Erreur de compilation ou fuite de portée | Entoure le cas de `{ }` |
| `switch (std::string)` | « switch quantity not an integer » | Utilise des tableaux parallèles + boucle, ou `if/else` |
| Étiquette `case` non constante | « expression is not an integral constant » | Utilise un littéral ou une constante entière `const` |
| Valeurs de `case` en double | « duplicate case value » | Chaque entier ne peut étiqueter qu'un seul cas |
| `default` manquant avec `-Wswitch` sur un enum | Avertissement sur un énumérateur non traité | Ajoute le cas ou ajoute `default:` |

---

## 10. Résumé visuel

```
    switch (expr)
        │
        ▼  one evaluation
   ┌────────────────┐
   │ jump table /   │
   │ comparisons    │
   └────────────────┘
        │
        ├──▶ case A:  stmt; stmt;  ──▶ break? ─yes─▶ ┐
        │                              │             │
        │                              no            │
        │                              ▼             │
        ├──▶ case B:  stmt; stmt;  ──▶ break? ─yes─▶ │  (fall-through)
        │                                            │
        ├──▶ ...                                     │
        │                                            │
        └──▶ default: stmt;                          │
                                                     ▼
                                              exit switch
```

Les flèches qui *descendent* dans le cas suivant (quand tu oublies le `break`) sont les chemins de fall-through. La flèche qui part *à droite* depuis `break` est la seule sortie sûre.

---

## 11. Questions d'entraînement

1. Qu'affiche `switch (1) { case 1: cout << "a"; case 2: cout << "b"; default: cout << "c"; }` ?
2. Pourquoi `switch (s)` ne compile-t-il pas quand `s` est une `std::string` ?
3. Tu écris `switch (lv)` sur un `enum Level { DEBUG, INFO, WARNING, ERROR };` et tu n'en traites que trois. Avec `-Wswitch`, que se passe-t-il ?
4. Dans `for (...) switch (...) { case 0: break; }`, le `break` sort-il du `for` ?
5. Pourquoi le C++ exige-t-il des accolades autour d'un cas qui déclare une variable locale ?

<details>
<summary>Réponses</summary>

1. `"abc"` — pas de `break`, donc une fois `case 1` atteint, l'exécution tombe à travers toutes les instructions.
2. `std::string` n'a pas de conversion implicite vers un type entier ; `switch` n'accepte que des expressions entières.
3. Le compilateur avertit de l'énumérateur non traité. Avec `-Werror` (que ton Makefile active), ça devient une erreur — le programme ne compile pas tant que tu ne l'as pas traité ou ajouté `default:`.
4. Non — `break` sort du `switch` ou de la boucle englobante le plus proche. Le `switch` est plus proche, donc le `for` continue.
5. Tout le corps du `switch` partage une seule portée. Une déclaration nue peut être « sautée » si le contrôle entre par un cas ultérieur, laissant la variable dans un état indéfini. Les accolades donnent au cas sa propre portée, donc la variable ne peut pas fuir vers les autres cas.

</details>
