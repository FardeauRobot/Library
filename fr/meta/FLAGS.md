# 🚩 Flags du compilateur — référence pour la piscine C++

> 🇬🇧 [English version](../../en/meta/FLAGS.md)

Un catalogue pratique des flags de compilation à connaître pour la piscine C++ de 42. Classés selon **ce que chaque flag t'apporte**, avec la justification, le compromis, et l'endroit où chacun vit dans les templates du dépôt.

> **Base par défaut (dans `templates/cpp/{minimal,basic,complete}/Makefile`) :**
> ```make
> CXXFLAGS = -Wall -Wextra -Werror -Wswitch \
>            -Wpedantic -Wshadow -Wnon-virtual-dtor -Wold-style-cast \
>            -std=c++98 -MMD -MP
> ```

---

## 🟢 Niveau 0 — les non négociables (toujours activés)

| Flag | Ce qu'il fait | Pourquoi il est obligatoire à 42 |
|---|---|---|
| `-Wall` | Active une sélection d'avertissements courants. | Exigé par le sujet. |
| `-Wextra` | Active un second niveau d'avertissements moins courants. | Exigé par le sujet. |
| `-Werror` | Transforme chaque avertissement en erreur — la compilation refuse de produire un binaire tant que *quoi que ce soit* n'est pas traité. | Exigé par le sujet. **Le flag le plus utile de tous.** Sans lui, les avertissements pourrissent. |
| `-std=c++98` | Verrouille le standard du langage sur C++98. | Exigé par le sujet. À coupler avec `-Wpedantic` pour le faire respecter. |

---

## 🟡 Niveau 1 — ajoutés par défaut dans les templates du dépôt

Ce sont les **avertissements les plus rentables que le sujet n'exige pas strictement**. Ils attrapent de vrais bugs que tu écriras pendant cette piscine.

### `-Wswitch`
**Attrape :** un `switch` sur un enum où il manque un cas.
**Pourquoi c'est utile :** quand tu ajoutes une nouvelle valeur à un enum (par ex. un nouveau `LogLevel`), le compilateur te montre chaque `switch` que tu as oublié de mettre à jour. Indispensable pour l'exercice Harl (CPP01) et tout code de machine à états.
**Coût :** ~0. Aucun faux positif.

### `-Wpedantic`
**Attrape :** tout ce qui n'est pas du C++98 standard pur — extensions du compilateur, GNU-ismes, initialiseurs désignés, fonctionnalités C++11+ glissées par accident (`auto`, `for` sur intervalle, `nullptr`, `=default`, …).
**Pourquoi c'est utile :** ta contrainte dure, c'est le C++98. Apple Clang accepte le C++11+ même avec `-std=c++98` tant que `-Wpedantic` n'est pas activé. Ce flag est le seul à hurler quand tu dérives.
**Coût :** se plaint parfois de quelque chose dont tu ignorais que c'était une extension (macros variadiques, `long long`, …). Dans ce cas, tu veux en général corriger le code, pas faire taire l'avertissement.

### `-Wshadow`
**Attrape :** une variable locale, un paramètre ou un membre qui porte le même nom qu'un autre dans une portée englobante.
**Pourquoi c'est utile :** le piège 42 classique, c'est
```cpp
ScavTrap::ScavTrap(std::string name) : _name(name) {
    std::string name = "default";   // ← shadows the parameter
}
```
ou
```cpp
for (int i = 0; i < n; i++) {
    for (int i = 0; i < m; i++) { … }  // ← inner i shadows outer
}
```
Silencieux avec `-Wall -Wextra`. Bruyant avec `-Wshadow`.
**Coût :** un peu agaçant dans les listes d'initialisation des membres quand le paramètre porte volontairement le même nom que le membre, sans préfixe `_`. Solution : utilise vraiment le préfixe `_`.

