# `std::string` — comment le type fonctionne vraiment

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/STRING.md)

> **En bref.** Une `std::string` est une `basic_string<char>` : un objet qui **possède un tampon de `char` redimensionnable et terminé par un nul**. Vois-la comme un `vector<char>` qui garantit un `'\0'` final pour que `c_str()` ne coûte rien. Elle gère sa propre mémoire — tu ne fais jamais `new`/`delete` sur le tampon, et copier une chaîne copie son contenu en profondeur. Sur ta machine (Apple Silicon → **libc++**), elle utilise l'**optimisation des petites chaînes** (SSO) : les chaînes courtes vivent *à l'intérieur* de l'objet, sans aucune allocation sur le tas.

Liens : [`STRING_FUNCTIONS.md`](../io-errors/STRING_FUNCTIONS.md) (antisèche complète de l'API) · [`VECTOR.md`](../containers/VECTOR.md) · [`MEMORY.md`](MEMORY.md) · [`REFERENCE.md`](REFERENCE.md) · [`BASICS.md`](BASICS.md)

Header : `#include <string>`

> Cette note est le compagnon *comment ça marche*. Pour la **liste exhaustive des méthodes** (chaque surcharge de `find`/`insert`/`replace`/`compare`), utilise [`STRING_FUNCTIONS.md`](../io-errors/STRING_FUNCTIONS.md). Ici on couvre le modèle mental, la disposition mémoire, la croissance et les pièges du C++98.

---

## Table des matières

1. [Modèle mental — ce qu'est vraiment une chaîne](#1.%20Modèle%20mental%20%E2%80%94%20ce%20qu'est%20vraiment%20une%20chaîne)
2. [`std::string` vs `char*` — le pont avec le C](#2.%20std%3A%3Astring%20vs%20char%20%E2%80%94%20le%20pont%20avec%20le%20C)
3. [Le tampon : SSO vs COW](#3.%20Le%20tampon%20%3A%20SSO%20vs%20COW)
4. [Comment elle grandit](#4.%20Comment%20elle%20grandit)
5. [Le terminateur nul, `c_str()` et `data()`](#5.%20Le%20terminateur%20nul%2C%20c_str%28%29%20et%20data%28%29)
6. [Sémantique de valeur — les copies sont profondes](#6.%20Sémantique%20de%20valeur%20%E2%80%94%20les%20copies%20sont%20profondes)
7. [Antisèche des complexités](#7.%20Antisèche%20des%20complexités)
8. [Invalidation — quand pointeurs et itérateurs deviennent périmés](#8.%20Invalidation%20%E2%80%94%20quand%20pointeurs%20et%20itérateurs%20deviennent%20périmés)
9. [Conseils d'efficacité](#9.%20Conseils%20d'efficacité)
10. [Réserves C++98](#10.%20Réserves%20C%2B%2B98)
11. [Pièges](#11.%20Pièges)

---

## 1. Modèle mental — ce qu'est vraiment une chaîne

`std::string` n'est ni un mot-clé ni un type primitif. C'est une classe ordinaire de la bibliothèque standard — un `typedef` :

```cpp
namespace std {
    typedef basic_string<char> string;   // roughly
}
```

Conceptuellement, l'objet contient trois choses :

```
   ┌─────────────────────────────────────┐
   │  std::string                         │
   │    pointer  ──────────►  heap buffer │   "hello\0"
   │    size      = 5                     │
   │    capacity  = 22                    │
   └─────────────────────────────────────┘
```

- **size** — combien de `char` sont logiquement stockés (ce que renvoient `size()`/`length()`).
- **capacity** — combien de `char` tiennent avant de devoir réallouer (`capacity()`).
- **pointer** — où vivent les octets.

C'est *exactement* le modèle de `vector<T>` de [`VECTOR.md`](../containers/VECTOR.md), spécialisé pour `char`, avec une promesse en plus : **il y a toujours un `'\0'` juste après le dernier caractère**, donc passer le tampon à une fonction C se fait en O(1).

Tout l'intérêt : tu obtiens un tampon de texte extensible qui **fait le ménage derrière lui**. Quand la chaîne sort de portée, son destructeur libère le tampon. C'est le RAII (voir [`MEMORY.md`](MEMORY.md)) — la raison pour laquelle tu ne fais jamais fuir une `std::string` comme tu fais fuir un `char*` fait main en C.

---

## 2. `std::string` vs `char*` — le pont avec le C

Tu connais déjà la façon de faire en C. Mets-les côte à côte :

| Tâche | C (`char*`) | C++ (`std::string`) |
|---|---|---|
| Déclarer + initialiser | `char *s = strdup("hi");` | `std::string s = "hi";` |
| Longueur | `strlen(s)` — parcours en O(n) | `s.size()` — O(1), elle est stockée |
| Concaténer | `strcat` dans un tampon assez grand | `s += " there";` — grandit automatiquement |
| Comparer | `strcmp(a, b) == 0` | `a == b` |
| Copier | `malloc` + `strcpy`, penser à libérer | `std::string b = a;` — copie profonde, libérée automatiquement |
| Libérer | `free(s);` (et jamais deux fois) | *rien* — le destructeur s'en charge |
| Sous-chaîne | calcul de pointeurs à la main + terminateur | `s.substr(pos, len)` |

Deux choses passent de *ton problème* au *problème de la bibliothèque* : **la propriété de la mémoire** et **la comptabilité de la longueur**. C'est toute la valeur ajoutée. La contrepartie : une `std::string` est un objet plus gros (24 octets ici, contre un pointeur de 8 octets) et peut posséder une allocation sur le tas.

Tu peux toujours revenir au C avec `s.c_str()` pour appeler une API C (`open`, `execve`, etc. — utile dans webserv).

---

## 3. Le tampon : SSO vs COW

Voici la subtilité qui piège les gens : **la norme C++ ne dit pas comment `std::string` stocke ses octets.** Deux stratégies historiques existent, et *celle que tu obtiens dépend de ta bibliothèque standard, pas de `-std=c++98`.*

### Small-String Optimization (SSO) — ce que fait libc++ (ta machine)

L'objet chaîne réserve un petit tampon intégré *en lui-même*. Les chaînes courtes y sont stockées, avec **zéro allocation sur le tas**. Ce n'est que lorsque le texte dépasse ce tampon intégré qu'elle alloue sur le tas.

Mesuré sur ta configuration (`c++ -std=c++98`, Apple Clang + libc++) :

```
sizeof(std::string) == 24 bytes
empty string capacity() == 22      ← 22 chars fit inline, no malloc
```

```
   Short string "hello" — lives ENTIRELY inside the 24-byte object:

   ┌───────────────────────────────────────────────┐
   │ h e l l o \0 . . . . . . . . . . . . . . . [sz]│   no heap, no new
   └───────────────────────────────────────────────┘
              (inline buffer, ~22 usable chars)

   Long string (>22 chars) — object holds a pointer to the heap:

   ┌──────────────────────────┐
   │ ptr ─► ┌──────────────────────────────────┐   │
   │ size   │ this is a long string ...... \0   │   │  heap-allocated
   │ cap    └──────────────────────────────────┘   │
   └──────────────────────────┘
```

Conséquence : construire de petites chaînes (typique dans les modules C++) ne coûte souvent **aucune allocation** — excellent pour la performance, et ça veut dire que valgrind n'affichera pas de bloc sur le tas pour elles.

### Copy-On-Write (COW) — l'ancienne façon de libstdc++

Les anciennes versions de GCC/libstdc++ (ABI antérieure au C++11) utilisaient des chaînes à comptage de références et copie à l'écriture : copier une chaîne incrémentait juste un compteur et partageait le tampon ; la copie profonde se faisait paresseusement à la première écriture. Tu peux lire ça dans de vieux tutoriels. **libc++ ne l'a jamais fait**, et libstdc++ moderne l'a abandonné. Tu ne l'as pas — mais connaître le nom explique pourquoi certains vieux conseils (« copier des chaînes, c'est gratuit ! ») ne tiennent plus.

> **Point didactique pour la soutenance :** si un correcteur demande « est-ce que `std::string b = a;` alloue ? », la réponse honnête est *« ça dépend de l'implémentation et de la longueur — avec libc++ une chaîne courte se copie dans l'objet sans allocation ; une longue copie en profondeur le tampon du tas. »* Cette nuance, c'est exactement ce qui montre que tu comprends le type plutôt que d'avoir appris un slogan par cœur.

---

## 4. Comment elle grandit

Quand tu ajoutes au-delà de `capacity()`, la chaîne fait la même danse que `vector` :

1. allouer un tampon plus grand,
2. y copier les caractères existants,
3. libérer l'ancien tampon,
4. mettre à jour pointeur/taille/capacité.

Croissance mesurée sur ta machine (en ajoutant les caractères un par un et en affichant la capacité à chaque réallocation) :

```
22 → 47 → 95 → 191 → 383 → ...
```

C'est une **croissance géométrique (~×2)**, arrondie pour que l'allocation tombe sur une frontière de 16 octets (libc++ indique `capacity = allocated_bytes - 1`, en réservant un octet pour le `'\0'`). La croissance géométrique est ce qui rend `push_back`/`+=` **en O(1) amorti** : la plupart des ajouts sont une simple écriture bon marché, et la réallocation coûteuse occasionnelle est assez rare pour se diluer dans la moyenne.

Si tu connais la taille finale, annonce-la à la chaîne dès le départ pour éviter les réallocations :

```cpp
std::string s;
s.reserve(1024);        // one allocation, no growth churn afterwards
for (int i = 0; i < 1000; ++i)
    s += 'x';           // never reallocates
```

`reserve(n)` fixe la capacité à au moins `n` sans changer `size()`. Pratique dans webserv quand tu accumules un corps de réponse de longueur connue.

---

## 5. Le terminateur nul, `c_str()` et `data()`

Une `std::string` garde un `'\0'` juste après son dernier caractère pour pouvoir fournir une chaîne C valide aux API historiques en O(1) :

```cpp
std::string path = "index.html";
int fd = open(path.c_str(), O_RDONLY);   // c_str() → const char*
```

Deux points d'accès, tous deux en `const char*` en C++98 :

- **`c_str()`** — garantie terminée par un nul. À utiliser pour les API C.
- **`data()`** — pointeur vers les octets internes. En C++98 il n'était *pas* garanti terminé par un nul (cette promesse est arrivée en C++11) ; préfère `c_str()` quand tu as besoin du `'\0'`.

Règle critique : **le pointeur renvoyé n'est valide que jusqu'à la prochaine opération non const sur la chaîne.** Tout `+=`, `insert`, `resize`, etc. peut réallouer et laisser ton pointeur pendant :

```cpp
const char *p = s.c_str();
s += "more";               // may reallocate — p is now DANGLING
std::cout << p;            // undefined behaviour
```

Ne garde jamais `c_str()` en cache ; appelle-le au moment de l'utilisation.

Note aussi : une `std::string` **peut contenir des octets `'\0'` intégrés** (elle stocke une taille explicite, contrairement à une chaîne C). Mais pour une fonction C, `c_str()` semblera terminée au premier `'\0'`. Garde ça en tête si tu stockes un jour des données binaires dans une chaîne.

---

## 6. Sémantique de valeur — les copies sont profondes

`std::string` se comporte comme une valeur, pas comme une référence/un handle :

```cpp
std::string a = "hello";
std::string b = a;     // b is an INDEPENDENT copy
b[0] = 'H';
std::cout << a;        // "hello"  — a is untouched
```

C'est l'inverse d'un `char*` en C, où `b = a` crée un alias vers le même tampon. Comme les copies sont profondes, **passer des chaînes par valeur copie tout le tampon** — passe donc par `const&` quand tu n'as pas besoin de copie (voir [`REFERENCE.md`](REFERENCE.md)) :

```cpp
void log(const std::string& msg);   // no copy
void log(std::string msg);          // copies the buffer every call
```

C'est pourquoi chaque fonction des modules C++ qui se contente de *lire* une chaîne prend un `const std::string&`.

---

## 7. Antisèche des complexités

| Opération | Complexité | Notes |
|---|---|---|
| `size()`, `length()`, `empty()` | O(1) | stockée, pas parcourue |
| `operator[]`, `at()` | O(1) | accès aléatoire |
| `c_str()`, `data()` | O(1) | déjà terminée par un nul |
| `push_back`, `+=`, `append` | O(1) amorti | O(n) lors de la réallocation |
| `insert`, `erase` (au milieu) | O(n) | décale la fin |
| `find`, `rfind`, `find_first_of` | O(n·m) | recherche de sous-chaîne naïve |
| `substr` | O(len) | alloue une nouvelle chaîne |
| `compare`, `==`, `<` | O(n) | lexicographique |
| construction / affectation par copie | O(n) | copie profonde (O(1) si courte en SSO) |
| `swap` | O(1) | échange les entrailles |

---

## 8. Invalidation — quand pointeurs et itérateurs deviennent périmés

Toute opération qui **change la taille ou la capacité** peut réallouer le tampon, ce qui invalide :

- les pointeurs/références obtenus par `operator[]`, `at()`, `front()`, `back()`,
- les pointeurs de `c_str()` / `data()`,
- tous les itérateurs.

```cpp
std::string s = "abc";
char& first = s[0];
s += "xyz...long enough to reallocate...";
first = 'Z';               // DANGLING reference — UB
```

Règle empirique : **considère toute référence/tout pointeur/tout itérateur vers une chaîne comme invalide après avoir modifié cette chaîne.** Même discipline que pour `vector` ([`VECTOR.md`](../containers/VECTOR.md) §8).

---

## 9. Conseils d'efficacité

1. **Passe par `const std::string&`** pour éviter les copies profondes (§6).
2. **`reserve()` quand la taille finale est connue** pour éviter les réallocations répétées (§4).
3. **Préfère `+=` / `append` aux `operator+` enchaînés** dans les boucles — `a + b + c` construit des temporaires ; `s += a; s += b;` réutilise un seul tampon.
4. **Utilise `empty()` plutôt que `size() == 0`** — plus clair, et toujours en O(1).
5. **Compare avec `==`, pas avec `strcmp(a.c_str(), b.c_str())`** — l'opérateur est direct et connaît les tailles.
6. **`swap` pour rétrécir** : en C++98 il n'y a pas de `shrink_to_fit` ; `std::string(s).swap(s)` force une copie à la bonne taille (rarement nécessaire).

---

## 10. Réserves C++98

Le sujet 42 est **en C++98 uniquement**. Ces facilités courantes sont **C++11+ et interdites** :

| Indisponible en C++98 | Fais plutôt ceci |
|---|---|
| `std::to_string(n)` | `std::ostringstream oss; oss << n; oss.str();` |
| `std::stoi(s)` / `stol` / `stod` | `std::istringstream iss(s); iss >> n;` |
| `s.front()` / `s.back()` | `s[0]` / `s[s.size() - 1]` |
| `s.pop_back()` | `s.erase(s.size() - 1)` |
| `for` sur intervalle (`for (char c : s)`) | boucle classique par itérateur ou index |
| `data()` garanti terminé par un nul | utilise `c_str()` |
| `s += {…}` / initialisation par accolades | `+=` simple / appels de constructeur |

Nombre → chaîne et retour passent par `<sstream>` — voir [`FSTREAM_GUIDE.md`](../io-errors/FSTREAM_GUIDE.md).

---

## 11. Pièges

- **`operator[]` ne vérifie pas les bornes** — hors limites, c'est un UB. Utilise `at()` (lance `std::out_of_range`) quand l'index peut être invalide.
- **`find` renvoie un `size_t`, et « non trouvé » vaut `std::string::npos`** — compare toujours à `std::string::npos`, jamais à `-1`.
- **`size()` est non signé.** `s.size() - 1` sur une chaîne vide donne un nombre énorme, pas `-1`. Protège-toi avec `if (!s.empty())` avant de soustraire.
- **`substr(pos)` lance une exception si `pos > size()`** — mais `pos == size()` est légal et renvoie `""`.
- **Deux littéraux de chaîne ne se concatènent pas avec `+` :** `"a" + "b"` est de l'arithmétique de pointeurs et ne compile pas. Au moins un opérande doit être une `std::string` : `std::string("a") + "b"`.
- **Ne garde pas `c_str()` en cache** à travers une modification — le pointeur devient pendant (§5).
- **Une copie est profonde et peut allouer.** Passer par valeur dans un chemin critique copie silencieusement le tampon ; utilise `const&`.

---

### Voir aussi

- [`STRING_FUNCTIONS.md`](../io-errors/STRING_FUNCTIONS.md) — chaque méthode, regroupée et avec sa signature.
- [`FSTREAM_GUIDE.md`](../io-errors/FSTREAM_GUIDE.md) — `stringstream` pour nombre↔chaîne en C++98.
- [`VECTOR.md`](../containers/VECTOR.md) — même modèle de tampon/croissance, généralisé.
- [`REFERENCE.md`](REFERENCE.md) — pourquoi on passe les chaînes par `const&`.
