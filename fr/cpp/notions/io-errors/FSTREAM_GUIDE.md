# La bibliothèque `<fstream>` — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/io-errors/FSTREAM_GUIDE.md)

Le header `<fstream>` fournit les classes de flux de fichiers pour lire et écrire dans des fichiers. Il s'appuie sur `<iostream>`.

## Hiérarchie des classes

```
ios_base
   └── ios
         ├── istream ──┐
         │             ├── iostream
         └── ostream ──┘
              │
              ├── ifstream    (input file stream)
              ├── ofstream    (output file stream)
              └── fstream     (input/output file stream)
```

## Les trois classes principales

| Classe     | Rôle                              | Mode par défaut          |
|------------|-----------------------------------|--------------------------|
| `ifstream` | Lire depuis des fichiers          | `ios::in`                |
| `ofstream` | Écrire dans des fichiers          | `ios::out \| ios::trunc` |
| `fstream`  | Lire et écrire dans des fichiers  | `ios::in \| ios::out`    |

---

## Constructeurs

```cpp
std::ifstream();                                          // Default
std::ifstream(const char* filename,
              std::ios_base::openmode mode = ios::in);    // Open on construction
std::ifstream(const std::string& filename,
              std::ios_base::openmode mode = ios::in);    // C++11
```

Le même schéma existe pour `ofstream` et `fstream` (avec leurs propres modes par défaut).

---

## Modes d'ouverture (`std::ios_base::openmode`)

| Flag          | Signification                                          |
| ------------- | ------------------------------------------------------ |
| `ios::in`     | Ouvrir en lecture                                      |
| `ios::out`    | Ouvrir en écriture                                     |
| `ios::app`    | Ajout — toutes les écritures vont en fin de fichier    |
| `ios::ate`    | Se placer en fin de fichier juste après l'ouverture    |
| `ios::trunc`  | Vider le contenu du fichier s'il existe                |
| `ios::binary` | Ouvrir en mode binaire (pas de traduction de texte)    |

À combiner avec le OU binaire : `std::ios::in | std::ios::binary`

---

## Fonctions membres

### Ouverture / fermeture

| Fonction                                        | Description                                       |
|-------------------------------------------------|---------------------------------------------------|
| `open(filename, mode)`                          | Ouvre un fichier sur un flux déjà construit       |
| `close()`                                       | Ferme le fichier                                  |
| `is_open()`                                     | Renvoie `true` si un fichier est ouvert           |

```cpp
std::ifstream file;
file.open("data.txt");
if (file.is_open()) { /* ... */ }
file.close();
```

### Lecture (depuis `istream` / `ifstream`)

| Fonction                          | Description                                                   |
|-----------------------------------|---------------------------------------------------------------|
| `operator>>`                      | Extraction formatée (délimitée par les espaces)               |
| `get()`                           | Lit un seul caractère                                         |
| `get(char& c)`                    | Lit un caractère dans `c`                                     |
| `get(char* s, streamsize n)`      | Lit jusqu'à `n-1` caractères, s'arrête à `\n`                 |
| `getline(char* s, streamsize n)`  | Comme `get` mais consomme le `\n`                             |
| `read(char* s, streamsize n)`     | Lecture binaire brute de `n` octets                           |
| `readsome(char* s, streamsize n)` | Lit ce qui est immédiatement disponible                       |
| `peek()`                          | Regarde le caractère suivant sans l'extraire                  |
| `unget()`                         | Remet le dernier caractère extrait                            |
| `putback(char c)`                 | Remet un caractère précis dans le flux                        |
| `ignore(n, delim)`                | Ignore jusqu'à `n` caractères, ou jusqu'à atteindre `delim`   |
| `gcount()`                        | Nombre de caractères extraits par la dernière lecture non formatée |

Fonction libre à connaître :
```cpp
std::getline(std::istream& is, std::string& str, char delim = '\n');
```

### Écriture (depuis `ostream` / `ofstream`)

| Fonction                          | Description                              |
|-----------------------------------|------------------------------------------|
| `operator<<`                      | Insertion formatée                       |
| `put(char c)`                     | Écrit un seul caractère                  |
| `write(const char* s, streamsize n)` | Écriture binaire brute de `n` octets  |
| `flush()`                         | Force le vidage du tampon dans le fichier |

### Positionnement (seek / tell)

| Fonction          | Description                                      |
|-------------------|--------------------------------------------------|
| `tellg()`         | Obtient la position de lecture courante          |
| `tellp()`         | Obtient la position d'écriture courante          |
| `seekg(pos)`      | Fixe la position de lecture (absolue)            |
| `seekg(off, dir)` | Fixe la position de lecture (relative)           |
| `seekp(pos)`      | Fixe la position d'écriture (absolue)            |
| `seekp(off, dir)` | Fixe la position d'écriture (relative)           |