### `-Wnon-virtual-dtor`
**Attrape :** une classe avec des fonctions virtuelles mais un destructeur non virtuel.
**Pourquoi c'est critique à partir de CPP03 :** si tu fais `delete basePtr;` et que le destructeur n'est pas virtuel, le destructeur de la classe dérivée est **sauté**. Résultat : membres qui fuient, ressources jamais libérées, et un rapport valgrind sur lequel tu passeras une heure.
**Coût :** aucun dans une hiérarchie d'héritage bien formée.
**Voir aussi :** [`cpp/oop/INHERITANCE.md`](../cpp/notions/oop/INHERITANCE.md), [`cpp/oop/POLYMORPHISM.md`](../cpp/notions/oop/POLYMORPHISM.md).

### `-Wold-style-cast`
**Attrape :** tout cast à la C `(T)x` à la place des alternatives C++ (`static_cast`, `const_cast`, `reinterpret_cast`, `dynamic_cast`).
**Pourquoi c'est utile :** le sujet veut explicitement que tu utilises les casts C++. Les casts à la C sont dangereux car ils combinent silencieusement les quatre opérations de cast — `(T*)p` réinterprétera sans broncher un pointeur comme un autre type alors que tu voulais un upcast poli.
**Coût :** t'oblige à expliciter ton intention à chaque cast. C'est justement le but.
**Voir aussi :** [`cpp/advanced/CASTS.md`](../cpp/lexique/CASTS.md).

---

## 🟠 Niveau 2 — utiles mais selon la situation

À activer à la main sur un exercice que tu veux comprendre en profondeur. Sans doute trop bavards pour rester activés en permanence.

### `-Wconversion`
**Attrape :** les conversions implicites avec perte, par ex. `float → int`, `int → short`, `size_t → int`.
**Exemple qu'il m'aurait évité :** dans `RemakeCPP02/ex02`, j'avais `m_raw = roundf(nb * 256);` — `roundf` renvoie un `float`, l'affecter à un `int` est une conversion implicite avec perte. `-Wall -Wextra` ne dit rien ; `-Wconversion` le signale. La correction : `static_cast<int>(roundf(…))`.
**Pourquoi c'est didactique :** tu comprendras vraiment les règles de conversion implicite du C++ après un tour douloureux avec ce flag.
**Compromis :** peut être bavard sur du code existant. À utiliser de préférence sur un exercice neuf.

### `-Wfloat-equal`
**Attrape :** `==` ou `!=` entre des valeurs flottantes.
**Pourquoi :** l'égalité de flottants n'est presque jamais ce que tu veux — `0.1 + 0.2 != 0.3`. Utilise une comparaison avec epsilon.
**Pertinence :** le `Fixed` de CPP02, tout code de géométrie/physique.

### `-Woverloaded-virtual`
**Attrape :** une classe dérivée déclare une fonction du même nom qu'une virtuelle de la base mais avec une signature différente — elle *masque* silencieusement la version de base au lieu de la redéfinir.
**Pourquoi c'est critique à partir de CPP04 :** sans `override` (qui n'existe pas en C++98), c'est ta seule ligne de défense contre le bug « j'ai oublié de faire correspondre la signature ».

### `-Wundef`
**Attrape :** `#if FOO` où `FOO` n'a jamais été défini — traité silencieusement comme 0.
**Pourquoi :** les noms de macro mal tapés (`#if DEBG` au lieu de `#if DEBUG`) compilent sans problème et prennent silencieusement la mauvaise branche.

---

## 🔵 Niveau 3 — builds de débogage

Sur une cible séparée pour que les builds de production restent rapides. Déjà branchés dans `make debug` et `make asan` dans les templates du dépôt.

| Flag | Rôle |
|---|---|
| `-g3` | Informations de débogage maximales — noms de variables, définitions de macros, tables de lignes source. Nécessaire pour toute session gdb/lldb correcte. |
| `-O0` | Aucune optimisation. Les cadres de pile, les variables et l'ordre d'exécution restent là où tu les attends — indispensable pour avancer pas à pas ou lire des traces valgrind. |
| `-fsanitize=address` | **ASan** — attrape heap-use-after-free, double free, débordements de tampon sur le tas/la pile, fuites (sous Linux + macOS récent). Coût à l'exécution ~2×. |
| `-fsanitize=undefined` | **UBSan** — attrape le dépassement signé, le déréférencement nul, les casts invalides, les erreurs de décalage. Coût à l'exécution négligeable. |
| `-fno-omit-frame-pointer` | Garde le registre de pointeur de cadre actif pour que les traces de pile sous sanitizers / profileurs restent lisibles. |

