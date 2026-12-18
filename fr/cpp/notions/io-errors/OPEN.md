# Les E/S fichiers en C++ — ouvrir, lire, écrire, fermer

> 🇬🇧 [English version](../../../../en/cpp/notions/io-errors/OPEN.md)

Ce guide est écrit pour le C++98 (ce qu'utilise 42). Tout vit dans le header `<fstream>`, qui inclut `<iostream>` indirectement — mais inclus quand même les deux explicitement.

---

## Les trois classes de flux

| Classe | Rôle | Vois-la comme |
|---|---|---|
| `std::ifstream` | flux de fichier en **entrée** (**i**nput) | Lire un fichier |
| `std::ofstream` | flux de fichier en **sortie** (**o**utput) | Écrire dans un fichier |
| `std::fstream` | bidirectionnel | Lire **et** écrire le même fichier |

Tu choisis selon ton besoin. Pour l'ex04, il te faut **un `ifstream` pour le fichier source** et **un `ofstream` pour le fichier de sortie** — pas `fstream`, parce que tu ne modifies pas la source.

Les trois héritent de `std::ios` et se comportent comme `std::cin` / `std::cout` pour lire/écrire. Si tu sais lire depuis `cin`, tu sais lire depuis un `ifstream` — mêmes opérateurs, mêmes idiomes.

---

## Ouvrir un fichier

Il y a deux façons équivalentes. **Préfère la forme constructeur** — c'est plus RAII, et la fermeture est automatique quand le flux sort de portée.

### Forme constructeur (préférée)
```cpp
#include <fstream>

std::ifstream in("input.txt");
std::ofstream out("output.txt");
```

### Forme `.open()`
```cpp
std::ifstream in;
in.open("input.txt");     // open later, e.g. inside an if
// ...
in.close();               // optional — destructor will do it
```

### Le piège `const char*` du C++98

En C++98, les constructeurs et `.open()` de `ifstream` / `ofstream` prennent un **`const char*`**, pas une `std::string`. Si `filename` est une `std::string`, tu dois appeler `.c_str()` :

```cpp
std::string filename = "input.txt";

std::ifstream in(filename);           // ❌ compile error in C++98
std::ifstream in(filename.c_str());   // ✅ correct
```

C'est un piège courant de l'ex04. Le C++11 a ajouté une surcharge `std::string`, mais tu ne l'as pas.

---

## Modes d'ouverture

Second argument du constructeur / de `open()`. Ce sont des flags de `std::ios`, combinés avec `|`.

| Flag | Signification |
|---|---|
| `std::ios::in` | Ouvrir en lecture (défaut pour `ifstream`) |
| `std::ios::out` | Ouvrir en écriture (défaut pour `ofstream`) |
| `std::ios::app` | **Ajout** — toutes les écritures vont en fin de fichier |
| `std::ios::ate` | « at end » — ouvre et se place à la fin, mais les écritures peuvent encore aller n'importe où |
| `std::ios::trunc` | Troncature — efface le contenu à l'ouverture (défaut pour `ofstream`) |
| `std::ios::binary` | Mode binaire (pas de traduction de texte — utile sous Windows, sans effet sous Linux) |

```cpp
std::ofstream log("app.log", std::ios::app);           // append to log
std::ifstream bin("data.bin", std::ios::binary);        // binary read
std::ofstream out("x.txt", std::ios::out | std::ios::trunc);  // explicit clear
```

Pour les exercices 42, tu as rarement besoin d'autre chose que les défauts. Pour l'ex04, les modes par défaut sont parfaits.

---

## Vérifie toujours que le fichier s'est ouvert

**Toute ouverture de fichier peut échouer** (le fichier n'existe pas, pas de permission, mauvais chemin, etc.). Les flux se convertissent en `bool` — `false` veut dire « mauvais état ». Vérifie **à chaque fois**.

Trois schémas, du plus simple au plus informatif. Choisis selon le niveau de détail d'erreur dont ton programme a besoin.

### Schéma A — Le minimum viable (vérifier et sortir)

```cpp
std::ifstream in(filename.c_str());
if (!in) {
    std::cerr << "Error: could not open " << filename << std::endl;
    return 1;
}
```

`!in` renvoie `true` si le flux est dans un mauvais état — ce qui couvre « le fichier n'existe pas », « pas de permission », « le chemin est un dossier », etc. Suffisant pour 42.

### Schéma B — Un peu plus explicite (`is_open()`)

```cpp
std::ifstream in(filename.c_str());
if (!in.is_open()) {
    std::cerr << "Error: could not open " << filename << std::endl;
    return 1;
}
```

Même effet en pratique. Certains lecteurs / correcteurs préfèrent `is_open()` parce que l'intention est plus claire : *« le fichier est-il ouvert ? »* plutôt que le plus cryptique `!in`.

### Schéma C — Avec la raison côté OS (`errno` + `strerror`)

```cpp
#include <cerrno>
#include <cstring>

std::ifstream in(filename.c_str());
if (!in) {
    std::cerr << "Error opening " << filename << ": " << std::strerror(errno) << std::endl;
    return 1;
}
```

Produit des messages comme :
```
Error opening foo.txt: No such file or directory
Error opening /root/secret: Permission denied
```

Utile pour de vrais programmes. Le hic : le C++98 ne *garantit* pas que `ifstream` positionne `errno` — ça dépend de l'implémentation. Sous Linux avec g++/clang, c'est le cas, donc pour 42 ça marche bien.

### `!in` vs `!in.is_open()` — quelle différence ?

- `!in` → `true` si le flux est dans **n'importe quel** mauvais état (pas ouvert, ou ouvert mais en EOF, ou erreur de lecture, etc.)
- `!in.is_open()` → strictement si le descripteur de fichier est ouvert

**Juste après l'ouverture**, les deux marchent. Pour **les vérifications d'erreur en cours de lecture**, préfère l'idiome `!in` (ou vérifie explicitement `fail()`, `eof()`, `bad()` — voir plus bas).

### Écriture — même schéma

```cpp
std::ofstream out(output.c_str());
if (!out) {
    std::cerr << "Error: could not create " << output << std::endl;
    return 1;
}
```

`ofstream` peut échouer quand le dossier n'existe pas, que le disque est plein, ou que tu n'as pas la permission d'écriture.

### Se défendre contre les échecs d'écriture *après* l'ouverture

L'ouverture peut réussir, mais des écritures individuelles (ou le vidage final) peuvent échouer plus tard :

```cpp
std::ofstream out(filename.c_str());
if (!out) { /* handle */ return 1; }

out << content;
out.close();         // force flush

if (!out) {
    std::cerr << "Error: write failed for " << filename << std::endl;
    return 1;
}
```

Ça attrape les erreurs de disque plein qui n'apparaissent qu'au vidage. Excessif pour l'ex04, mais bon à savoir.

### L'anti-schéma à éviter

```cpp
std::ifstream in(filename.c_str());
std::string line;
while (std::getline(in, line)) { /* ... */ }   // silently does nothing if file didn't open
```

Pas de vérification explicite → pas de message d'erreur → l'utilisateur obtient un fichier de sortie vide sans comprendre pourquoi. **Vérifie toujours juste après l'ouverture.**

---

## Lire un fichier — les schémas principaux

Prends celui qui correspond à ta tâche. Ils sont classés du plus courant au moins courant.

### Schéma 1 — Lire ligne par ligne (`std::getline`)

Le mieux quand le fichier est orienté lignes et que tu traites chaque ligne indépendamment.

```cpp
std::ifstream in("input.txt");
std::string line;
while (std::getline(in, line)) {
    std::cout << line << std::endl;   // process `line`
}
```

- La condition de la boucle `while` est `std::getline(...)` → renvoie le flux, qui se convertit en `bool`. La boucle s'arrête sur EOF ou erreur.
- Le `\n` final est **retiré** de `line`. Si tu le réécris, ajoute-le toi-même.
- Marche avec n'importe quel délimiteur : `std::getline(in, line, ',')` lit façon CSV.

### Schéma 2 — Lire mot par mot (`operator>>`)

Le mieux quand le fichier est délimité par des espaces (nombres, jetons, etc.).

```cpp
std::ifstream in("numbers.txt");
int n;
while (in >> n) {
    total += n;
}
```

- `operator>>` saute les espaces de tête par défaut.
- Marche pour `int`, `double`, `std::string`, etc.
- Échoue (la boucle s'arrête) sur EOF **ou** sur une incompatibilité de format (par ex. lire un `int` mais tomber sur `"abc"`).

### Schéma 3 — Lire tout le fichier dans une seule chaîne (`rdbuf()`)

Le mieux quand tu dois traiter le fichier comme un seul bloc — comme dans l'ex04, où une correspondance peut chevaucher des retours à la ligne.

```cpp
#include <fstream>
#include <sstream>

std::ifstream in(filename.c_str());
std::stringstream ss;
ss << in.rdbuf();              // dump entire file buffer into the stringstream
std::string content = ss.str();
```

**Pourquoi ça marche :** `rdbuf()` renvoie un pointeur vers le tampon sous-jacent du flux. `<<` sur un flux accepte un `streambuf*` et le lit jusqu'au bout.

C'est idiomatique en C++98 et c'est **la** façon d'aspirer un fichier. Ne la réinvente pas avec une boucle octet par octet.

### Schéma 4 — Caractère par caractère (`get()`, `peek()`)

Rare à ton niveau, mais utile pour les parseurs.

```cpp
std::ifstream in("input.txt");
char c;
while (in.get(c)) {
    // process c
}
```

- `in.get()` sans argument renvoie un `int` (pour distinguer EOF, qui vaut -1).
- `in.peek()` renvoie le caractère suivant sans le consommer.

### Schéma 5 — Lecture binaire de taille fixe (`read()`)

Pour les fichiers binaires.

```cpp
std::ifstream in("data.bin", std::ios::binary);
char buffer[1024];
in.read(buffer, sizeof(buffer));
std::streamsize bytesRead = in.gcount();   // how many bytes were actually read
```

---

## Écrire un fichier

Le miroir de la lecture. Utilise `operator<<` comme avec `std::cout`.

```cpp
std::ofstream out("output.txt");
if (!out) { /* error */ }

out << "Hello, world" << std::endl;
out << 42 << " " << 3.14 << std::endl;
```

- `std::endl` vide le tampon **et** écrit `\n`. Pour la vitesse pure, utilise `"\n"` — il ne vide pas, donc les écritures restent en tampon.
- `operator<<` gère les chaînes, les nombres, tout ce que gère `std::cout`.

### La boucle de copie de l'ex04
```cpp
std::ofstream out(output_filename.c_str());
out << transformed_content;   // assuming you built `transformed_content` as std::string
```

---

## Fermer un fichier

### En général, pas besoin d'appeler `close()`

Quand un `ifstream` ou un `ofstream` sort de portée, son destructeur ferme le fichier automatiquement. C'est le **RAII** — l'acquisition d'une ressource est une initialisation. Compte dessus.

```cpp
{
    std::ifstream in("input.txt");
    // ... use in ...
}   // `in` destroyed here, file closed automatically
```

### Quand appeler `close()` explicitement

- Tu veux **rouvrir** le même flux avec un autre fichier.
- Tu dois **vider et vérifier** que les écritures ont réussi avant la fin de la portée :
  ```cpp
  out.close();
  if (!out) {
      std::cerr << "Write failed" << std::endl;
  }
  ```
- Tu écris et veux **libérer le descripteur au plus vite** (un autre processus attend pour le lire).

### Ce que fait `close()`
- Vide sur le disque les écritures en tampon.
- Libère le descripteur de fichier de l'OS.
- Met le flux dans un état « non ouvert » (mais n'efface pas les indicateurs d'erreur — appelle `in.clear()` si tu veux réutiliser l'objet flux).

---

## Les indicateurs d'état du flux

Chaque flux suit son propre état. Quatre indicateurs, quatre vérifications :

| État | `goodbit` | `eofbit` | `failbit` | `badbit` |
|---|---|---|---|---|
| Vérifier avec | `good()` | `eof()` | `fail()` | `bad()` |
| Signification | Tout va bien | Fin de fichier atteinte | Lecture ratée (format incompatible, lecture partielle) | Erreur catastrophique (matériel, OS) |

```cpp
if (in.eof())   std::cout << "reached EOF";
if (in.fail())  std::cout << "read failed";
if (in.bad())   std::cout << "irrecoverable error";
if (in.good())  std::cout << "all fine";
```

**`operator!()` renvoie `fail() || bad()`.** Donc `if (!in)` signifie « quelque chose s'est mal passé » — généralement ce que tu veux.

### Effacer les indicateurs
Une fois qu'un flux est en mauvais état (par ex. tu as essayé de lire un `int` mais obtenu `"abc"`), **il y reste** jusqu'à ce que tu fasses `clear()` :

```cpp
in.clear();              // reset all flags to goodbit
in.clear(std::ios::eofbit);   // clear everything except eofbit
```

Ça compte si tu veux faire `seekg` en arrière et relire après avoir atteint EOF.

---

## Se positionner dans un fichier (seek)

| Fonction | Rôle |
|---|---|
| `in.tellg()` | Obtient la position de lecture courante (renvoie un `streampos`) |
| `in.seekg(pos)` | Se place à une position absolue |
| `in.seekg(off, std::ios::beg)` | Se place relativement au début |
| `in.seekg(off, std::ios::cur)` | Se place relativement à la position courante |
| `in.seekg(off, std::ios::end)` | Se place relativement à la fin |
| `out.tellp()` / `out.seekp(...)` | Pareil, pour les flux de sortie (position « put ») |

Idiome courant — obtenir la taille du fichier :
```cpp
in.seekg(0, std::ios::end);
std::streamsize size = in.tellg();
in.seekg(0, std::ios::beg);   // back to start to actually read
```

Tu n'en as généralement pas besoin dans l'ex04 — `rdbuf()` s'en charge pour toi.

---

## Le modèle de l'exercice 04 de 42

Tout assemblé pour « *lire un fichier, transformer, écrire dans fichier.replace* » :

```cpp
#include <iostream>
#include <fstream>
#include <sstream>
#include <string>

int main(int argc, char** argv) {
    if (argc != 4) {
        std::cerr << "Usage: " << argv[0] << " <filename> <s1> <s2>" << std::endl;
        return 1;
    }

    std::string filename = argv[1];
    std::string s1 = argv[2];
    std::string s2 = argv[3];

    if (s1.empty()) {
        std::cerr << "Error: s1 must not be empty" << std::endl;
        return 1;
    }

    // --- Read whole file ---
    std::ifstream in(filename.c_str());
    if (!in) {
        std::cerr << "Error: cannot open " << filename << std::endl;
        return 1;
    }
    std::stringstream buffer;
    buffer << in.rdbuf();
    std::string content = buffer.str();
    in.close();   // optional but explicit

    // --- Transform (manual replace since std::string::replace is forbidden) ---
    std::string result;
    size_t i = 0;
    while (i < content.size()) {
        size_t found = content.find(s1, i);
        if (found == std::string::npos) {
            result += content.substr(i);
            break;
        }
        result += content.substr(i, found - i);
        result += s2;
        i = found + s1.size();
    }

    // --- Write ---
    std::ofstream out((filename + ".replace").c_str());
    if (!out) {
        std::cerr << "Error: cannot create output file" << std::endl;
        return 1;
    }
    out << result;
    // out closed automatically here

    return 0;
}
```

---

## Pièges à retenir

1. **Le C++98 exige `.c_str()`** sur une `std::string` passée à `ifstream`/`ofstream`.
2. **Vérifie toujours le flux après l'ouverture** — ne suppose pas que le fichier existe.
3. **`getline` retire le `\n`** — si tu réémets les lignes, rajoute-le.
4. **Mélanger `>>` et `getline`** est dangereux : `>>` laisse l'espace final dans le tampon, et le `getline` suivant voit une ligne vide. Après `cin >> n`, appelle `cin.ignore()` avant `getline`.
5. **`std::endl` vide le tampon**, `"\n"` non. Dans des boucles serrées qui écrivent dans un fichier, préfère `"\n"`.
6. **`eof()` n'est positionné que quand tu essaies de lire au-delà de la fin** — donc `while (!in.eof())` comme condition de boucle est un bug classique. Il lit une fois au-delà de la fin avant de vérifier. Utilise toujours `while (in >> x)` ou `while (std::getline(in, line))` à la place.
7. **Les flux ne lancent pas d'exceptions par défaut.** En cas d'échec, ils positionnent `failbit` et refusent silencieusement toute opération suivante. Vérifie `!in`.
8. **Un `open()` raté laisse le flux dans un mauvais état.** Tu peux rappeler `open()` sur le même objet après `clear()` + `close()`, mais repartir de zéro est plus propre.

---

## Le vocabulaire minimum à mémoriser

Tu devrais pouvoir reproduire ceci de mémoire :

```cpp
// Open + check
std::ifstream in(filename.c_str());
if (!in) { /* error */ }

// Read line by line
std::string line;
while (std::getline(in, line)) { /* ... */ }

// Read whole file
std::stringstream ss; ss << in.rdbuf();
std::string content = ss.str();

// Write
std::ofstream out(name.c_str());
out << "text\n";
```

Si tu as ces quatre fragments dans les doigts, tu peux gérer n'importe quel exercice d'E/S fichiers du niveau 42.

---

## Pour aller plus loin

- [`<fstream>` sur cppreference](https://en.cppreference.com/w/cpp/header/fstream) — mets-le en favori.
- Voir aussi [STRING_FUNCTIONS.md](STRING_FUNCTIONS.md) pour les opérations sur `std::string` que tu combineras avec les E/S fichiers.
