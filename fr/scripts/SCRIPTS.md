# Scripts

> 🇬🇧 [English version](../../en/scripts/SCRIPTS.md)

Outils CLI personnels pour accélérer le workflow. Ils vivent tous dans `Scripts/` à la racine du dépôt — ajoute ce dossier à ton `PATH` (`export PATH="$HOME/Desktop/BOULOT/Purgatoire/Scripts:$PATH"`) et ils sont appelables de partout.

---

## remind

Diffuse un rappel minuté dans tous tes terminaux ouverts.

```
remind <time> <unit> <message>
```

| Unité | Signification |
|------|----------|
| `s`  | secondes |
| `m`  | minutes  |
| `h`  | heures   |

**Exemples**
```bash
remind 1 h Correction de math
remind 30 m Push avant la pause
remind 10 s Test rapide
```

**Ce qu'il fait**
- Tourne en arrière-plan (`disown`) : fermer le terminal qui l'a lancé ne l'annule pas
- Quand le temps est écoulé, écrit le message en police **pagga** avec les couleurs arc-en-ciel de lolcat dans chaque terminal (`/dev/pts/*`) appartenant à ton utilisateur
- Envoie aussi une notification de bureau via `notify-send` s'il est disponible

**Dépendances :** `figlet`, `lolcat` (tous deux optionnels — repli sur du texte brut)

---

## autopush

Surveille le dépôt git courant et fait automatiquement commit + push à chaque enregistrement de fichier.

```
autopush [-m message] [-d minutes] [-b branch]
```

| Option | Défaut | Signification |
|--------|---------|---------|
| `-m`   | auto    | Message de commit fixe. S'il est omis, utilise `autopush: YYYY-MM-DD HH:MM:SS` |
| `-d`   | `1`     | Délai d'anti-rebond en **minutes**. Attend ce temps après le dernier enregistrement avant de pousser, pour éviter un commit par frappe |
| `-b`   | courante | Branche sur laquelle pousser |

**Exemples**
```bash
autopush                        # watch current repo, push 1 min after last save
autopush -d 5                   # wait 5 minutes of inactivity before pushing
autopush -m "wip" -b main       # fixed message, push to main
```

**Ce qu'il fait**
- Utilise `inotifywait` pour surveiller toute l'arborescence du dépôt (enregistrements, déplacements, suppressions ; ignore `.git/`)
- Anti-rebond : si tu enregistres 10 fichiers d'affilée, il attend que l'activité se calme avant de faire un seul commit
- S'il n'y a aucun changement réel, il ne fait rien, silencieusement
- Doit être lancé depuis l'intérieur d'un dépôt git

**Dépendances :** `inotify-tools`
```bash
sudo apt install inotify-tools
```

---

## solopush

Version manuelle et ponctuelle d'autopush. Indexe tout, commit avec ton message, pousse sur la branche courante.

```
solopush "commit message"
```

**Exemples**
```bash
solopush "Fix bug in login function"
solopush "Add new feature"
```

