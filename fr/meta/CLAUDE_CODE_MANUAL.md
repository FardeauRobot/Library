# CLAUDE_CODE_MANUAL.md

> 🇬🇧 [English version](../../en/meta/CLAUDE_CODE_MANUAL.md)

Un court manuel pratique pour utiliser **Claude Code** efficacement — adapté au contexte de la piscine 42 (C++98, macOS, norminette, valgrind).

L'ordre suit **installation → prompts → commandes → workflows → astuces 42 → pièges → coups de maître**. Survole une fois, reviens au besoin.

---

## 1. Configurer une fois, gagner du temps pour toujours

Les plus gros gains d'efficacité viennent de la **réduction des frictions**, pas de prompts astucieux.

### `CLAUDE.md` à la racine du dépôt
Des instructions au niveau du projet que Claude lit automatiquement à chaque session. Lance `/init` pour en amorcer un. Mets-y :
- Les commandes de build (`make`, `make re`, `./prog`)
- Les conventions (C++98 uniquement, pas de conteneurs STL dans les premiers modules, règles de norminette)
- L'organisation des dossiers (où vivent les exercices)

**Pourquoi :** sans lui, tu réexpliques « on est en C++98, pas d'`auto`, pas de `nullptr` » à chaque session.

### Mémoire automatique (déjà active)
Dis à Claude *« retiens que je préfère X »* et ça persiste **d'une session à l'autre**. Stocké dans `~/.claude/projects/.../memory/`.
- Pour l'auditer : demande *« qu'est-ce que tu retiens de moi ? »*
- Pour la mettre à jour : *« oublie X »* ou *« retiens plutôt Y »*

### Liste d'autorisations
Lance une fois le skill `fewer-permission-prompts` — il parcourt tes transcriptions et ajoute tes commandes courantes (`make`, `c++`, `norminette`, `valgrind`) à `.claude/settings.json`. Fini de cliquer « allow » 50 fois par jour.

---

## 2. Écrire de bons prompts

| ❌ Vague | ✅ Précis |
|---|---|
| « corrige ça » | « dans `Mod01/ex01/main.cpp:23`, le destructeur n'est pas appelé sur les zombies du tas — explique pourquoi et corrige » |
| « fais une classe » | « crée une classe `Fixed` selon le sujet Mod02/ex00, en C++98, avec les quatre membres canoniques » |
| « ça plante » | « `./prog` segfault après la troisième entrée. Voici la sortie de valgrind : [coller] » |

**La recette :** *Où* (fichier:ligne) + *Quoi* (corriger/expliquer/refactoriser) + *Pourquoi ou ce que tu as essayé*.

---

## 3. Les commandes slash essentielles

| Commande | Quand l'utiliser |
|---|---|
| `/clear` | Repartir de zéro — contexte encombré ou changement de sujet |
| `/init` | Générer un CLAUDE.md pour un nouveau dépôt |
| `/config` | Changer de modèle, de style de sortie, de thème |
| `/review` | Relire une PR ou une branche |
| `/security-review` | Auditer les changements en attente |
| `/help` | Aide intégrée |

Tape `/` pour tout voir, y compris les skills personnalisés (`simplify`, `loop`, `schedule`).

---

## 4. Schémas de travail

### Planifier d'abord pour les gros changements
> *« planifie comment refactoriser X dans tous les modules. N'édite rien pour l'instant. »*

Relis le plan, puis dis « vas-y ». Ça évite 200 lignes de mauvais code.

### Des sous-agents pour la recherche
> *« lance un agent Explore pour trouver chaque endroit où on utilise `std::string` dans ce dépôt »*

Ça garde ton contexte principal propre — le sous-agent lit les fichiers et renvoie un résumé.

### Une tâche à la fois
N'empile pas 5 fonctionnalités dans un seul prompt. Des tours plus courts = moins d'erreurs et un retour arrière plus facile.

### Le préfixe `!` pour les commandes shell
Taper `! make re && ./zombie` lance la commande dans ta session et donne la sortie à Claude d'un coup. Bien mieux que de copier-coller les erreurs de compilation.

### Glisser-déposer
Fichiers, captures d'écran, logs valgrind — dépose-les directement dans le prompt. Claude les lit.

---

## 5. Spécialement pour ta piscine 42

- Garde le **style Explanatory activé** pour le travail de piscine (`/config` → output style). Tu obtiens raisonnement + éclairages, pas juste du code déversé.
- Demande *« explique POURQUOI c'est compatible C++98 »* pour ancrer la contrainte.
- Violations de la Norme ? Colle la sortie de norminette — Claude les corrige plus vite que si tu les décris.
- Bugs mémoire ? Lance avec `valgrind --leak-check=full` et colle la sortie.
- Utilise tes notes de bibliothèque comme contexte : *« lis `library/cpp/notions/oop/GETTERS_SETTERS.md` et applique ce style ici »*.
- Pour la forme canonique (les quatre membres de la forme canonique orthodoxe), demande à Claude de **lister les quatre membres et de vérifier que chacun est implémenté** — on oublie facilement l'opérateur d'affectation.

---

## 6. Pièges à éviter

- ❌ De longs monologues sans question — Claude ne lit pas dans tes pensées
- ❌ « Continue » / « vas-y » sans direction — sois précis
- ❌ Laisser le contexte se remplir — `/clear` entre des tâches sans rapport
- ❌ Faire confiance aveuglément — lis toujours le diff avant d'approuver une opération destructrice (`git push`, `rm`, force-push)
- ❌ Demander à Claude d'écrire du code sans lui avoir d'abord demandé de *comprendre* le code existant

---

## 7. Coups de maître

- **Échap deux fois** → revenir à un message précédent et le modifier. Bien mieux que de tout retaper.
- **Vérifier la mémoire** : *« qu'est-ce que tu retiens de moi ? »* → audit des mémoires stockées.
- **Boucles en arrière-plan** : `/loop 5m /review` lance une relecture toutes les 5 min pendant que tu continues à coder.
- **Débogage sur plusieurs tours** : garde la même conversation quand tu itères sur un même bug — Claude construit sa compréhension au fil de la session.
- **Appels d'outils en parallèle** : quand tu demandes plusieurs choses indépendantes, Claude les lance en parallèle. Regroupe tes demandes (*« lis ces 3 fichiers et dis-moi ce qu'ils ont en commun »*) au lieu de demander une par une.
- **Discipline de contexte** : les longues conversations sont tronquées par le début. Sauvegarde l'état important dans CLAUDE.md ou en mémoire avant que ça arrive.

---

## 8. Référence rapide : quoi utiliser quand

| Besoin | Utiliser |
|---|---|
| Conserver une info d'une session à l'autre | Mémoire automatique (`retiens que…`) |
| Conventions de projet pour tout le monde | `CLAUDE.md` |
| Suivre un travail en plusieurs étapes dans la session | TodoWrite (Claude le fait automatiquement) |
| Planifier un changement complexe | Plan mode (demande à Claude de planifier d'abord) |
| Enregistrer la sortie d'une commande dans un fichier | `! command > file` |
| Réinitialiser le contexte | `/clear` |
| Changer de modèle (Opus / Sonnet / Haiku) | `/config` |

---

## 9. Modèle mental

Claude Code est **un binôme qui peut lire tout ton dépôt, lancer tes outils et retenir tes préférences**. Plus il en sait sur ton projet (CLAUDE.md), tes habitudes (mémoire) et la tâche précise (bons prompts), meilleur il devient.

> Le plus gros déclic, c'est de réaliser que les *10 premières minutes de configuration* (CLAUDE.md + permissions + mémoire) font gagner *des heures par semaine* ensuite.
