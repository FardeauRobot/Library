# 🧠 NOTIONS — Les concepts par thème

> 🇬🇧 [English version](../../../en/cpp/notions/INDEX.md)

La couche « vue d'ensemble » : chaque fiche explique un concept proprement — modèle mental, schémas, exemples commentés, pièges. Les mots-clés ont leurs pages de zoom dans [`../lexique/`](../lexique/INDEX.md) ; la lecture guidée par les exercices se trouve dans [`../projets/`](../projets/INDEX.md).

> 🌟 **Commence ici :** [`PHILOSOPHY.md`](PHILOSOPHY.md) — les 5 piliers du C++ et l'état d'esprit pour écrire du code correct. À relire avant chaque nouveau module.

---

## 🧱 `fundamentals/` — la couche de base

| Fiche | Sujet |
|---|---|
| [`BASICS.md`](fundamentals/BASICS.md) | Syntaxe de base, unité de compilation, namespaces — le passage du C au C++. |
| [`CONTRACTS.md`](fundamentals/CONTRACTS.md) | Le modèle mental derrière `const`, `private`, `explicit` : des promesses que le compilateur fait respecter. |
| [`REFERENCE.md`](fundamentals/REFERENCE.md) | Références contre pointeurs, sémantique des lvalues. |
| [`MEMORY.md`](fundamentals/MEMORY.md) | Pile contre tas, `new`/`delete`, RAII, durée de vie, valgrind. |
| [`ALLOCATION_FAILURE.md`](fundamentals/ALLOCATION_FAILURE.md) | Quand `new` échoue — `bad_alloc` contre NULL, les entrailles d'`operator new`. |
| [`STRING.md`](fundamentals/STRING.md) | `std::string` en profondeur — SSO contre COW, croissance, la passerelle `char*`. |
| [`CMATH.md`](fundamentals/CMATH.md) | `<cmath>` — puissances, racines, trigo, arrondis ; C++98 contre C++11. |
| [`C_LIBRARY.md`](fundamentals/C_LIBRARY.md) | `<cctype>`, `<cstdlib>`, `<cstring>` — `isdigit`, `strtol`, `strcmp`… et leurs pièges. |

## 🧬 `oop/` — l'orienté objet

| Fiche | Sujet |
|---|---|
| [`ORTHODOX_CANONICAL_FORM.md`](oop/ORTHODOX_CANONICAL_FORM.md) | Les trois grands + le constructeur par défaut. L'incontournable de 42. |
| [`GETTERS_SETTERS.md`](oop/GETTERS_SETTERS.md) | Les schémas d'encapsulation. |
| [`OPERATOR_OVERLOADING.md`](oop/OPERATOR_OVERLOADING.md) | Opérateurs membres ou libres, règle de symétrie. |
| [`INHERITANCE.md`](oop/INHERITANCE.md) | Héritage public/protected/private, diamants. |
| [`POLYMORPHISM.md`](oop/POLYMORPHISM.md) | Virtual, vtables, virtuelles pures, classes abstraites. |

## ⚙️ `advanced/` — le plus costaud

| Fiche | Sujet |
|---|---|
| [`TEMPLATES.md`](advanced/TEMPLATES.md) | Templates de fonctions et de classes, spécialisation. |
| [`STL.md`](advanced/STL.md) | Conteneurs + itérateurs + algorithmes — la page carrefour. |
| [`ITERATORS.md`](advanced/ITERATORS.md) | Les itérateurs en profondeur — catégories, traits, adaptateurs, invalidation, schémas de CPP08. |
| [`ALGORITHMS.md`](advanced/ALGORITHMS.md) | Référence exhaustive de `<algorithm>`/`<numeric>`, annotée C++98. |
| [`MEMBER_FUNCTION_POINTERS.md`](advanced/MEMBER_FUNCTION_POINTERS.md) | `.*` / `->*`, tables de dispatch, le schéma de Harl. |

*Les quatre casts ont déménagé dans le lexique : [`lexique/CASTS.md`](../lexique/CASTS.md).*

## 📦 `containers/` — une page par conteneur de la STL

Modèle mental + schéma ASCII + API complète + complexité + invalidation des itérateurs, pour chacun. **Carrefour : [`containers/INDEX.md`](containers/INDEX.md)** — `vector`, `list`, `deque`, `stack`, `queue`, `priority_queue`, `set`, `multiset`, `map`, `multimap`.

## 🌊 `io-errors/` — flux et échecs

| Fiche | Sujet |
|---|---|
| [`FSTREAM_GUIDE.md`](io-errors/FSTREAM_GUIDE.md) | `ifstream`/`ofstream`/`stringstream`. |
| [`OPEN.md`](io-errors/OPEN.md) | Drapeaux et modes d'ouverture de fichiers. |
| [`STRING_FUNCTIONS.md`](io-errors/STRING_FUNCTIONS.md) | Aide-mémoire de l'API `std::string` (en profondeur : [`fundamentals/STRING.md`](fundamentals/STRING.md)). |
| [`ERROR_MANAGEMENT.md`](io-errors/ERROR_MANAGEMENT.md) | Exceptions, `try`/`catch`, garanties de sûreté. |

## 🛠️ `tooling/` — compilation et édition de liens

| Fiche | Sujet |
|---|---|
| [`MAKEFILE_CPP.md`](tooling/MAKEFILE_CPP.md) | Recettes de Makefile C++, `-Wall -Wextra -Werror -std=c++98`. |
| [`LIBRARIES.md`](tooling/LIBRARIES.md) | Bibliothèques statiques contre partagées, ordre d'édition des liens. |

---

## 🧭 Ordres de lecture suggérés

- **Début de la piscine :** `PHILOSOPHY` → `fundamentals/BASICS` → `fundamentals/MEMORY` → `oop/ORTHODOX_CANONICAL_FORM`
- **L'héritage ne passe pas :** `oop/INHERITANCE` → `oop/POLYMORPHISM` → [`lexique/VIRTUAL.md`](../lexique/VIRTUAL.md)
- **Entrée dans Mod08 / les conteneurs :** `advanced/STL` → `advanced/ITERATORS` → `containers/INDEX` → `advanced/ALGORITHMS`