**Ce qu'il fait**
- Refuse de tourner hors d'un dépôt git
- Sort proprement s'il n'y a aucun changement
- Affiche le statut avant/après le commit
- Se replie sur `git push -u origin <branch>` si le premier push échoue (gère le premier push d'une nouvelle branche)

Utilise `solopush` quand tu veux réfléchir au message. Utilise `autopush` quand tu ne veux pas.

---

## note

Un bloc-notes rapide dans le terminal. Les notes sont stockées dans `~/.local/share/notes.md`.

```
note [options] [message]
```

| Commande       | Action                  |
|----------------|-------------------------|
| `note "text"`  | Ajoute une note         |
| `note -l`      | Liste toutes les notes avec leurs ids |
| `note -d <id>` | Supprime la note par id |
| `note -c`      | Efface toutes les notes |
| `note`         | Comme `-l`              |

**Exemples**
```bash
note "check malloc in ft_split"
note "rebase avant de merger"
note -l
note -d 2
note -c
```

**Ce qu'il fait**
- Horodate automatiquement chaque note (`YYYY-MM-DD HH:MM`)
- Les notes persistent d'une session à l'autre dans `~/.local/share/notes.md`
- La suppression demande un id valide (lance `note -l` d'abord pour les voir)
- L'effacement demande une confirmation

---

## cc42

Compile des fichiers C avec le trio de flags 42 (`-Wall -Wextra -Werror`) et une macro `BUFFER_SIZE` configurable — pratique pour les exercices façon GNL.

```
cc42 [-b BUFFER] [-o output] <files...>
```

| Option | Défaut | Signification |
|--------|---------|---------|
| `-b`   | `42` (ou `$CC_BUFFER`) | Valeur passée via `-DBUFFER_SIZE=...` |
| `-o`   | `a.out` | Nom de l'exécutable |

**Exemples**
```bash
cc42 -b 100 main.c
cc42 -o test prog.c utils.c
CC_BUFFER=32 cc42 main.c
```

Après la compilation, propose de lancer l'exécutable obtenu.

---

## runc

Compile un fichier C avec `ft_putchar.c` depuis `~/Desktop/Labo/` — pratique pour les exercices de Piscine qui exigent `ft_putchar` sans le fournir.

```
runc <filename.c> [output_name]
```

**Exemples**
```bash
runc main.c
runc ex00/ft_print_alphabet.c my_prog
```

Le nom de sortie vaut par défaut le nom de base de l'entrée sans `.c`. Propose de lancer le programme après une compilation réussie.

---

## libft-add

Compile `libft.a` depuis le `libft/` du dépôt et copie tout le dossier dans `./includes/libft/` de ton projet courant.

```
libft-add [make-target]
```

`make all` par défaut ; passe `re` ou `clean` pour changer.

**Ce qu'il fait**
- Lance `make -C <libft>` avec la cible choisie
- Copie le dossier compilé (avec `libft.a` et les headers) dans `includes/libft/`, pour que ton projet puisse s'y lier sans dépendre du chemin du sous-module

---

## libft-clone

Clone [`libft_official`](https://github.com/FardeauRobot/libft_official) dans `./includes/libft/` et retire son `.git` pour en faire une copie plate, détachée.

```
libft-clone
```

Si `includes/libft/` existe déjà, demande avant de le remplacer. À utiliser quand tu veux une copie autonome (par ex. avant le rendu) plutôt qu'un lien de sous-module.

---

## cppinit

Amorce un nouveau projet C++ à partir d'un des templates de `templates/cpp/`.
Alias `ADDtempCPP` (et `ADDTempCPP`) dans `~/.zshrc`.

```
cppinit <project_name> <class_name> <exec_name> <basic|complete|minimal>
```

| Variante   | Organisation                                                            |
|------------|-------------------------------------------------------------------------|
| `minimal`  | à plat : `<class>.{cpp,hpp}`, `utils.{cpp,hpp}`, `Makefile` (sans erreurs) |
| `basic`    | `src/` + `include/`, avec erreurs + utils                               |
| `complete` | `src/core/`, `src/utils/`, plus d'échafaudage                           |

Le dossier du projet prend `<project_name>`, la classe OCF s'appelle `<class_name>`,
et le Makefile produit un exécutable nommé `<exec_name>`. Créé dans le
dossier courant.

---

## ADDClass

Génère une classe C++ (`.hpp` + `.cpp`) avec le squelette OCF (ctor par défaut, ctor avec nom, ctor de copie, affectation par copie, dtor).

```
ADDClass <ClassName>
```

**Détection de l'organisation**
- Si `./include` et `./src` existent tous les deux dans le dossier courant → le header va dans `include/`, la source dans `src/`
- Sinon → les deux fichiers sont écrits à la racine du dossier courant

**Exemples**
```bash
ADDClass Animal       # in a project with include/ + src/  → include/Animal.hpp, src/Animal.cpp
ADDClass ScavTrap     # in a flat folder                   → ./ScavTrap.hpp, ./ScavTrap.cpp
```

**Ce qu'il fait**
- Génère la garde d'inclusion à partir du nom de la classe (majuscules + `_HPP`)
- Écrit un squelette OCF standard avec un unique membre `std::string m_name` comme point de départ
- Refuse d'écraser un `.hpp` ou un `.cpp` existant

---

## watch-norm

Lance `norminette` en boucle sur un chemin, avec une sortie arc-en-ciel si `lolcat` est disponible. Pense à `watch`, mais pour la Norme.

```
watch-norm [-n interval] [-L] [-r] [path]
```

| Option | Défaut | Signification |
|--------|---------|---------|
| `-n`   | `15`    | Secondes entre deux passages |
| `-L`   | off     | Force le passage par `lolcat` |
| `-r`   | off     | Retire d'abord les couleurs de norminette, puis remet l'arc-en-ciel |
| path   | `.`     | Fichier ou dossier à vérifier |

**Exemples**
```bash
watch-norm
watch-norm -n 5 src
watch-norm -L .
```

---

## open-pdf

Ouvre rapidement un sujet PDF par son nom (pas besoin de l'extension `.pdf`).

```
open-pdf <subject-name>
```

Cherche dans `$HOME/Documents/Subjects` (modifie la variable `SCRIPTS_PATH` du script si tes PDF sont ailleurs — le dossier `Subjects/` du dépôt est un bon candidat). Liste les PDF disponibles quand il est appelé sans argument. Essaie `evince`, `okular`, `xdg-open`, puis `firefox`.

---

## start

Ouvre une fenêtre gnome-terminal avec trois onglets précâblés : le visualiseur Spotizer, Spotify Web et l'Intra 42. Suppose que tu as les alias/fonctions shell correspondants (`Spotizer`, `Spot`, `PlaySpot`, `Intra`).

```
start
```

Pur confort — spécifique à gnome-terminal.
