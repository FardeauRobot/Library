# Réflexion & effort chez Claude — résumé de session

> 🇬🇧 [English version](../../en/meta/thinking-and-effort.md)

Une explication depuis la base de ce que « réflexion » (thinking) et « effort » veulent dire
pour un modèle d'IA, de la façon dont l'effort change le coût en tokens et la réponse,
de la façon dont le modèle juge la difficulté d'une tâche, et du niveau d'effort à utiliser
pour quelle tâche sur Opus et Sonnet.

---

## 1. Ce qu'est la « réflexion » pour une IA

Un modèle de langage génère du texte un token (~morceau de mot) à la fois. La **réflexion**
(terme d'Anthropic : *extended thinking*) consiste pour le modèle à générer d'abord un passage
de **texte de raisonnement privé** — un brouillon — avant d'écrire la réponse que tu vois.

- C'est la même idée qu'un élève qui montre ses calculs au lieu de lâcher la réponse.
- Le modèle écrit des choses comme *« la question demande X, mais il y a un piège avec Y,
  vérifions le cas limite... »*, puis écrit la réponse finale propre.
- Normalement tu ne vois pas le brouillon (caché, ou montré seulement sous forme de résumé),
  mais le modèle l'a produit, et c'est le fait de le produire qui améliore la réponse finale
  sur les problèmes difficiles.

**Pourquoi ça aide :** un modèle n'a pas d'autre espace de travail que le texte qu'il a déjà
produit. Écrire les étapes intermédiaires, *c'est* sa façon de résoudre un problème. Plus
d'étapes = plus d'occasions d'attraper une erreur, d'essayer une alternative, de décomposer
quelque chose de complexe. Sur les questions faciles ça n'apporte rien ; sur le raisonnement
en plusieurs étapes, ça compte beaucoup.

---

## 2. Ce qu'est l'« effort »

**L'effort est un bouton qui règle combien le modèle réfléchit avant de répondre.**

- Sur **Opus** et **Sonnet**, les niveaux sont : `low`, `medium`, `high`, `xhigh`, `max`.
- Le défaut est `high` sur les deux (équivalent à ne rien régler).
- `low` → réfléchir brièvement ou pas du tout, répondre vite.
- `max` → réfléchir abondamment : explorer des alternatives, revérifier, traiter les cas
  difficiles avant de s'engager.

L'effort ne change **pas** le modèle. Opus en `low` et Opus en `max` sont exactement le même
modèle avec exactement les mêmes connaissances — seule la quantité de raisonnement avant la
réponse diffère. L'effort façonne aussi un peu la réponse visible : moins d'effort → réponses
plus sèches, moins de préambule, usage des outils plus groupé.

---

## 3. Comment l'effort change la consommation de tokens

Chaque requête API est facturée en tokens :

| Composant | Ce que c'est | Affecté par l'effort ? |
|---|---|---|
| **Tokens d'entrée** | ton prompt + l'historique de la conversation | non |
| **Tokens de sortie** | tout ce que le modèle génère — **y compris le brouillon de réflexion** | **oui, beaucoup** |

- Le brouillon de réflexion est facturé au **tarif des tokens de sortie** (Opus 5 : 25 $ / 1M ;
  Sonnet 5 : 10 $ / 1M).
- Passer de `low` à `max` sur un prompt vraiment difficile peut multiplier plusieurs fois la
  facture de tokens de sortie (des milliers de tokens de brouillon en plus).
- Sur un prompt facile, la différence est faible — le modèle ne brûlera pas un gros budget
  dont il n'a pas besoin. L'effort est un plafond / une tendance, pas un quota.
- **La latence suit la même échelle :** plus de réflexion = plus d'attente avant la réponse.

### Comparer Opus en `low` et en `max` (méthode)

Fais passer *le même prompt* dans le même modèle deux fois, en ne changeant que l'effort.
L'API renvoie un objet `usage` avec le nombre de tokens à chaque réponse. Mesure à chaque
passage :

1. **Coût** — total des tokens de sortie (réflexion + réponse visible). Proches sur les prompts
   faciles, très éloignés sur les difficiles.
2. **Latence** — temps réel jusqu'à la réponse.
3. **Qualité** — a-t-il trouvé la bonne réponse ? Il faut des prompts aux réponses connues ou
   une grille. Utilise un **mélange de problèmes faciles et vraiment difficiles** — la queue
   difficile est le seul endroit où la différence se voit.

Schéma typique (d'après les mesures publiées par Anthropic) :

- **Travail facile / routinier** (discussion, classification, questions-réponses simples) : la
  courbe de qualité est presque plate. `low` cède ~1–3 points de précision pour ⅓–½ de coût en
  moins, et va plus vite. `max` n'en vaut pas la peine.
- **Travail difficile en plusieurs étapes** (code délicat, longues tâches agentiques,
  raisonnement profond) : un vrai compromis. Code au long cours sur Opus 5 : ~2 points perdus en
  `medium` pour la moitié du coût ; ~8 points perdus en `low` pour un quart du coût.
- **Rendements décroissants au sommet :** `max` ne prend l'avantage sur `high` / `xhigh` que sur
  les problèmes les plus durs. Ne monte à `max` qu'après avoir mesuré que le niveau inférieur
  laisse de la qualité sur la table.

Indicateur bon marché sans notation formelle : lance le même prompt difficile ~5 fois à chaque
niveau et juge à l'œil la cohérence des réponses et le taux d'erreur.

---

## 4. Comment le modèle distingue une tâche difficile d'une facile, et quand il s'arrête

### Il n'y a pas de détecteur de difficulté séparé

Rien ne classe ton prompt comme « facile » ou « difficile » à l'avance. Le jugement **émerge du
modèle lui-même** et se fait *pendant* qu'il travaille.

Pendant l'entraînement, le modèle a été récompensé pour trouver les bonnes réponses
**efficacement** — raisonner beaucoup quand ça changeait le résultat, ne pas raisonner quand ça
ne changeait rien. Il a appris à lire les mêmes indices de difficulté qu'une personne :

- Une réponse plausible est-elle venue immédiatement, ou pas ?
- Plusieurs parties ? Des contraintes qui se contredisent ?
- Une première tentative dans le brouillon fait-elle apparaître une complication ?
- La question est-elle ambiguë ?

L'évaluation est donc **continue et auto-correctrice** : le modèle peut commencer à réfléchir,
découvrir que le problème est plus profond qu'il n'en avait l'air, et continuer — ou constater
que c'est de la routine et conclure tôt. C'est la « réflexion adaptative » : le modèle décide
dynamiquement *quand* et *combien*.

### Ce que l'effort change

L'effort ne donne au modèle ni règle ni nombre de tokens. Il **déplace l'endroit où le modèle
trace la ligne « j'ai fini de réfléchir »** :

- `low` → s'arrêter dès qu'il y a une réponse plausible, même s'il reste un peu d'incertitude.
- `max` → ne pas s'arrêter là : la vérifier, essayer une autre approche, considérer les cas
  limites, traquer l'erreur, même quand la réponse actuelle semble juste.

À réglage égal, le modèle dépense toujours plus sur un prompt difficile que sur un facile.
L'effort monte ou descend toute la courbe ; il ne l'aplatit pas.

**Analogie :** un joueur d'échecs avec une cadence de jeu. Blitz ou partie lente, c'est le même
joueur avec le même niveau — le budget de temps change le nombre de coups candidats qu'il
examine avant de jouer. Dans les deux cadences, il passe toujours plus de temps sur une position
tactique tranchante que sur une reprise évidente.

### Comment l'« arrêt » se produit vraiment

Le modèle génère des tokens de brouillon et, à un moment, émet un signal interne qui termine la
phase de réflexion et bascule vers la réponse visible. Cette décision « continuer à réfléchir ou
répondre maintenant » est elle-même un comportement appris, ajusté par le niveau d'effort, qui a
été intégré pendant l'entraînement en récompensant le modèle sous différents budgets d'effort.

C'est un mécanisme **souple** — l'effort oriente un jugement, ce n'est pas un plafond dur. Les
plafonds durs sont des fonctionnalités séparées :
- `max_tokens` — une coupure imposée que le modèle ne voit pas.
- *task budgets* — une allocation de tokens explicite sur laquelle le modèle règle son rythme.

### Ce n'est pas parfait

Le modèle peut mal juger — s'arrêter trop tôt sur quelque chose de subtil, ou s'acharner sur
quelque chose de simple. D'où un schéma de coût courant : **tout lancer en `low`, relancer
automatiquement seulement les échecs à un effort plus élevé.** C'est reconnaître que
l'estimation de difficulté du modèle est bonne mais pas fiable.

---

## 5. Niveaux d'effort — exemples et cas d'usage (Opus & Sonnet)

L'effort signifie la même chose sur les deux modèles. La différence : **Opus a un plafond plus
haut en raisonnement difficile**, donc sur une tâche donnée Sonnet a souvent besoin d'un cran
d'effort *de plus* pour égaler Opus — et sur les tâches les plus dures, Sonnet n'y arrivera à
aucun effort (signal pour changer de modèle, pas pour pousser l'effort).

### En un coup d'œil

| Effort | Pour | Coût vs `high` | Usage typique |
|---|---|---|---|
| **low** | Réponses éclair, travail mécanique | ~¼–⅓ | classification, extraction, modifications simples, sous-agents |
| **medium** | Travail routinier avec un peu de jugement | ~⅔–¾ | résumés, brouillons, petites relectures de code, réponses de support |
| **high** *(défaut)* | Résolution de problèmes générale | référence | coder une fonctionnalité, déboguer, questions de conception, analyse |
| **xhigh** | Longues sessions agentiques, code difficile | ~1,5–2× | changements sur plusieurs fichiers avec tests, débogage dans une grosse base de code |
| **max** | La justesse avant le coût | ~2–4× | bugs de sécurité/concurrence, preuves, migrations en prod, recherche approfondie |

### `low`
Réfléchit à peine — presque directement à la réponse.
- « Dans laquelle de ces 5 catégories va ce ticket ? »
- Extraire les lignes et les totaux d'un texte de facture
- « Convertis ce JSON en YAML » / corriger une mise en forme markdown
- « Que fait le flag `--squash` ? »
- Travail de fond pour un sous-agent : « lis ces 30 fichiers, liste ceux qui importent `requests` »
- Modifications de code d'une ligne avec une spec claire : « ajoute une vérification de null à la ligne 40 »
- Petites retouches de ton / de formulation

**Opus vs Sonnet :** le point fort de Sonnet. Opus en `low` est généralement gaspillé ici —
utilise-le seulement pour des sous-agents à l'intérieur d'un workflow déjà sur Opus.

### `medium`
Réfléchit brièvement — assez pour organiser, pas pour explorer des alternatives.
- Résumer un document de 20 pages ou la transcription d'une réunion
- Rédiger un e-mail courant, une docstring, une entrée de changelog
- Relire un petit diff autonome
- Répondre à une question de support dont la réponse est connue
- Refactoriser une fonction dont la forme est bien comprise
- Des questions de recherche où les sources sont évidentes et où il faut juste une synthèse

**Opus vs Sonnet :** Sonnet en `medium` gère l'essentiel du « travail de bureau ». Utilise Opus
en `medium` quand le contenu est dense ou que les enjeux sont plus élevés. `medium` égale la
précision de `high` sur les tâches de recherche/connaissance pour 70–85 % du coût — un bon défaut
pour le travail hors code, sur les deux modèles.

### `high` (défaut)
Le réglage généraliste sûr. À utiliser dès que tu hésites.
- Implémenter une fonctionnalité qui couvre deux ou trois fichiers
- Déboguer un bug qui ne saute pas aux yeux dans la trace de pile
- « File d'attente ou tâche cron ici ? » — compromis de conception
- Synthèse de recherche multi-sources avec une vraie conclusion
- Rédiger un document technique ou une analyse qui demandent structure et jugement

**Opus vs Sonnet :** Opus en `high` est le défaut pour tout ce qui demande de l'intelligence.
Sonnet en `high` est un bon rapport qualité-prix pour du code qui ne s'étale pas — il égale
souvent un modèle de la génération précédente à son effort maximal.

### `xhigh`
Les longues sessions riches en outils où le modèle doit planifier, agir, vérifier, se
rattraper — le défaut de Claude Code.
- Un changement sur plusieurs fichiers où il édite, lance les tests, lit les échecs, itère
- Traquer un bug à travers une grosse base de code inconnue
- Un problème algorithmique difficile
- Toute boucle agentique à nombreuses étapes où un mauvais virage au début gâche tout le passage

**Opus vs Sonnet :** présenté comme le meilleur réglage pour l'essentiel du travail de code /
agentique sur Sonnet 5. Sur Opus, c'est le cran à franchir quand `high` peine visiblement sur une
longue tâche. Sonnet en `xhigh` est un vrai bon calcul — essaie-le avant de passer à Opus.

### `max`
Seulement quand la justesse compte plus que le coût, ou que tu as mesuré que `xhigh` laisse
encore de la qualité sur la table.
- Un bug de concurrence / de condition de course
- Un changement sensible pour la sécurité
- Un script de migration qui touche une seule fois des données de production
- Preuves mathématiques, conception d'algorithmes — partout où un petit faux pas invalide tout
- Recherche approfondie sur plusieurs sous-sujets (le seul cas où *chaque* cran d'effort continue
  d'ajouter de la qualité mesurable)
- Une production à fort enjeu, en un seul coup, que tu ne reliras pas ligne par ligne

**Opus vs Sonnet :** une tâche `max` a généralement aussi besoin du plafond d'Opus. Sonnet en
`max` coûte cher et ne peut pas combler un vrai écart de capacité.

---

## 6. Comment choisir, vite

1. **Mécanique ou en gros volume ?** → `low`, sur Sonnet.
2. **Travail routinier avec un peu de jugement ?** → `medium`. Descends depuis `high` ici une
   fois que tu as vérifié par sondage que la qualité tient.
3. **Pas sûr / code général / analyse ?** → `high` sur Opus. Le défaut honnête.
4. **Longue session de code agentique ?** → `xhigh`. Essaie d'abord Sonnet en `xhigh` ; Opus en
   `xhigh` s'il cale.
5. **Une erreur ici coûte cher ou ne sera pas relue ?** → `max` sur Opus.

Deux règles empiriques :

- **Avant de construire une cascade « Sonnet-low + escalade vers Opus-high », essaie simplement
  Opus en `low` ou `medium`.** Sur les modèles les plus récents, un effort plus bas égale souvent
  une configuration antérieure à coût similaire, avec bien moins de tuyauterie. (Aussi : les
  caches sont par modèle, donc une cascade perd la réutilisation du cache entre ses modèles.)
- **Ces courbes dépendent de la tâche.** Les chiffres ici sont les mesures de benchmark publiées
  par Anthropic ; le seul moyen de connaître les tiens est de lancer les mêmes 10–20 vrais prompts
  à deux niveaux adjacents et de comparer coût, latence, et si les réponses se sont vraiment
  améliorées.

---

## 7. Faits de référence

- L'effort se règle via `output_config: {effort: "low"|"medium"|"high"|"xhigh"|"max"}`
  (dans `output_config`, pas au premier niveau). Disponible en GA, sans en-tête beta. Défaut `high`.
- Opus 5 et Sonnet 5 supportent tous deux les cinq niveaux. `xhigh` est arrivé avec Opus 4.7.
- Utilise la réflexion adaptative (`thinking: {type: "adaptive"}`) avec l'effort pour le meilleur
  compromis coût/qualité. Sur Opus 5, la réflexion est activée par défaut.
- `thinking.display` : `"summarized"` renvoie un résumé lisible du raisonnement ;
  `"omitted"` (défaut sur les modèles actuels) diffuse des blocs de réflexion vides. L'affichage
  ne contrôle que la visibilité — la réflexion a lieu et est facturée pareil dans tous les cas. La
  chaîne de pensée brute n'est jamais exposée.
- Changer l'effort en cours de conversation invalide le cache de prompt (sauf via le message
  système d'effort par message sur Opus 5 / Fable 5.1). Teste chaque niveau d'effort dans une
  session séparée pour une comparaison honnête.
- Tarifs (selon l'instantané du skill du 2026-06-24) : Opus 5 5 $ en entrée / 25 $ en sortie par
  1M tokens ; Sonnet 5 2 $ en entrée / 10 $ en sortie par 1M. Vérifie toujours avec les tarifs
  actuels.
- Ordre des leviers de coût, indépendamment du modèle : d'abord les gains gratuits (cache de
  prompt, hygiène des entrées, hygiène des boucles, hygiène des sorties, batch), *ensuite* les
  compromis (effort → budgets → choix du modèle). L'effort est le premier levier qui échange de la
  qualité.
