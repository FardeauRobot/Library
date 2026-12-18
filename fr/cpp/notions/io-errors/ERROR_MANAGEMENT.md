# La gestion des erreurs en C++ — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/io-errors/ERROR_MANAGEMENT.md)

> **Zoom sur le mot-clé :** [`TRY/CATCH/THROW`](../../lexique/TRY_CATCH_THROW.md)

Un guide complet pour bien échouer en C++ — codes de retour, état des flux, et toute la machinerie des exceptions — avec une référence de chaque classe d'exception standard que tu rencontreras.

## Table des matières

1. [Les trois stratégies](#1.%20Les%20trois%20stratégies)
2. [Codes de retour](#2.%20Codes%20de%20retour)
3. [Vérifications de l'état des flux](#3.%20Vérifications%20de%20l'état%20des%20flux)
4. [Exceptions — les bases](#4.%20Exceptions%20%E2%80%94%20les%20bases)
5. [Ce qui se passe vraiment quand tu fais `throw`](#5.%20Ce%20qui%20se%20passe%20vraiment%20quand%20tu%20fais%20throw)
6. [La hiérarchie des exceptions standard](#6.%20La%20hiérarchie%20des%20exceptions%20standard)
7. [Chaque classe d'exception standard, expliquée](#7.%20Chaque%20classe%20d'exception%20standard%2C%20expliquée)
8. [Attraper — bonnes pratiques](#8.%20Attraper%20%E2%80%94%20bonnes%20pratiques)
9. [Relancer](#9.%20Relancer)
10. [Classes d'exception personnalisées](#10.%20Classes%20d'exception%20personnalisées)
11. [Exceptions dans les constructeurs](#11.%20Exceptions%20dans%20les%20constructeurs)
12. [Exceptions dans les destructeurs — zone dangereuse](#12.%20Exceptions%20dans%20les%20destructeurs%20%E2%80%94%20zone%20dangereuse)
13. [Spécifications `throw` (C++98) et `noexcept` (moderne)](#13.%20Spécifications%20throw%20%28C%2B%2B98%29%20et%20noexcept%20%28moderne%29)
14. [Garanties de sûreté face aux exceptions](#14.%20Garanties%20de%20sûreté%20face%20aux%20exceptions)
15. [Performance — le vrai coût](#15.%20Performance%20%E2%80%94%20le%20vrai%20coût)
16. [Quand utiliser les exceptions (et quand ne pas le faire)](#16.%20Quand%20utiliser%20les%20exceptions%20%28et%20quand%20ne%20pas%20le%20faire%29)
17. [Pièges courants](#17.%20Pièges%20courants)
18. [Antisèche de décision](#18.%20Antisèche%20de%20décision)
19. [Utilitaires du projet modèle](#19.%20Utilitaires%20du%20projet%20modèle)
20. [En bref](#20.%20En%20bref)

---

## 1. Les trois stratégies

Le C++ a trois façons de signaler que quelque chose s'est mal passé, à peu près de la plus simple à la plus puissante :

| Stratégie | Quand l'utiliser |
|---|---|
| **Codes de retour** | Petits programmes, validation d'arguments, enveloppes simples autour d'appels système. |
| **Indicateurs d'état des flux** | Chaque fois que tu lis/écris avec `<iostream>` ou `<fstream>`. |
| **Exceptions** | Erreurs profondes dans la pile d'appels, échecs de constructeurs, frontières de bibliothèques. |

Elles se combinent. Un vrai programme utilise les trois — les flux signalent leurs propres échecs, ton code les enveloppe dans des codes de retour aux frontières fines, et les exceptions remontent les erreurs de plusieurs niveaux d'un coup.

---

## 2. Codes de retour

Le schéma classique à la C : la fonction renvoie une valeur qui dit à l'appelant si elle a réussi.

```cpp
#define OK  0
#define ERR 1

int open_file(const std::string& path)
{
    std::ifstream file(path.c_str());
    if (!file)
    {
        std::cerr << "Error: cannot open " << path << std::endl;
        return (ERR);
    }
    // ...
    return (OK);
}

int main()
{
    if (open_file("data.txt") != OK)
        return (ERR);
}
```

**Forces :** aucune machinerie, aucun coût à l'exécution, facile à raisonner.
**Faiblesse :** les appelants peuvent oublier de vérifier — les échecs silencieux sont le bug classique.

---

## 3. Vérifications de l'état des flux

Les flux (`std::ifstream`, `std::ofstream`, `std::cin`) maintiennent leurs propres indicateurs qui te disent si la dernière opération a réussi.

```cpp
std::ifstream file("data.txt");

// Check 1: did it open?
if (!file)                         // same as file.fail()
    return (err_msg("Cannot open file"));

// Check 2: read loop (stops on EOF or error)
std::string line;
while (std::getline(file, line))
    std::cout << line << std::endl;

// Check 3: WHY did the loop stop?
if (file.bad())                    // serious I/O error (disk failure, etc.)
    return (err_msg("Read error"));
// if file.eof() — normal end of file, not an error
```

### Les quatre bits d'état

| Indicateur | Signification                               | Grave ?     |
|-----------|----------------------------------------------|-------------|
| `good()`  | Tout va bien                                 | Non         |
| `eof()`   | Fin de fichier atteinte                      | Non         |
| `fail()`  | Erreur logique (mauvais format, ouverture impossible) | Oui |
| `bad()`   | Flux cassé (erreur matérielle/OS)            | Très        |

`fail()` implique que `good()` est faux. `bad()` implique que `fail()` est vrai. `eof()` est indépendant — une lecture peut réussir et positionner `eof()` parce qu'elle a justement atteint la fin.

### Exceptions sur demande pour les flux

Si tu préfères des E/S à base d'exceptions, les flux peuvent lancer sur certains bits :

```cpp
std::ifstream file;
file.exceptions(std::ios::failbit | std::ios::badbit);
file.open("data.txt");    // now throws std::ios_base::failure on failure
```

La plupart du code 42 utilise de simples vérifications d'indicateurs ; c'est juste bon à savoir.

---

## 4. Exceptions — les bases

Une **exception** est un objet qui représente une erreur et remonte automatiquement la pile d'appels jusqu'à ce que quelqu'un l'attrape.

### Lancer

```cpp
#include <stdexcept>

void divide(int a, int b)
{
    if (b == 0)
        throw std::invalid_argument("Division by zero");
    std::cout << a / b << std::endl;
}
```

### Attraper

```cpp
int main()
{
    try
    {
        divide(10, 0);
    }
    catch (const std::exception& e)      // catches any standard exception
    {
        std::cerr << "Error: " << e.what() << std::endl;
        return (1);
    }
}
```

### La forme de base

```cpp
try
{
    risky();                              // code that might throw
}
catch (const SpecificType& e)             // first match wins
{
    // ran only if `risky()` threw something compatible with SpecificType
}
catch (const std::exception& e)           // fallback
{
    // any std::exception descendant not caught above
}
// execution resumes here normally, whichever branch ran (if any)
```

Trois règles à mémoriser :

- Un bloc `try` **doit** être suivi d'au moins un `catch`.
- Les `catch` sont essayés **de haut en bas** ; le premier type compatible gagne.
- Si aucun `catch` ne correspond, l'exception continue de remonter la pile d'appels.

---

## 5. Ce qui se passe vraiment quand tu fais `throw`

### Étape 1 — l'objet exception est copié dans un stockage sûr

L'objet lancé est copié dans une zone mémoire cachée gérée par le runtime — **pas** la pile, parce que la pile est sur le point d'être détruite. C'est pourquoi il est sûr de lancer une variable locale : le runtime l'a déjà dupliquée.

```cpp
void foo() {
    std::runtime_error err("boom");
    throw err;         // `err` is copied into exception storage
}                      // `err` itself is destroyed here — the copy survives
```

### Étape 2 — le déroulement de la pile

Le runtime **remonte** la pile d'appels, cadre par cadre, à la recherche d'un `catch` compatible. Pour chaque cadre qu'il quitte, il **exécute les destructeurs** de chaque objet local de ce cadre, dans l'ordre inverse de construction, avant de jeter le cadre.

C'est le mécanisme qui fait marcher le **RAII** :

```cpp
void bar() {
    std::ifstream file("data.txt");   // resource acquired
    std::vector<int> buf(1000);       // another resource

    mayThrow();                       // if this throws...
    // ...on the way out, buf's destructor runs, then file's destructor runs
    // → file is flushed & closed, memory is freed, automatically
}
```

C'est la **raison fondamentale de préférer les exceptions à `exit()`** : `exit()` saute le déroulement, donc aucun de ces destructeurs ne s'exécute.

### Étape 3 — le catch s'exécute (ou `std::terminate`)

Quand le déroulement trouve un `catch` compatible, il s'arrête, lie l'exception au paramètre du `catch`, et exécute le gestionnaire.

Si l'exception atteint `main()` sans être attrapée, le runtime appelle `std::terminate()`, qui par défaut appelle `std::abort()` — ton programme meurt brutalement, en général sans exécuter les destructeurs des objets statiques restants. Mets **toujours** un `catch (const std::exception&)` de premier niveau dans `main` comme filet de sécurité.

---

## 6. La hiérarchie des exceptions standard

Toutes les exceptions standard dérivent de `std::exception`. Il y a deux grandes familles en dessous — `std::logic_error` (erreurs du programmeur) et `std::runtime_error` (ce qui échoue à l'exécution) — plus plusieurs enfants directs pour des situations précises.

```
std::exception                       <exception>      base — has .what()
│
├── std::bad_alloc                   <new>            'new' failed
├── std::bad_cast                    <typeinfo>       dynamic_cast of a reference failed
├── std::bad_typeid                  <typeinfo>       typeid on null polymorphic pointer
├── std::bad_exception               <exception>      dynamic-spec violation (C++98 quirk)
├── std::ios_base::failure           <ios>            stream error (when opted in)
│
├── std::logic_error                 <stdexcept>      "this shouldn't happen if the code is correct"
│   ├── std::invalid_argument                         bad argument
│   ├── std::domain_error                             value outside mathematical domain
│   ├── std::length_error                             container/string past max size
│   └── std::out_of_range                             index past valid range
│
└── std::runtime_error               <stdexcept>      "can happen even when the code is correct"
    ├── std::range_error                              result outside representable range
    ├── std::overflow_error                           arithmetic overflow
    └── std::underflow_error                          arithmetic underflow
```

### La ligne de partage mentale

> **`logic_error`** = « ça ne devrait pas arriver si le code est correct » — passer un mauvais argument, accéder hors limites, violer un invariant.
> **`runtime_error`** = « ça peut arriver même si le code est correct » — un fichier absent, un réseau en panne, une conversion qui produit une valeur non représentable.

Cette distinction est toute la raison d'être des deux familles. Si tu ne sais pas de laquelle dériver pour une exception personnalisée, demande-toi : « un programme parfait pourrait-il quand même tomber dessus ? ». Si oui → `runtime_error`. Si non → `logic_error`.

---

## 7. Chaque classe d'exception standard, expliquée

Chaque entrée indique : le header où elle vit, quand la bibliothèque standard la lance, et quand tu pourrais la lancer toi-même.

### `std::exception` — la racine

- **Header :** `<exception>`
- **Rôle :** classe de base de tout le standard. Jamais lancée directement par la bibliothèque ; généralement attrapée comme type de base « filet de sécurité ».
- **Interface :** un membre virtuel important — `virtual const char* what() const throw();` — renvoie un message lisible.

```cpp
try { /* ... */ }
catch (const std::exception& e) {
    std::cerr << e.what() << '\n';
}
```

---

### `std::bad_alloc` — échec d'allocation

- **Header :** `<new>`
- **Lancée quand :** `new` échoue à allouer de la mémoire, ou qu'une opération de conteneur qui a besoin de mémoire ne peut pas l'obtenir.
- **L'attraper :** rarement utile de la gérer spécifiquement — sur les OS modernes, manquer de mémoire signifie en général que le processus va bientôt mourir de toute façon.

```cpp
try {
    int *huge = new int[std::size_t(-1) / 2];   // absurdly big
}
catch (const std::bad_alloc& e) {
    std::cerr << "out of memory: " << e.what() << '\n';
}
```

La forme `new (std::nothrow) T` évite l'exception et renvoie `NULL` à la place.

---

### `std::bad_cast` — downcast de référence raté

- **Header :** `<typeinfo>`
- **Lancée quand :** `dynamic_cast` convertit une **référence** vers un type que l'objet n'est pas réellement. (Les versions pointeur de `dynamic_cast` renvoient `NULL` au lieu de lancer.)

```cpp
class Base { public: virtual ~Base() {} };
class Derived : public Base {};
class Other   : public Base {};

Base *b = new Other;
try {
    Derived& d = dynamic_cast<Derived&>(*b);    // throws
}
catch (const std::bad_cast& e) {
    std::cerr << "wrong type: " << e.what() << '\n';
}
```

Tu la rencontreras en CPP06.

---

### `std::bad_typeid` — `typeid` sur un pointeur polymorphe nul

- **Header :** `<typeinfo>`
- **Lancée quand :** tu appliques `typeid` à une expression qui déréférence un pointeur nul d'un type polymorphe.

```cpp
Base *b = NULL;
try {
    std::cout << typeid(*b).name();   // throws
}
catch (const std::bad_typeid& e) { /* ... */ }
```

Obscure — tu n'écriras presque jamais de code qui tombe dessus.

---

### `std::bad_exception` — violation de spécification dynamique C++98

- **Header :** `<exception>`
- **Lancée quand :** une fonction avec une spécification dynamique d'exceptions (`void f() throw(A, B);`) lance quelque chose hors de la spécification, ET que la spécification inclut `std::bad_exception` — le runtime la substitue alors.
- **En pratique :** une curiosité du C++98. Les spécifications dynamiques ont été dépréciées en C++11 et supprimées en C++17.

---

### `std::ios_base::failure` — erreurs de flux (sur demande)

- **Header :** `<ios>`
- **Lancée quand :** tu as activé les exceptions de flux via `stream.exceptions(...)` et qu'un bit correspondant est positionné.

```cpp
std::ifstream f;
f.exceptions(std::ios::failbit | std::ios::badbit);
try {
    f.open("missing.txt");
}
catch (const std::ios_base::failure& e) {
    std::cerr << "I/O error: " << e.what() << '\n';
}
```

Par défaut, les flux ne lancent **pas** — ils positionnent silencieusement des indicateurs (voir §3).

---

### `std::logic_error` — la base des « erreurs du programmeur »

- **Header :** `<stdexcept>`
- **Rôle :** base de la famille des erreurs logiques ; jamais lancée directement par la bibliothèque.
- **Lance-la toi-même quand :** une précondition a été violée — mauvaise entrée de l'appelant, invariant cassé. Préfère un de ses enfants plus précis quand il s'applique.

---

### `std::invalid_argument` — un mauvais argument a atteint une fonction

- **Header :** `<stdexcept>`
- **Lancée par :** le constructeur de `std::bitset` sur une mauvaise entrée ; `std::stoi`/`std::stol` (C++11+) quand la chaîne ne peut pas être analysée.
- **Lance-la toi-même quand :** une fonction a reçu une valeur qui viole son contrat.

```cpp
void setAge(int age) {
    if (age < 0)
        throw std::invalid_argument("age must be non-negative");
}
```

---

### `std::domain_error` — entrée hors du domaine mathématique

- **Header :** `<stdexcept>`
- **Lancée par :** rien dans la bibliothèque standard C++98 (réservée au code utilisateur).
- **Lance-la toi-même quand :** une fonction mathématique est appelée hors de son domaine de validité.

```cpp
double safeSqrt(double x) {
    if (x < 0.0)
        throw std::domain_error("sqrt of negative");
    return std::sqrt(x);
}
```

---

### `std::length_error` — la taille dépasserait le maximum

- **Header :** `<stdexcept>`
- **Lancée par :** `std::string` et `std::vector` quand une opération dépasserait `max_size()`.
- **Lance-la toi-même quand :** la taille demandée pour ton propre type façon conteneur serait insoutenable.

```cpp
try {
    std::string s;
    s.resize(s.max_size() + 1);     // throws
}
catch (const std::length_error& e) { /* ... */ }
```

---

### `std::out_of_range` — index hors de l'intervalle valide

- **Header :** `<stdexcept>`
- **Lancée par :** `vector::at(i)`, `deque::at(i)`, `string::at(i)`, `bitset::operator[]` (avec vérification), `string::substr(pos)` quand `pos > size()`, `map::at(key)` (C++11+).
- **Lance-la toi-même quand :** un appelant passe un index ou une clé invalide.

```cpp
std::vector<int> v(3);
try {
    v.at(10) = 5;                   // throws
}
catch (const std::out_of_range& e) {
    std::cerr << e.what() << '\n';
}
```

Une des exceptions les plus courantes dans les exercices CPP de 42 — surtout en CPP05 et CPP07.

---

### `std::runtime_error` — la base des « échecs à l'exécution »

- **Header :** `<stdexcept>`
- **Rôle :** base de la famille des erreurs d'exécution ; jamais lancée directement par la bibliothèque.
- **Lance-la toi-même quand :** quelque chose a échoué qui *pourrait* échouer dans un programme correct — E/S externes, analyse, acquisition de ressources. C'est la base de travail de tes exceptions personnalisées.

```cpp
class FileNotFound : public std::runtime_error {
public:
    FileNotFound(const std::string& path)
        : std::runtime_error("file not found: " + path) {}
};
```

---

### `std::range_error` — un calcul a produit un résultat hors intervalle

- **Header :** `<stdexcept>`
- **Lancée par :** `std::wstring_convert` (C++11+), et le code utilisateur.
- **Lance-la toi-même quand :** la sortie d'une fonction ne peut pas être représentée.

Moins courante que `overflow_error`/`underflow_error` mais sémantiquement plus large — utilise-la quand le problème est « le *résultat* ne rentre pas », indépendamment du sens arithmétique.

---

### `std::overflow_error` — dépassement arithmétique

- **Header :** `<stdexcept>`
- **Lancée par :** `std::bitset::to_ulong()` quand la valeur ne rentre pas.
- **Lance-la toi-même quand :** une conversion ou un calcul produirait une valeur trop grande.

---

### `std::underflow_error` — dépassement arithmétique par le bas

- **Header :** `<stdexcept>`
- **Lancée par :** rien dans la bibliothèque standard du C++98.
- **Lance-la toi-même quand :** une valeur est descendue sous l'intervalle représentable.

---

### Tableau de référence rapide

| Classe | Header | Lancée par la stdlib quand | Usage typique par l'utilisateur |
|---|---|---|---|
| `exception` | `<exception>` | jamais (base seulement) | non — dérive plutôt |
| `bad_alloc` | `<new>` | `new` échoue | en général la laisser remonter |
| `bad_cast` | `<typeinfo>` | `dynamic_cast<T&>` échoue | rarement |
| `bad_typeid` | `<typeinfo>` | `typeid(*null_ptr)` | rarement |
| `bad_exception` | `<exception>` | violation de spéc. dynamique | jamais — bizarrerie C++98 |
| `ios_base::failure` | `<ios>` | un indicateur de flux se déclenche, si activé | enveloppes de flux |
| `logic_error` | `<stdexcept>` | jamais (base) | base des préconditions |
| `invalid_argument` | `<stdexcept>` | mauvaise init de `bitset` ; échec d'analyse de `stoi` | validation d'arguments |
| `domain_error` | `<stdexcept>` | jamais | fonction mathématique hors domaine |
| `length_error` | `<stdexcept>` | `string`/`vector` dépassent `max_size()` | conteneurs à taille limitée |
| `out_of_range` | `<stdexcept>` | `.at()`, `.substr(pos>size)` | validation d'index/de clé |
| `runtime_error` | `<stdexcept>` | jamais (base) | base des échecs d'exécution |
| `range_error` | `<stdexcept>` | `wstring_convert` | le résultat ne rentre pas |
| `overflow_error` | `<stdexcept>` | `bitset::to_ulong` | dépassement arithmétique |
| `underflow_error` | `<stdexcept>` | jamais | dépassement par le bas |

### Une note sur les ajouts postérieurs au C++98

Le C++11 a ajouté `std::system_error`, `std::nested_exception`, `std::exception_ptr`, et quelques autres. Aucun ne s'applique à ton travail à 42 — `-std=c++98` ignore leur existence. Listés ici seulement pour que tu ne sois pas perdu quand tu les croiseras dans du code réel.

---

## 8. Attraper — bonnes pratiques

### Attrape par référence. Toujours.

```cpp
catch (std::exception e)          // BAD — slices derived exceptions
catch (std::exception* e)         // BAD — pointer-to-what? lifetime issues
catch (const std::exception& e)   // GOOD
```

**Pourquoi pas par valeur ?**
**Le découpage (slicing).** Si tu lances une `std::runtime_error` (dérivée de `std::exception`) et que tu l'attrapes par valeur en tant que `std::exception`, la copie est une simple `std::exception` — la partie dérivée est perdue, y compris d'éventuels champs supplémentaires ou une chaîne `what()` stockée dans la classe dérivée.

**Pourquoi pas par pointeur ?**
La propriété devient ambiguë : est-ce que celui qui attrape fait le `delete` ? Celui qui lance a-t-il alloué sur le tas ou lancé l'adresse d'une locale (qui n'existe plus) ? Lancer et attraper par référence évite toute la question — le runtime possède l'objet exception.

**Pourquoi `const` ?**
Une convention. Tu ne fais presque toujours que lire `e.what()`. Retire le `const` seulement si tu dois modifier l'exception avant de la relancer.

### L'ordre compte — le plus spécifique d'abord

Les `catch` sont comparés **de haut en bas, sans résolution de surcharge**. Le premier type compatible gagne. Ordonne du plus spécifique au plus général :

```cpp
try { /* ... */ }
catch (const std::out_of_range& e)  { /* most specific */ }
catch (const std::logic_error& e)   { /* less specific */ }
catch (const std::exception& e)     { /* most general  */ }
catch (...)                         { /* anything else */ }
```

Si tu inverses l'ordre et mets `std::exception` en premier, il avalera tout ce qui est en dessous et le compilateur t'avertira que les gestionnaires suivants sont inaccessibles.

### Le fourre-tout `catch (...)`

Attrape **n'importe quelle** exception, y compris les non standard (`throw 42;`, `throw "oops";`, ou des types utilisateur qui ne dérivent pas de `std::exception`).

```cpp
catch (...)
{
    std::cerr << "unknown error\n";
    throw;   // optional: rethrow after cleanup
}
```

Utilise-le avec parcimonie. Il est utile dans deux cas :

- Tout en haut de `main()` comme filet de sécurité ultime (après avoir attrapé `std::exception`, par exhaustivité).
- À une frontière de langage (API C, destructeur) où **aucune exception ne doit s'échapper**.

Partout ailleurs, il cache des bugs — tu n'apprends rien sur ce qui s'est mal passé.

---

## 9. Relancer

### Relance simple — `throw;`

Dans un `catch`, `throw;` (sans argument) relance le **même** objet exception. Utilise-le pour journaliser, nettoyer, et laisser une couche supérieure prendre la vraie décision :

```cpp
catch (const std::exception& e)
{
    std::cerr << "DB layer noticed: " << e.what() << '\n';
    throw;   // let the next layer up deal with it
}
```

### Envelopper — lancer une autre exception

Si la couche supérieure n'a pas besoin de connaître la cause de bas niveau, enveloppe-la :

```cpp
catch (const std::ios_base::failure& e)
{
    throw ConfigLoadError("bad config file: " + std::string(e.what()));
}
```

Règle empirique : relance quand la couche du dessus est mieux placée pour décider ; enveloppe quand tu veux cacher le vocabulaire de la couche du dessous.

---

## 10. Classes d'exception personnalisées

Pour des erreurs parlantes, dérive de `std::exception` (ou d'un de ses enfants) et redéfinis `what()`.

### Le chemin le plus simple — dériver de `std::runtime_error`

```cpp
#include <stdexcept>

class FileError : public std::runtime_error
{
public:
    FileError(const std::string& path)
        : std::runtime_error("Cannot open: " + path) {}
};

// Usage:
throw FileError("/tmp/missing.txt");
// Catchable as: FileError, std::runtime_error, or std::exception
```

C'est le schéma le plus courant — le constructeur de `std::runtime_error` prend une `std::string` et la stocke ; `what()` renvoie cette chaîne. Tu hérites de tout ce dont tu as besoin.

### Le chemin façon 42 — dériver de `std::exception`

CPP05 t'entraîne précisément à créer des classes d'exception en dérivant directement de `std::exception` et en redéfinissant `what()` toi-même :

```cpp
class GradeTooHighException : public std::exception {
public:
    virtual const char* what() const throw() {
        return "Grade is too high";
    }
};
```

Deux choses à noter dans cette signature :
- `virtual` — elle est héritée en virtuelle de `std::exception` ; la répéter est une habitude.
- `throw()` — une **spécification d'exceptions C++98** vide qui signifie « cette fonction elle-même ne lance rien ». Tu dois la répéter en redéfinissant, sinon le compilateur se plaint d'une spécification incompatible.

### De quelle base dériver, et quand

| Parent | À utiliser pour |
|---|---|
| `std::exception` | Tu veux un contrôle total ; tu renvoies un message fixe. |
| `std::runtime_error` | Tu veux attacher facilement un message `std::string`. Échec d'exécution. |
| `std::logic_error` | Même facilité que runtime_error, mais pour les erreurs du programmeur. |
| `std::invalid_argument` / `std::out_of_range` / ... | Tu veux le message *et* le type sémantique. |

---

## 11. Exceptions dans les constructeurs

Les constructeurs n'ont **pas de valeur de retour**. Si l'initialisation échoue, les exceptions sont le *seul* moyen propre de le signaler.

Quand un constructeur lance :

- L'objet est considéré comme **jamais construit**.
- Son destructeur n'est **pas appelé**.
- Mais les destructeurs des **sous-objets membres déjà construits** **sont** appelés (dans l'ordre inverse).

```cpp
class Connection {
    Socket s;       // constructed first
    Buffer b;       // constructed second
public:
    Connection() : s(...), b(...) {
        if (!s.alive()) throw std::runtime_error("dead socket");
    }
    ~Connection() { /* ... */ }
};
```

Si le constructeur de `b` lance, `s` est détruit (il était déjà construit), mais `~Connection` ne s'exécute **pas** — parce que la `Connection` n'a jamais complètement existé.

C'est pourquoi exceptions + RAII se combinent si bien : une construction ratée ne laisse aucun zombie à moitié construit, et aucune ressource ne fuit.

---

## 12. Exceptions dans les destructeurs — zone dangereuse

**Règle empirique : les destructeurs ne doivent pas lancer.**

Si un destructeur lance alors qu'une autre exception est déjà en train de remonter (c.-à-d. pendant le déroulement de la pile), le runtime appelle immédiatement `std::terminate()`. Pas de seconde chance.

```cpp
class Bad {
public:
    ~Bad() {
        throw std::runtime_error("nope");   // if this runs during unwinding → terminate
    }
};
```

Si un destructeur fait un nettoyage risqué (vider une socket réseau, par exemple), enveloppe-le pour que rien ne s'échappe :

```cpp
~MyClass() {
    try { flush(); }
    catch (...) { /* log but do not rethrow */ }
}
```

---

## 13. Spécifications `throw` (C++98) et `noexcept` (moderne)

Comme tu travailles en C++98 (`-std=c++98`), tu verras :

```cpp
void foo() throw();                // C++98 — promises no exceptions
void bar() throw(std::exception);  // C++98 — only std::exception may escape
```

Ce sont les **spécifications dynamiques d'exceptions** — dépréciées en C++11 et supprimées en C++17. En C++ moderne, le remplaçant est :

```cpp
void foo() noexcept;               // C++11+
```

Pour les modules C++98 de 42, tu as surtout besoin de savoir qu'elles existent — et en particulier que **`throw()` après la signature d'une fonction membre est standard quand on redéfinit `std::exception::what()`** :

```cpp
virtual const char* what() const throw();
```

Tu l'écris pour correspondre à la spécification de la classe de base ; l'omettre est une erreur de compilation sur les chaînes strictes.

---

## 14. Garanties de sûreté face aux exceptions

Quand tu écris une fonction qui peut lancer, elle offre l'une de quatre garanties :

| Niveau        | Signification                                                                     |
|---------------|-----------------------------------------------------------------------------------|
| **No-throw**  | Ne lance jamais. (Destructeurs, `swap`, opérations de déplacement devraient viser ça.) |
| **Forte**     | Si elle lance, l'état du programme est inchangé (transactionnel).                 |
| **De base**   | Si elle lance, pas de fuite ni d'invariant cassé, mais l'état peut être modifié.  |
| **Aucune**    | Si elle lance, tout est possible. À éviter.                                       |

Les conteneurs de la STL offrent surtout la garantie **forte** ou **de base**. Savoir quelle garantie offre ton code est une grande partie de l'écriture de C++ sûr face aux exceptions.

La technique typique pour une garantie forte est l'**idiome copy-and-swap** : tout faire sur une copie à part, et ne valider les changements (via un `swap` qui ne lance pas) qu'une fois tout terminé sans encombre.

---

## 15. Performance — le vrai coût

Deux catégories de coût :

- **Coût nul quand rien ne lance.** Les compilateurs modernes utilisent un déroulement à base de tables : aucune vérification à l'exécution à chaque appel ; le coût n'est payé que lorsqu'une exception est réellement lancée.
- **Très cher quand une exception est lancée.** Le déroulement de la pile parcourt les cadres, lit les tables de déroulement, exécute les destructeurs — des ordres de grandeur plus lent qu'un simple `return`.

**À retenir :** les exceptions sont pour les chemins *exceptionnels*. Ne les utilise pas comme flot de contrôle pour la logique normale (par ex. « non trouvé » dans une recherche de map). Utilise-les pour des conditions qui doivent arrêter l'opération en cours.

---

## 16. Quand utiliser les exceptions (et quand ne pas le faire)

### Utilise-les quand :

- **Les erreurs se produisent profondément dans la pile d'appels.** Une fonction à 8 niveaux de profondeur trouve un fichier corrompu. Faire remonter des codes de retour à travers 8 fonctions, c'est du bruit. Un `throw`, un `catch` dans `main` — terminé.
- **Un constructeur échoue.** Le seul moyen propre pour `Sed O_Content(path, a, b)` de signaler « le chemin n'existe pas », c'est de lancer.
- **Tu veux un nettoyage garanti en cas d'échec.** Combinées au RAII, les exceptions garantissent que les `ifstream`/`ofstream`/`vector`/détenteurs de mutex locaux libèrent leurs ressources même quand ça tourne mal.
- **Tu traverses une frontière de bibliothèque qui lance.** `std::stoi` lance `std::invalid_argument` ; `vector::at` lance `std::out_of_range`. Il te faut un `catch` ou le programme meurt.
- **Dans `main`, comme filet de sécurité ultime.**

```cpp
int main(int argc, char** argv) {
    try {
        return run(argc, argv);
    }
    catch (const std::exception& e) {
        std::cerr << "fatal: " << e.what() << '\n';
        return 1;
    }
    catch (...) {
        std::cerr << "fatal: unknown error\n";
        return 1;
    }
}
```

### Ne les utilise PAS :

- **Pour des résultats attendus.** « L'utilisateur a tapé une mauvaise commande » n'est pas exceptionnel — c'est une entrée courante. Gère-le avec un code de retour ou une fonction de validation.
- **Dans des boucles serrées / chemins critiques.** Lancer est lent. N'utilise pas les exceptions comme flot de contrôle dans du code où la performance compte.
- **À travers une frontière d'API C.** Le C ne comprend pas les exceptions C++. Si tu exposes une fonction au C, enveloppe son corps dans `try { ... } catch (...) { return -1; }`.
- **Dans les destructeurs.** Voir §12.
- **Dans les gestionnaires de signaux.** Comportement indéfini.

---

## 17. Pièges courants

### Ne boucle pas sur `eof()`

```cpp
// BAD — processes last line twice
while (!file.eof())
{
    std::getline(file, line);
    process(line);              // runs once more after the real last line
}

// GOOD — stops as soon as read fails
while (std::getline(file, line))
    process(line);
```

### N'attrape pas tout en silence

```cpp
// BAD — hides bugs
try { doStuff(); }
catch (...) { }                 // swallowed, you'll never know what broke

// GOOD — at least log
try { doStuff(); }
catch (const std::exception& e)
{
    std::cerr << "Error: " << e.what() << std::endl;
    return (1);
}
```

### N'ignore pas les valeurs de retour

```cpp
// BAD
open_file("data.txt");          // what if it failed?

// GOOD
if (open_file("data.txt") != OK)
    return (ERR);
```

### Ne lance pas un pointeur ou un littéral

```cpp
throw "oops";      // throws a const char* — valid but annoying to catch
throw 42;          // throws an int — catch with catch(int)
throw new Err();   // throws a pointer — who deletes it? DON'T
```

Lance toujours un **objet** qui dérive de `std::exception`.

### Souviens-toi qu'un `catch` ne boucle pas

Un `catch` s'exécute **une seule fois**. Si le gestionnaire lui-même lance, tu repars en mode déroulement à partir de ce point. Il n'y a pas de nouvelle tentative automatique.

### Attraper ce que tu ne sais pas gérer

Si un `catch` ne peut pas récupérer de façon sensée, ne l'attrape pas — laisse-le remonter vers une couche qui le peut. Les `catch` vides ou qui se contentent de relayer sont généralement un mauvais signe.

### Croire que les destructeurs ont tourné après `exit()` ou `abort()`

Ils ne l'ont **pas** fait (pour les objets sur la pile). Seuls les exceptions et `return` déroulent la pile. `exit()` exécute les gestionnaires `atexit` et les destructeurs des objets *statiques* seulement ; `abort()` saute tout.

---

## 18. Antisèche de décision

| Situation                                  | Utiliser                          |
|--------------------------------------------|-----------------------------------|
| Valider `argc/argv` dans `main()`          | Code de retour                    |
| Ouvrir un fichier                          | Vérification du flux + code de retour |
| Erreur profonde dans la pile d'appels      | Exception                         |
| Constructeur qui peut échouer              | Exception (pas de valeur de retour) |
| Vérifier les opérations de lecture/écriture | Indicateurs d'état du flux       |
| Appel de bibliothèque (`.at()`, `stoi`, `dynamic_cast<T&>`) | Exception (tu dois l'attraper) |
| Erreur irrécupérable (il faut quitter tout de suite) | `err_exit()` ou exception |
| Nettoyage de destructeur qui peut échouer  | `try`/`catch`, avaler             |

---

## 19. Utilitaires du projet modèle

Le modèle de projet fournit trois fonctions d'aide dans `include/utils/errors.hpp` :

```cpp
err_msg("something went wrong");     // prints to stderr, returns ERR (1)
warn_msg("this is suspicious");      // prints to stderr, continues
err_exit("cannot recover");          // prints to stderr, exits immediately
```

Utilise `err_msg` comme retour en une ligne :

```cpp
if (argc != 3)
    return (err_msg("Usage: ./program arg1 arg2"));
```

Rappel : `err_exit` appelle `exit()` et donc **saute les destructeurs des objets sur la pile**. Si un objet sur la pile possède une ressource, préfère lancer une exception.

---

## 20. En bref

- Trois outils : **codes de retour** pour les chemins simples, **indicateurs de flux** pour les E/S, **exceptions** pour les erreurs profondes ou de constructeur.
- Lance des objets qui dérivent de `std::exception`. Préfère l'enfant précis qui convient (`out_of_range`, `invalid_argument`, `runtime_error`, ...).
- Connais la séparation : **`logic_error`** = bug du programmeur, **`runtime_error`** = échec externe.
- Attrape toujours par `const&`.
- Ordonne les `catch` du plus spécifique au plus général.
- Les destructeurs ne doivent pas lancer.
- Mets toujours un `catch (const std::exception&)` de premier niveau dans `main`.
- Associe les exceptions au **RAII** — c'est de là que vient leur vraie puissance.
- `exit()` saute le déroulement ; les exceptions et `return`, non.
