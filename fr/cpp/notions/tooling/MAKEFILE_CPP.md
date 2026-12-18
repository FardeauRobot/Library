# Les Makefiles pour le C++ — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/tooling/MAKEFILE_CPP.md)

> **Zoom sur les mots-clés :** [`INLINE`](../../lexique/INLINE.md) · [`EXTERN`](../../lexique/EXTERN.md) · [`STATIC`](../../lexique/STATIC.md)

Les modules CPP de 42 attendent tous la même forme de Makefile : une cible binaire, `clean`, `fclean`, `re`, des flags stricts, et pas de réédition de liens quand rien n'a changé. Ce guide montre le schéma, explique chaque morceau, et couvre les bizarreries qui surgissent en compilant du C++ (templates, suivi des dépendances, comptabilité des headers).

---

## Table des matières

1. [Le Makefile C++ canonique de 42](#1.%20Le%20Makefile%20C%2B%2B%20canonique%20de%2042)
2. [Les flags expliqués](#2.%20Les%20flags%20expliqués)
3. [Comment `make` décide de recompiler](#3.%20Comment%20make%20décide%20de%20recompiler)
4. [Les quatre règles obligatoires](#4.%20Les%20quatre%20règles%20obligatoires)
5. [Suivi des dépendances aux headers](#5.%20Suivi%20des%20dépendances%20aux%20headers)
6. [Pourquoi les templates cassent les Makefiles naïfs](#6.%20Pourquoi%20les%20templates%20cassent%20les%20Makefiles%20naïfs)
7. [Les fichiers objets dans un dossier de build](#7.%20Les%20fichiers%20objets%20dans%20un%20dossier%20de%20build)
8. [Règles à motif et variables automatiques](#8.%20Règles%20à%20motif%20et%20variables%20automatiques)
9. [`.PHONY` — pourquoi ça compte](#9.%20.PHONY%20%E2%80%94%20pourquoi%20ça%20compte)
10. [Couleurs et affichage de progression](#10.%20Couleurs%20et%20affichage%20de%20progression)
11. [Déboguer un Makefile](#11.%20Déboguer%20un%20Makefile)
12. [Règles empiriques](#12.%20Règles%20empiriques)
13. [Pièges](#13.%20Pièges)

---

## 1. Le Makefile C++ canonique de 42

```make
NAME     := program

CXX      := c++
CXXFLAGS := -Wall -Wextra -Werror -std=c++98

SRC_DIR  := src
INC_DIR  := include
OBJ_DIR  := build

SRCS     := $(wildcard $(SRC_DIR)/*.cpp)
OBJS     := $(SRCS:$(SRC_DIR)/%.cpp=$(OBJ_DIR)/%.o)
DEPS     := $(OBJS:.o=.d)

all: $(NAME)

$(NAME): $(OBJS)
	$(CXX) $(CXXFLAGS) $(OBJS) -o $(NAME)

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.cpp | $(OBJ_DIR)
	$(CXX) $(CXXFLAGS) -I$(INC_DIR) -MMD -MP -c $< -o $@

$(OBJ_DIR):
	mkdir -p $(OBJ_DIR)

clean:
	rm -rf $(OBJ_DIR)

fclean: clean
	rm -f $(NAME)

re: fclean all

-include $(DEPS)

.PHONY: all clean fclean re
```

Chaque ligne de ce fichier mérite sa place. Voici ce que chacune apporte.

---

## 2. Les flags expliqués

```
-Wall     — enable most common warnings
-Wextra   — enable more warnings (things -Wall missed)
-Werror   — treat warnings as errors (42-required)
-std=c++98 — restrict the language to C++98 (42-required in CPP 00–08)
```

Tu verras peut-être aussi :

```
-pedantic        — warn about non-standard extensions; good for portability
-Wshadow         — warn when a local variable shadows a field
-Wnon-virtual-dtor — warn when a class with virtuals has no virtual dtor (useful!)
-fsanitize=address — AddressSanitizer — catches UB at runtime; see DEBUGGING_CPP.md
-g               — include debug info (for lldb/gdb)
-O2              — optimize (for performance); avoid while debugging
```

Erreur courante : livrer avec `-O2 -g` et se demander pourquoi le débogage est bizarre. Utilise `-O0 -g` pendant le développement.

### Choix du compilateur

Sur les machines de 42, `c++` est un alias de `clang++` sous macOS et de `g++` sous Linux. Utilise `c++` dans le Makefile — ça marche sur les deux. Ne code pas en dur `clang++` ou `g++` sans raison précise.

---

## 3. Comment `make` décide de recompiler

La règle centrale de `make` : **recompiler une cible si l'un de ses prérequis est plus récent qu'elle** (ou si la cible n'existe pas). Tout en découle.

```make
program: main.o utils.o
	c++ main.o utils.o -o program

main.o: main.cpp
	c++ -c main.cpp -o main.o
```

Si tu touches `main.cpp`, `main.o` est plus ancien que lui → recompilation de `main.o` → `program` est plus ancien que le nouveau `main.o` → réédition des liens. Rien d'autre ne se relance.

Ça fonctionne avec les **horodatages des fichiers**. Si ton horloge est déréglée, ou que tu fais circuler des fichiers avec rsync en perdant les mtimes, tu auras des recompilations parasites ou — pire — des recompilations *manquées*.

---

## 4. Les quatre règles obligatoires

42 exige `all`, `clean`, `fclean`, `re` :

| Règle | Fait |
|---|---|
| `all` (ou juste `make`) | Construit le binaire. Ne recompile rien de déjà à jour. |
| `clean` | Supprime les fichiers objets et les fichiers de dépendances. Le binaire reste. |
| `fclean` | `clean` + supprime le binaire. |
| `re` | `fclean` puis `all`. |

Et `re` n'est **jamais** `$(MAKE) fclean && $(MAKE) all` avec `&&` — c'est deux dépendances de cible dans l'ordre. La distinction compte quand des sous-makes sont impliqués, mais pour les projets à un seul dossier, les deux marchent.

---

## 5. Suivi des dépendances aux headers

Le problème subtil : si tu modifies un `.hpp`, quels `.cpp` faut-il recompiler ? Un Makefile naïf ne le sait pas — il ne suit que `.cpp → .o`. Modifie `Animal.hpp` et rien ne se recompile ; la prochaine exécution du programme utilise du code périmé.

**La solution — des fichiers de dépendances générés automatiquement.** `-MMD -MP` fait émettre au compilateur un fichier `.d` à côté de chaque `.o` :

```
build/main.o: src/main.cpp include/Animal.hpp include/Dog.hpp
```

Puis la dernière ligne du Makefile :
```make
-include $(DEPS)
```
fusionne ces fragments de dépendances dans le graphe de construction. Maintenant `make` sait que `main.o` dépend d'`Animal.hpp` ; toucher le header recompile `main.o`.

### Que veulent dire `-MMD` et `-MP` ?

- **`-MM`** — produit les dépendances Makefile de ce source, **en excluant** les headers système (`<iostream>`, `<string>`). Sans ça, chaque `.d` listerait `/usr/include/...` — lent et fragile.
- **`-MMD`** — comme `-MM` mais compile aussi normalement (MM seul émet juste les dépendances sans produire de `.o`).
- **`-MP`** — ajoute une règle « phony » vide pour chaque header. Évite les erreurs « no rule to make target `<header>.hpp` » si tu renommes un header.

Le `-` devant `-include` veut dire « n'échoue pas si les fichiers `.d` n'existent pas encore » (premier build).

---

## 6. Pourquoi les templates cassent les Makefiles naïfs

Les templates sont instanciés à chaque site d'`#include`. Ça veut dire :

- Changer le corps d'une méthode template dans un header **force la recompilation de chaque .cpp qui l'utilise.**
- Ton Makefile doit le savoir. D'où `-MMD -MP` (§5).

Si tu sautes le suivi des dépendances, tu peux modifier une méthode template sans que le compilateur se relance jamais sur le site d'appel — tu finis avec un binaire périmé qui mélange anciens et nouveaux fichiers objets.

C'est pourquoi **chaque Makefile C++ professionnel utilise une forme de dépendances générées automatiquement.** Le schéma ci-dessus est le standard.

### Les fichiers `.tpp`

Si tu sépares les templates en `Array.hpp` + `Array.tpp` (voir [TEMPLATES.md §8](../advanced/TEMPLATES.md)), le `.tpp` est `#include`-é depuis le `.hpp`. `-MMD` suit cette chaîne — aucun travail supplémentaire dans le Makefile.

---

## 7. Les fichiers objets dans un dossier de build

Mettre les `.o` à côté des `.cpp` encombre l'arborescence des sources et se bat avec `git`. Déplace-les dans `build/` :

```
project/
├── Makefile
├── src/
│   ├── main.cpp
│   ├── Animal.cpp
│   └── Dog.cpp
├── include/
│   ├── Animal.hpp
│   └── Dog.hpp
└── build/               ← generated, gitignored
    ├── main.o
    ├── main.d
    ├── Animal.o
    └── ...
```

Et ton `.gitignore` :
```
build/
program
```

### Comment le Makefile associe les chemins

```make
SRCS := $(wildcard $(SRC_DIR)/*.cpp)
# SRCS = src/main.cpp src/Animal.cpp ...

OBJS := $(SRCS:$(SRC_DIR)/%.cpp=$(OBJ_DIR)/%.o)
# substitute src/%.cpp → build/%.o
# OBJS = build/main.o build/Animal.o ...
```

Et la règle :
```make
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.cpp | $(OBJ_DIR)
	$(CXX) $(CXXFLAGS) -I$(INC_DIR) -MMD -MP -c $< -o $@
```

- `%.o: %.cpp` — règle à motif : pour tout `.o`, trouve le `.cpp` correspondant.
- `| $(OBJ_DIR)` — le pipe marque `$(OBJ_DIR)` comme **prérequis d'ordre seulement**. Assure-toi que le dossier existe, mais ne recompile pas le `.o` juste parce que le mtime du dossier a changé.
- `$<` — le premier prérequis (le `.cpp`).
- `$@` — la cible (le `.o`).
- `-c` — compiler seulement, sans éditer les liens.

---

## 8. Règles à motif et variables automatiques

Les variables automatiques les plus utiles :

| Variable | Signifie |
|---|---|
| `$@` | La cible |
| `$<` | Le premier prérequis |
| `$^` | Tous les prérequis, séparés par des espaces, sans doublons |
| `$?` | Les prérequis plus récents que la cible |
| `$*` | Le radical d'une règle à motif (la partie qui a correspondu à `%`) |

Exemple :

```make
$(NAME): $(OBJS)
	$(CXX) $(CXXFLAGS) $^ -o $@
#                     ^^  ^^
#                     |   |
#                     |   the binary name (like program)
#                     all objects
```

Utiliser `$^` plutôt que `$(OBJS)` est un petit gain de robustesse : si tu ajoutes un autre prérequis plus tard, ça marche tout seul.

---

## 9. `.PHONY` — pourquoi ça compte

`.PHONY: all clean fclean re` déclare ces cibles comme **n'étant pas des fichiers**. Sans ça, s'il se trouve un fichier nommé `clean` dans ton dossier, `make clean` ne fait silencieusement rien (la « cible » est déjà à jour — le fichier existe et n'a pas de prérequis).

`.PHONY` force `make` à toujours exécuter la recette, quel que soit l'état du système de fichiers.

---

## 10. Couleurs et affichage de progression

Pour le plaisir et la clarté, tu peux ajouter de simples séquences de couleur :

```make
GREEN := \033[32m
RESET := \033[0m

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.cpp | $(OBJ_DIR)
	@printf "$(GREEN)Compiling$(RESET) %s\n" $<
	@$(CXX) $(CXXFLAGS) -I$(INC_DIR) -MMD -MP -c $< -o $@
```

Le `@` devant une commande **supprime son affichage**. Combiné à `printf`, tu obtiens une ligne de progression propre au lieu de la commande brute du compilateur. La plupart des dépôts 42 font une variante de ça.

---

## 11. Déboguer un Makefile

Quelques fonctionnalités intégrées sauvent la vie.

### Voir ce qui va s'exécuter

```
make -n                    — print commands but don't execute
```

### Afficher les variables développées

```make
print-%:
	@echo '$*=$($*)'
```

Puis `make print-SRCS` montre en quoi `SRCS` s'est développé.

### Trace complète

```
make --trace              — print every decision (GNU make 4.0+)
make -d                   — verbose debugging (noisy but thorough)
```

### « J'ai modifié un header et rien ne s'est recompilé »

- As-tu `-MMD` dans la commande de compilation ? Lance `make fclean && make` et inspecte `build/*.d` pour voir si les fichiers de dépendances ont été générés.
- La ligne `-include $(DEPS)` est-elle présente *et* atteinte (pas dans une condition) ?
- Les fichiers `.d` ont-ils été supprimés par `clean` alors que les `.o` ont survécu ? Assure-toi que `clean` efface les deux.

---

## 12. Règles empiriques

- **Utilise `-Wall -Wextra -Werror -std=c++98`.** Ne les affaiblis pas sauf si le sujet l'exige.
- **Utilise toujours `-MMD -MP`.** Sans ça, un changement de header casse silencieusement le build.
- **Garde les fichiers objets hors de l'arborescence des sources** (dossier `build/`).
- **Déclare les cibles phony.** `all clean fclean re` au minimum.
- **Ne lance pas le compilateur à la main.** Laisse `make` décider quoi recompiler.
- **Versionne le `Makefile`, pas ce qu'il produit.** Le binaire et les `.o` vont dans `.gitignore`.
- **Jamais de `rm -rf $(NAME)`** avec une variable `NAME` qui pourrait être vide. Assure-toi que `fclean` utilise `-f` pour éviter les erreurs quand le binaire n'existe pas.

---

## 13. Pièges

- **Des tabulations, pas des espaces.** Chaque ligne de recette doit commencer par une vraie tabulation. Les éditeurs qui convertissent les tabulations en espaces cassent silencieusement ton Makefile.
- **`make` ne retient absolument rien du *contenu* des fichiers** — seulement les horodatages. Si deux fichiers ont le même mtime, le résultat dépend de l'implémentation.
- **`$(SRCS)` via `wildcard` est évalué à la lecture du Makefile.** Si tu fais `touch newfile.cpp` puis `make`, il *sera* pris en compte (le wildcard est réévalué à chaque invocation). Mais les fichiers que tu crées **en cours de build** ne sont pas pris en compte dans cette même invocation.
- **Les chemins de `-I` n'acceptent pas `~` ou `$HOME`** de façon fiable. Utilise des chemins relatifs.
- **`clean` peut entrer en concurrence avec le build** si tu lances `make clean` pendant qu'un `make` tourne. Ne le fais pas.
- **Les prérequis d'ordre seulement (`|`) ne propagent pas le mtime.** C'est voulu — tu veux que le dossier existe, pas qu'il déclenche des recompilations quand son mtime change.
- **`@` devant une commande la cache.** Utile pour l'esthétique, pénible pour le débogage. Si tu ne comprends pas ce que fait `make`, retire le `@` temporairement.
- **Oublier `-std=c++98`** laisse le compilateur accepter silencieusement des fonctionnalités C++11 (`for` sur intervalle, `auto`, lambdas). Ton code compilera sur ta machine et explosera à l'évaluation 42.
- **La règle par défaut `.cpp → .o` de GNU make utilise `$(CXX)` et `$(CXXFLAGS)`.** Souvent tu n'as pas besoin d'écrire ta propre règle à motif — mais en écrire une explicitement est plus clair et portable entre implémentations de make.