> **Pourquoi à la fois `ASan` et `valgrind` ?** Ils attrapent des ensembles de bugs qui se recoupent sans être identiques. Lance les deux. ASan est plus rapide et donne des rapports plus clairs pour ce qu'il voit ; valgrind voit quelques choses qu'ASan ne voit pas (lectures non initialisées via `--track-origins=yes`, par exemple).

---

## 🟣 Niveau 4 — système de build, pas vraiment des avertissements

| Flag | Rôle |
|---|---|
| `-MMD` | Génère un fichier `.d` à côté de chaque `.o`, listant les dépendances aux headers. |
| `-MP` | Ajoute une cible phony pour chaque header — évite les erreurs « no rule to make target X.hpp » si tu supprimes un header. |
| `-I include` | Ajoute `include/` au chemin de recherche des headers. Utilisé dans les templates `basic` / `complete` qui ont un dossier `include/`. |

Le duo `-MMD -MP` plus une ligne `-include $(DEPS)` dans le Makefile, c'est ce qui fait que `make` recompile un `.cpp` quand un de ses headers change. Sans ça, `make` ne suit que les arêtes `.cpp` → `.o` et tu obtiens des builds périmés.

---

## ⛔ Ce qu'il ne **faut pas** activer

| Flag | Pourquoi l'éviter |
|---|---|
| `-Weverything` | Clang uniquement. Active littéralement tous les avertissements, y compris des avertissements contradictoires entre eux. Utile pour **parcourir** la liste à la recherche d'un flag dont tu as oublié le nom ; jamais pour compiler. |
| `-O3` / `-O2` (pour la piscine) | Inutile — les exercices ne sont pas limités par la performance — et ça désactive une partie des infos de débogage. Tu veux des backtraces **lisibles**, pas de la vitesse. |
| `-fpermissive` | Fait l'inverse de ce que tu veux : rétrograde des erreurs en avertissements. À éviter. |
| `--no-verify` *(git, pas le compilateur — inclus par symétrie)* | Saute les hooks pre-commit. Si un hook échoue, corrige le problème de fond. |

---

## 🧪 Expérience rapide — voir un avertissement en action

Pour voir ce que fait un flag précis, le plus rapide est un mini fichier de test :

```sh
# create a 4-line test that demonstrates a narrowing conversion
cat > /tmp/test.cpp <<'EOF'
int main() { int x = 1.5f; return x; }
EOF

# stock flags — silent
c++ -Wall -Wextra -Werror -std=c++98 /tmp/test.cpp -o /tmp/test
# strict flags — error
c++ -Wall -Wextra -Werror -Wconversion -std=c++98 /tmp/test.cpp -o /tmp/test
```

Utilise ce schéma chaque fois que tu te demandes *« qu'est-ce que `-Wxxx` attraperait ? »* — écris le plus petit programme qui le déclenche, active/désactive le flag, compare.

---

## 🔗 Liens

- [`meta/IMPROVEMENT.md`](IMPROVEMENT.md) — checklist d'améliorations pour tout le dépôt (finitions des templates, notes manquantes).
- [`cpp/tooling/MAKEFILE_CPP.md`](../cpp/notions/tooling/MAKEFILE_CPP.md) — recette complète du Makefile, pas à pas.
- [`cpp/advanced/CASTS.md`](../cpp/lexique/CASTS.md) — pourquoi `-Wold-style-cast` compte, en détail.
- [`cpp/oop/INHERITANCE.md`](../cpp/notions/oop/INHERITANCE.md) / [`POLYMORPHISM.md`](../cpp/notions/oop/POLYMORPHISM.md) — pourquoi `-Wnon-virtual-dtor` compte à partir de CPP03.