Valeurs de direction :
- `std::ios::beg` — depuis le début
- `std::ios::cur` — depuis la position courante
- `std::ios::end` — depuis la fin

### Indicateurs d'état

| Fonction       | Description                                                |
|----------------|------------------------------------------------------------|
| `good()`       | Aucune erreur                                              |
| `eof()`        | Fin de fichier atteinte                                    |
| `fail()`       | Erreur logique (par ex. mauvais format) ou erreur d'E/S    |
| `bad()`        | Erreur d'E/S grave                                         |
| `rdstate()`    | Obtient les indicateurs d'état bruts                       |
| `setstate(s)`  | Positionne des indicateurs d'état                          |
| `clear(s = goodbit)` | Efface / réinitialise les indicateurs d'état         |
| `operator!`    | Équivalent à `fail()`                                      |
| `operator bool`| Équivalent à `!fail()`                                     |

### Tampon / divers

| Fonction          | Description                                  |
|-------------------|----------------------------------------------|
| `rdbuf()`         | Obtient/fixe le `filebuf` sous-jacent        |
| `swap(other)`     | Échange deux flux (C++11)                    |
| `tie()`           | Obtient/fixe le flux lié (par ex. vider `cout` avant de lire `cin`) |

---

## Schémas typiques

### Lire un fichier ligne par ligne
```cpp
std::ifstream file("input.txt");
if (!file)
    return 1;

std::string line;
while (std::getline(file, line))
    std::cout << line << '\n';
```

### Écrire dans un fichier
```cpp
std::ofstream out("output.txt");
if (!out)
    return 1;

out << "Hello " << 42 << '\n';
```

### Lecture/écriture (modification sur place)
```cpp
std::fstream f("data.bin", std::ios::in | std::ios::out | std::ios::binary);
```

### E/S binaires
```cpp
std::ofstream out("data.bin", std::ios::binary);
int n = 42;
out.write(reinterpret_cast<const char*>(&n), sizeof(n));

std::ifstream in("data.bin", std::ios::binary);
int m;
in.read(reinterpret_cast<char*>(&m), sizeof(m));
```

### Obtenir la taille d'un fichier
```cpp
std::ifstream f("file.txt", std::ios::ate | std::ios::binary);
std::streamsize size = f.tellg();
f.seekg(0, std::ios::beg);
```

---

## Créer des fichiers qui n'existent pas encore

### Avec `ofstream` (le plus simple)

`ofstream` avec `ios::out` (le défaut) crée le fichier s'il n'existe pas, et le vide s'il existe :

```cpp
std::ofstream out("newfile.txt");   // created if absent, truncated if present
if (!out)
    return 1;                        // check: directory may not exist, or no permissions
out << "content\n";
```

### Ajouter sans vider

Utilise `ios::app` pour créer le fichier s'il est absent et écrire à la fin s'il existe déjà :

```cpp
std::ofstream out("log.txt", std::ios::app);
out << "new line\n";
```

### Avec `fstream` (lecture + écriture sur un nouveau fichier)

`fstream` avec `ios::in | ios::out` ne crée **pas** le fichier — il échoue s'il n'existe pas.
Pour créer s'il est absent puis lire/écrire, combine avec `ios::trunc` ou ouvre-le d'abord avec `ofstream` :

```cpp
// Option 1: create with ofstream, reopen with fstream
{
    std::ofstream create("data.txt");   // creates the file
}
std::fstream f("data.txt", std::ios::in | std::ios::out);

// Option 2: trunc creates the file (but discards any existing content)
std::fstream f("data.txt", std::ios::in | std::ios::out | std::ios::trunc);
```

### Vérifier si un fichier existe avant de le créer

```cpp
std::ifstream probe("file.txt");
if (!probe)
    std::ofstream("file.txt");   // create it empty
```

### Ce qui peut échouer même si le chemin a l'air bon

- Le **dossier n'existe pas** — `fstream` ne crée pas les dossiers intermédiaires.
- **Pas de permission d'écriture** sur le dossier.
- Le chemin est un dossier, pas un fichier.

Vérifie toujours `is_open()` ou `operator bool` après l'ouverture.

---

## Pièges

- **Vérifie toujours le flux** après l'ouverture (`if (!file) ...`) — le constructeur ne lance pas d'exception en cas d'échec.
- **`eof()` n'est positionné qu'après** une lecture ratée au-delà de la fin, pas quand le dernier octet est lu. Ne boucle pas sur `while (!file.eof())`.
- **Les destructeurs ferment le fichier** automatiquement (RAII), donc un `close()` explicite est en général inutile.
- **Mélanger `>>` et `getline`** laisse un `\n` dans le tampon — utilise `ignore()` entre les deux.
- **`ofstream` vide le fichier par défaut** — utilise `ios::app` pour ajouter.
