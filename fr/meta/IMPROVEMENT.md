# IMPROVEMENT.md

> 🇬🇧 [English version](../../en/meta/IMPROVEMENT.md)

Une checklist pragmatique d'améliorations pour `Purgatoire`, rangée des **gains rapides** (15 min) jusqu'à l'**artisanat de long terme** (des semaines). Chaque point dit *quoi*, *pourquoi* et *comment* — choisis ceux qui correspondent à la direction où tu veux progresser.

---

## 🥇 Gains rapides — à faire aujourd'hui

### 1. Arrêter de suivre les binaires et les déchets de l'OS
Actuellement suivis :
- `.DS_Store` (métadonnées macOS — inutiles sous Linux)
- `LEVEL2/PushSwap/push_swap`, `checker_linux`, `visualizer` (binaire de **1,2 Mo**)
- `LEVEL2/PushSwap/imgui.ini`
- `LEVEL2/Pipex/outfile`, `LEVEL2/Pipex/wc` (artefacts d'exécution de tests)

**Pourquoi :** les binaires alourdissent le dépôt, ne sont pas portables d'une machine à l'autre, et font fuiter l'état de tes tests dans l'historique. Le toi du futur clone ça sur une VM neuve et le binaire segfault parce qu'il a été compilé contre une autre libc.

**Comment :**
```bash
git rm --cached .DS_Store \
    LEVEL2/PushSwap/push_swap LEVEL2/PushSwap/checker_linux \
    LEVEL2/PushSwap/visualizer LEVEL2/PushSwap/imgui.ini \
    LEVEL2/Pipex/outfile LEVEL2/Pipex/wc
```
Puis étends le `.gitignore` (voir point 2).

### 2. Étoffer ton `.gitignore`
Aujourd'hui il fait trois lignes (`*.o *.a *.d`). Ajoute :

```gitignore
# OS
.DS_Store
Thumbs.db

# Editors
.vscode/
.idea/
*.swp

# Build outputs (42)
*.o
*.a
*.d
*.dSYM/

# Project binaries — rebuild, don't commit
LEVEL1/PRINTF/libftprintf.a
LEVEL2/PushSwap/push_swap
LEVEL2/PushSwap/checker_linux
LEVEL2/PushSwap/visualizer
LEVEL2/Pipex/pipex
LEVEL2/So_Long/so_long
LEVEL3/philo/philo
LEVEL3/minishell/minishell
LEVEL4/cub3d/cub3d
LEVEL4/C++1/**/a.out
LEVEL4/C++1/**/*.out

# Test artefacts
LEVEL2/Pipex/outfile
LEVEL2/Pipex/wc
```

### 3. Supprimer les arborescences `home/` égarées
`home/fardeau/.config/` et `LEVEL4/C++1/home/{fardeau,tibras}/` ressemblent à des copies accidentelles d'une config système ou du travail d'un camarade. Sauf si c'est voulu, supprime-les — elles publient des dotfiles personnels dans un dépôt public.

### 4. Supprimer le dossier `Subjects/` vide (ou le remplir)
Les dossiers vides brouillent le signal. Si tu veux garder les PDF des sujets, commite au moins un `.gitkeep` + une note qui explique ce qui va là. Sinon, supprime.

### 5. Renommer les docs brouillons
`ROADMAP.md`, `RESTANT.md`, `PIPEX_FIXLIST.md` sont des listes de choses à faire, pas de la documentation. Déplace-les dans un `TODO.md` par projet — ou mieux, transforme chaque point non coché en Issue GitHub. Les Issues battent le markdown éparpillé : elles remontent sur la page d'accueil du dépôt et se ferment automatiquement au merge.

---

## 🧱 Structure du dépôt

### 6. Supprimer les copies embarquées de libft
`LEVEL3/minishell/libft/` et `LEVEL4/cub3d/libft/` sont des **copies complètes** de libft, pas des sous-modules. Ce qui veut dire :
- Trois forks de la même bibliothèque qui divergent.
- Un bug corrigé dans la libft racine reste cassé dans la copie de minishell.
- Tu embarques des fichiers `.o` qui encombrent l'arborescence.

**Comment :** remplace chaque copie embarquée par un sous-module pointant vers la même URL que la racine :
```bash
cd LEVEL3/minishell && rm -rf libft
git submodule add https://github.com/FardeauRobot/libft_official.git libft
```
Fais pareil pour cub3d. Désormais, une seule source de vérité.

### 7. Les README de projet devraient se ressembler
En ce moment :
- `PushSwap/README.md` est littéralement une copie du README de libft 🫠
- `Pipex/README.md` utilise des tabulations + « Description/Instructions/Resources ».
- `So_Long/README.md` utilise le même modèle.
- `minishell/README.md` fait sa propre sauce.
- `philo/`, `cub3d/`, `C++1/`, `GNL/`, `PRINTF/`, `B2B/` n'ont **aucun README**.

**Comment :** écris un `docs/project-template.md` (Description, Build, Run, Architecture, Caveats, Sources) et porte chaque projet dessus. La cohérence est un multiplicateur — tu passes moins de temps à te réorienter quand tu reviens 6 mois plus tard.

### 8. Un seul endroit canonique pour les notes, pas deux
`LEVEL4/C++1/docu/` contient 18 excellentes notes d'étude (CASTS.md, POLYMORPHISM.md, OCF...). Elles ont leur place dans un `notes/` ou `docs/cpp/` de premier niveau pour être trouvables sans fouiller dans un dossier de module. Pareil pour `Pipex/docs/PIPEX_FIXLIST.md`.

### 9. Un `Makefile` racine avec des cibles par projet
Ajoute :
```makefile
.PHONY: all clean fclean libft printf gnl pipex push_swap so_long philo minishell cub3d cpp

all: libft printf gnl pipex push_swap so_long philo minishell cub3d
libft:      ; $(MAKE) -C libft
printf:     ; $(MAKE) -C LEVEL1/PRINTF
pipex:      ; $(MAKE) -C LEVEL2/Pipex
push_swap:  ; $(MAKE) -C LEVEL2/PushSwap
# ...
clean:      ; for d in libft LEVEL1/PRINTF LEVEL2/*; do $(MAKE) -C $$d clean; done
```
Un seul `make all` pour tout recompiler. Repère vite les régressions.

---

## 🔧 Build & outillage

### 10. Générer des bases de compilation
Ajoute `bear -- make` (ou `compiledb make`) pour produire un `compile_commands.json` par projet. Ça débloque :
- Le LSP clangd (aller à la définition, renommer, autocomplétion entre projets)
- L'analyse statique clang-tidy
- Une meilleure expérience d'éditeur que n'importe quelle config vim façon 42

### 11. Activer les sanitizers en mode dev
Ajoute une cible `debug` à chaque Makefile :
```makefile
debug: CFLAGS += -g3 -fsanitize=address,undefined -fno-omit-frame-pointer
debug: re
```
ASan attrape les fuites, les UAF, les heap-buffer-overflow — exactement les bugs qui te coûtent des points en évaluation. UBSan attrape le dépassement signé et les problèmes d'alignement.

Pour **philosophers**, ajoute `-fsanitize=thread` comme cible séparée (TSan ≠ ASan) — il trouvera la data race que tu n'arrives pas à reproduire.

### 12. Lancer valgrind systématiquement
Scripte-le. Mets ceci dans `Scripts/vg.sh` :
```bash
#!/usr/bin/env bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes \
         --errors-for-leak-kinds=all --error-exitcode=42 "$@"
```
Pour minishell, utilise le `readline.supp` que tu as déjà :
```bash
valgrind --suppressions=readline.supp ./minishell
```
Code de sortie 42 en cas de fuite = compatible CI.

---

## 🧪 Tests

### 13. Ajouter des tests par projet
Rien dans ce dépôt n'a de tests, à part `test_pipex.sh`. Le minimum viable :
- **libft :** [`42_ft_libft`](https://github.com/alelievr/libft-unit-test) ou Francinette.
- **printf / GNL :** compare ta sortie à celle du vrai `printf` / `cat` sur des entrées aléatoires.
- **push_swap :** tu fournis déjà `checker_linux` — enveloppe-le dans une boucle shell avec des entrées aléatoires `seq | shuf` et compte les opérations.
- **philo :** scénarios scriptés avec `[1 800 200 200]`, `[4 410 200 200]`, `[5 800 200 200 7]`.
- **minishell :** compare avec bash. Passe la même entrée dans les deux et `diff` les sorties.

Tu trouveras les bugs avant l'évaluation.

### 14. Intégration continue
Ajoute `.github/workflows/ci.yml` :
```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { submodules: recursive }
      - run: sudo apt-get install -y norminette valgrind
      - run: make all
      - run: make -C libft test    # when you add them
```
Un badge vert sur le README est le signal le moins cher que ta branche principale compile. Ça t'oblige aussi à remarquer quand un push casse un autre projet — les régressions entre projets sont invisibles sinon.

### 15. Norminette en pre-commit
`.git/hooks/pre-commit` :
```bash
#!/usr/bin/env bash
files=$(git diff --cached --name-only --diff-filter=ACM | grep -E '\.[ch]$')
[ -z "$files" ] && exit 0
norminette $files || { echo "✗ norme"; exit 1; }
```
Plus jamais de fichier hors norme poussé.

---

## 🧠 Compétences de programmeur qui valent l'investissement

Ce sont des compétences générales que le cursus 42 ne t'oblige pas à approfondir mais qui rapportent énormément avec le temps.

### 16. **Les débogueurs > `printf`**
Apprends `gdb` (ou `lldb`) **correctement** : points d'arrêt, watchpoints, `bt`, `frame`, `print *struct`, exécution à rebours (`rr`). La moitié du temps que tu passes à fixer un segfault des yeux, tu le récupérerais en 30 s avec `bt`. Pour minishell et cub3d, c'est non négociable.

Budget d'apprentissage : 2 soirées. Retour sur investissement : le reste de ta carrière.

### 17. **strace / ltrace**
Quand un appel système se comporte mal, `strace -f ./minishell` te montre chaque `fork`/`execve`/`dup2`/`pipe` en direct. Moins cher que de relire ton propre code.

### 18. **Lire le vrai code source**
- `strlcpy`, `memmove`, `calloc` de la `glibc` — vois ce qu'écrivent les grands.
- Les sources du lexer + parser de `bash` (cités dans ton README de minishell — *lis-les vraiment*, ne te contente pas de les citer).
- `xv6` pour l'intuition niveau OS derrière pipex et minishell.

### 19. **Apprendre un profileur**
`perf stat ./push_swap $(seq 1 500 | shuf)` et `perf record/report` pour voir où passe ton temps. Pour optimiser push_swap, c'est la différence entre deviner et savoir.

### 20. **Hygiène de gestion de versions**
Des commits actuels comme `REFACTO AVEC L'AIDE DU COLLEGUE` et `On avancera mieux a la maison` perdent vite leur information. Essaie les [Conventional Commits](https://www.conventionalcommits.org/) :
```
feat(push_swap): add LIS-based sorter for >100 ints
fix(gnl): free buffer on read error
refactor(minishell): extract heredoc expansion into its own file
```
Le premier bénéficiaire, c'est toi dans le futur.

Aussi : **petites branches, petites PR**. La branche `newcub` a plus de 20 commits sans merge — difficile à bisecter, difficile à relire.

### 21. **Apprendre un langage de script qui n'est pas bash**
Ton `Scripts/` est entièrement en bash. Pour tout ce qui dépasse 50 lignes, Python ou Go s'écrivent en deux fois moins de lignes, gèrent les erreurs explicitement et ont une vraie bibliothèque standard. Bon candidat : réécrire `autopush` ou `watch_norminette.sh` en Python en guise d'exercice.

### 22. **Lire *The Pragmatic Programmer* et *The C Programming Language* (K&R)**
Si ce n'est pas déjà fait. K&R fait 270 pages et améliorera tes réflexes en C pour toujours. The Pragmatic Programmer changera ta façon de penser les outils, l'automatisation et ta propre progression.

### 23. **Attaquer ton projet le plus faible**
Qu'est-ce qui te fait le plus peur dans la liste ? Écris-le, puis passe un week-end à reconstruire le module le plus effrayant de zéro sans regarder l'ancien code. La répétition espacée des concepts difficiles, c'est comme ça qu'on les ancre.

---

## 🏛️ Investissements de long terme

### 24. **Un dépôt de dotfiles, pas des scripts de projet**
`remind`, `note`, `autopush`, `watch-norm` sont des outils de workflow personnels, pas du code de projet 42. Sépare-les dans un dépôt `dotfiles` ou `bin` lié par symlink à `~/.local/bin`. Ça garde Purgatoire concentré sur le travail du cursus.

### 25. **Des schémas d'architecture pour les gros projets**
Pour minishell et cub3d, un schéma Mermaid dans le README vaut mieux que 500 mots. Exemple pour minishell :
```mermaid
flowchart LR
  input --> lexer --> parser --> expander --> executor --> output
```
Ça t'oblige à cristalliser la conception.

### 26. **Des post-mortems pour chaque projet terminé**
Un `POSTMORTEM.md` après chaque projet validé :
- Qu'est-ce que j'ai sous-estimé ?
- Qu'est-ce que je ferais différemment ?
- Quelle technique apprise est transférable ?

Après 10 projets, tu as un manuel d'ingénierie personnel que personne d'autre au monde ne possède.

### 27. **Un projet perso public qui utilise ce que tu as appris**
Le plus gros levier pour l'emploi après 42, c'est un projet public qui montre ton savoir-faire. Un petit raycaster en Rust, un shell jouet, un éditeur de texte — choisis-en un, construis-le en public, documente tes décisions dans un blog.

---

## 📋 Matrice de priorités

| Effort | Impact | Points |
|---|---|---|
| 15 min | 🔥🔥 | 1, 2, 3, 4 |
| 1 heure | 🔥🔥🔥 | 6, 7, 11, 15 |
| 1 soirée | 🔥🔥 | 8, 9, 10, 12, 16 |
| 1 semaine | 🔥🔥🔥 | 13, 14, 20, 23 |
| En continu | 🔥🔥🔥 | 17, 18, 19, 21, 22, 26 |

Choisis-en deux. N'essaie pas de tout faire d'un coup — le but, c'est l'élan, pas la perfection.
