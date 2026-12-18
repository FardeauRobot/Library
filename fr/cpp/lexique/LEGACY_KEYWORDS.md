# `auto` / `register` / `asm` / `export` — les fossiles du C++98

> 🇬🇧 [English version](../../../en/cpp/lexique/LEGACY_KEYWORDS.md)

> **En bref.** Quatre mots-clés qui existent en C++98 mais que tu n'écriras jamais utilement. Ils comptent pour une seule raison : **`auto` veut dire quelque chose de complètement différent en C++98 et en C++ moderne**, et les évaluateurs adorent cette question.

Voir aussi : [`STATIC.md`](STATIC.md) · [`EXTERN.md`](EXTERN.md) · [`TYPEDEF.md`](TYPEDEF.md)

---

## 1. `auto` — la question piège

En **C++98**, `auto` est un *spécificateur de classe de stockage* qui signifie « durée de stockage automatique » — c.-à-d. une simple locale sur la pile. Ce qui est déjà le défaut, donc 100 % redondant :

```cpp
auto int x = 5;   // C++98: same as `int x = 5;` — legal, pointless
```

En **C++11+**, le mot-clé a été recyclé pour la déduction de type :

```cpp
auto x = 5;       // C++11: compiler deduces int — FORBIDDEN at 42
```

> **La réponse en évaluation :** « `auto` existe en C++98 mais seulement comme spécificateur de stockage ; le `auto` de déduction de type est du C++11, donc interdit par le sujet. » Même histoire de recyclage C++98/C++11 que les alias [`USING.md`](USING.md).

## 2. `register` — un indice que personne n'écoute

```cpp
register int i;   // "please keep i in a CPU register"
```

Les compilateurs modernes ignorent complètement l'indice — leurs allocateurs de registres font mieux que toi. Seul effet visible en C++98 : tu ne peux pas prendre l'adresse d'une variable `register`... sauf que les compilateurs le font à peine respecter non plus. Déprécié en C++11, supprimé en C++17.

## 3. `asm` — assembleur en ligne

```cpp
asm("nop");       // inject raw assembly
```

Standard de nom seulement — la syntaxe et le comportement dépendent de l'implémentation (`asm volatile (...)` façon GCC, etc.). Territoire du noyau et des pilotes. À 42 : jamais.

## 4. `export` — le mot-clé qui n'a jamais marché

Censé permettre aux définitions de templates de vivre dans des `.cpp` plutôt que dans des headers. Exactement **un** frontal de compilateur l'a jamais implémenté (EDG) ; tous les autres ont refusé. Supprimé en C++11. Les templates restent dans les headers — voir [`TEMPLATE.md`](TEMPLATE.md) pour savoir pourquoi (la monomorphisation a besoin du source).

---

## Bilan

| Mot-clé | Sens en C++98 | Destin | L'écrire un jour ? |
|---|---|---|---|
| `auto` | stockage automatique (le défaut de toute façon) | recyclé en C++11 pour la déduction de type | ❌ — mais connais le piège |
| `register` | indice de registre | supprimé en C++17 | ❌ |
| `asm` | assembleur en ligne | toujours là, dépendant de l'implémentation | ❌ |
| `export` | templates hors des headers | jamais implémenté, supprimé en C++11 | ❌ |
