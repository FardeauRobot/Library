# `<iostream>` et `<iomanip>` — référence de bibliothèque

> 🇬🇧 [English version](../../../../en/cpp/notions/tooling/LIBRARIES.md)

> **Zoom sur les mots-clés :** [`BOOL`](../../lexique/BOOL.md) (pour `std::boolalpha`) · [`OPERATOR`](../../lexique/OPERATOR.md) (pour `<<`/`>>`)

Ce document résume la principale API côté utilisateur des headers standard C++ `<iostream>` et `<iomanip>`, avec des exemples pratiques pour chaque fonctionnalité.

Note :
- La bibliothèque standard C++ évolue selon les versions. Ce fichier se concentre sur l'API couramment disponible (du C++98 au C++ moderne).
- Certaines fonctions sont des fonctions membres des classes de flux (`std::istream`, `std::ostream`, `std::ios_base`, etc.).
- « Manipulateur » désigne une aide utilisée avec `<<` ou `>>` pour changer le formatage/le comportement.

---

## 1. `<iostream>`

`<iostream>` fournit les classes de flux, la gestion de l'état des flux, et les objets de flux standard.

### 1.1 Objets de flux standard

| Objet        | Description                                   |
|--------------|-----------------------------------------------|
| `std::cin`   | Flux d'entrée standard (`istream`)            |
| `std::cout`  | Flux de sortie standard (`ostream`)           |
| `std::cerr`  | Flux d'erreur standard, sans tampon           |
| `std::clog`  | Flux d'erreur/journal standard, avec tampon   |

Variantes à caractères larges : `std::wcin`, `std::wcout`, `std::wcerr`, `std::wclog`

```cpp
#include <iostream>

int main() {
    int n;
    std::cout << "Enter a number: ";   // print to stdout
    std::cin >> n;                     // read from stdin
    std::cerr << "Error: bad value\n"; // unbuffered, goes to stderr immediately
    std::clog << "Log: got " << n << '\n'; // buffered log to stderr
}
```

---

### 1.2 Opérations centrales d'extraction / d'insertion

- `operator>>(...)` sur `istream` : extraction formatée (lit des nombres, des mots, etc.)
- `operator<<(...)` sur `ostream` : insertion formatée (affiche des valeurs)
- `std::getline(istream&, std::string&)` — lit une ligne entière, s'arrête à `'\n'`
- `std::getline(istream&, std::string&, char delim)` — s'arrête à `delim`

```cpp
#include <iostream>
#include <string>

int main() {
    std::string word, line;

    // >> skips leading whitespace, reads one word
    std::cin >> word;           // input "  hello world" -> word = "hello"

    std::cin.ignore();          // discard leftover '\n' before getline

    // getline reads the entire line including spaces
    std::getline(std::cin, line);  // input "foo bar baz" -> line = "foo bar baz"

    // getline with custom delimiter: reads until ';'
    std::getline(std::cin, line, ';'); // input "abc;def" -> line = "abc"
}
```

---

### 1.3 Vérifications de l'état d'un flux `std::ios`

Elles te disent si un flux est dans un état utilisable.

| Fonction      | Renvoie `true` quand...                            |
|---------------|----------------------------------------------------|
| `good()`      | Aucun indicateur d'erreur n'est positionné         |
| `eof()`       | La fin de fichier a été atteinte                   |
| `fail()`      | Un échec d'analyse/d'entrée récupérable s'est produit |
| `bad()`       | Une erreur de flux grave (irrécupérable) s'est produite |
| `rdstate()`   | Renvoie le masque de bits `iostate` brut           |

```cpp
#include <iostream>

int main() {
    int x;
    std::cin >> x;

    if (std::cin.good())  std::cout << "All fine\n";
    if (std::cin.fail())  std::cout << "Parse failed (e.g. typed 'abc' for int)\n";
    if (std::cin.eof())   std::cout << "Reached end of input\n";
    if (std::cin.bad())   std::cout << "Stream buffer is broken\n";

    // Check all bits at once
    std::ios::iostate state = std::cin.rdstate();
    if (state & std::ios::failbit) std::cout << "failbit is set\n";
}
```

---

### 1.4 Changements d'état d'un flux `std::ios`

- `clear()` — réinitialise tous les indicateurs d'erreur (le flux redevient bon)
- `clear(iostate)` — place le flux dans un état précis
- `setstate(iostate)` — ajoute des indicateurs sans effacer les autres
- `exceptions(iostate)` — fait lancer une exception au flux sur certains indicateurs

```cpp
#include <iostream>

int main() {
    int x;
    std::cin >> x;                   // fails if user types "abc"

    if (std::cin.fail()) {
        std::cin.clear();            // clear failbit so the stream is usable again
        std::cin.ignore(1000, '\n'); // discard the bad input line
        std::cin >> x;              // try again
    }

    // Throw an exception when failbit or badbit is triggered
    std::cin.exceptions(std::ios::failbit | std::ios::badbit);
    try {
        std::cin >> x;
    } catch (const std::ios::failure& e) {
        std::cerr << "Stream exception: " << e.what() << '\n';
    }
}
```

---

### 1.5 Indicateurs de formatage (`flags`, `setf`, `unsetf`)

- `flags()` — récupère tous les indicateurs de format sous forme de masque de bits
- `flags(fmtflags)` — remplace tous les indicateurs
- `setf(fmtflags)` — active des indicateurs précis
- `setf(fmtflags, fmtflags mask)` — positionne un indicateur au sein d'un groupe (par ex. adjustfield)
- `unsetf(fmtflags)` — désactive des indicateurs précis

```cpp
#include <iostream>

int main() {
    // setf / unsetf directly
    std::cout.setf(std::ios::hex, std::ios::basefield);  // switch to hex
    std::cout << 255 << '\n';   // ff

    std::cout.unsetf(std::ios::hex);
    std::cout.setf(std::ios::dec, std::ios::basefield);  // back to decimal
    std::cout << 255 << '\n';   // 255

    // flags() snapshot and restore
    std::ios::fmtflags saved = std::cout.flags();        // save
    std::cout.setf(std::ios::showpos | std::ios::uppercase);
    std::cout << 42 << '\n';    // +42
    std::cout.flags(saved);     // restore
    std::cout << 42 << '\n';    // 42
}
```

---

### 1.6 Largeur, précision, remplissage

- `width(n)` — largeur de champ minimale pour la *prochaine* sortie formatée (se réinitialise après usage)
- `precision(n)` — chiffres significatifs (par défaut) ou chiffres après la virgule (avec `fixed`/`scientific`)
- `fill(c)` — caractère de remplissage quand le contenu est plus court que la largeur

```cpp
#include <iostream>

int main() {
    // width resets after one use
    std::cout.width(8);
    std::cout << 42 << '\n';        //       42  (6 spaces + 42)
    std::cout << 42 << '\n';        // 42        (width is gone)

    // fill persists until changed
    std::cout.fill('0');
    std::cout.width(6);
    std::cout << 42 << '\n';        // 000042

    // precision
    std::cout.precision(4);
    std::cout << 3.14159 << '\n';   // 3.142 (4 significant digits)

    std::cout.setf(std::ios::fixed, std::ios::floatfield);
    std::cout.precision(2);
    std::cout << 3.14159 << '\n';   // 3.14 (2 decimal places)
}
```

---

### 1.7 Locale et liaisons (ties)

- `getloc()` — renvoie la locale courante
- `imbue(locale)` — change la locale (affecte le formatage numérique/monétaire/horaire)
- `tie()` — renvoie un pointeur vers le flux lié (par défaut `cout` est lié à `cin`)
- `tie(ostream*)` — lie un flux pour qu'il soit vidé avant les lectures sur ce flux

```cpp
#include <iostream>
#include <locale>

int main() {
    // Imbue French locale for number formatting (e.g. thousands separator)
    std::cout.imbue(std::locale("fr_FR.UTF-8"));
    std::cout << 1000000.5 << '\n';   // 1 000 000,5 (locale-dependent)

    // tie: cout is flushed automatically before cin reads
    // This ensures prompts appear before blocking on input
    std::ostream* old_tie = std::cin.tie();  // old_tie == &std::cout
    std::cin.tie(nullptr);                   // remove the tie (less safe, faster)
    std::cin.tie(old_tie);                   // restore
}
```

---

### 1.8 Tampon et synchronisation

- `rdbuf()` — récupère le `streambuf` sous-jacent
- `rdbuf(streambuf*)` — redirige le flux vers un autre tampon
- `std::ios_base::sync_with_stdio(bool)` — synchronise les E/S C et C++ (par défaut : true)

```cpp
#include <iostream>
#include <sstream>

int main() {
    // Redirect cout to a string buffer
    std::ostringstream oss;
    std::streambuf* old = std::cout.rdbuf(oss.rdbuf());
    std::cout << "captured output";
    std::cout.rdbuf(old);           // restore cout
    std::cout << oss.str() << '\n'; // "captured output"

    // Disable sync for faster I/O (do this before any I/O)
    std::ios_base::sync_with_stdio(false);
    std::cin.tie(nullptr);
}
```

---

### 1.9 `std::istream` — entrée non formatée

#### Surcharges de `get()`

Lit des caractères sans sauter les blancs (contrairement à `>>`).

```cpp
#include <iostream>

int main() {
    // Read one char as int (returns EOF on end)
    int ch = std::cin.get();            // e.g. reads 'A', returns 65

    // Read one char into a variable
    char c;
    std::cin.get(c);                    // c = next char including spaces/newlines

    // Read up to n-1 chars into buffer, stops at newline (keeps it in stream)
    char buf[20];
    std::cin.get(buf, 20);              // reads max 19 chars

    // Same but with custom delimiter
    std::cin.get(buf, 20, ';');         // stops at ';' or 19 chars
}
```

#### `getline()` sur un istream

```cpp
char buf[50];
std::cin.getline(buf, 50);       // reads line, discards '\n'
std::cin.getline(buf, 50, ';');  // reads until ';', discards it
```

#### `read()` et `readsome()`

```cpp
#include <iostream>
#include <fstream>

int main() {
    std::ifstream f("data.bin", std::ios::binary);

    char data[16];
    f.read(data, 16);                    // read exactly 16 bytes
    std::streamsize got = f.gcount();    // how many were actually read

    // readsome: reads only what's immediately available (no blocking)
    char tmp[8];
    std::streamsize n = std::cin.readsome(tmp, 8);
}
```

#### `gcount()`

```cpp
std::cin.read(buf, 100);
std::cout << "Read " << std::cin.gcount() << " bytes\n";
```

---

### 1.10 `std::istream` — lecture anticipée et remise en place

- `peek()` — regarde le caractère suivant sans l'extraire
- `unget()` — remet en place le dernier caractère lu
- `putback(char)` — remet en place un caractère précis

```cpp
#include <iostream>

int main() {
    // peek: check what's coming without consuming it
    if (std::cin.peek() == '-') {
        char sign;
        std::cin >> sign;   // consume the '-'
    }

    // unget: put back whatever was last read
    char c;
    std::cin.get(c);
    if (c == '\n') std::cin.unget(); // put the newline back

    // putback: put a specific char back (may differ from what was read)
    std::cin.get(c);
    std::cin.putback('X'); // next get() will return 'X'
}
```

---

### 1.11 `std::istream` — sauter et se positionner

- `ignore()` — ignore un caractère
- `ignore(n)` — ignore jusqu'à n caractères
- `ignore(n, delim)` — ignore jusqu'à n caractères ou jusqu'à delim (inclus)
- `seekg(pos)` — se place à une position absolue
- `seekg(off, dir)` — se place relativement à `beg`, `cur` ou `end`
- `tellg()` — position de lecture courante

```cpp
#include <iostream>
#include <sstream>

int main() {
    // ignore: skip the '\n' left after >>
    int x;
    std::cin >> x;
    std::cin.ignore(1000, '\n'); // discard rest of line

    // seekg / tellg (works on file/string streams, not cin)
    std::istringstream ss("hello world");
    std::streampos pos = ss.tellg();  // pos = 0
    ss.seekg(6);                      // jump to position 6
    std::string word;
    ss >> word;                       // word = "world"
    ss.seekg(0, std::ios::beg);       // back to start
    ss >> word;                       // word = "hello"
}
```

---

### 1.12 `std::ostream` — sortie non formatée et positionnement

- `put(char)` — écrit un seul caractère
- `write(ptr, n)` — écrit n octets bruts
- `flush()` — vide le tampon de sortie
- `seekp(pos)` / `seekp(off, dir)` — déplace la position d'écriture
- `tellp()` — position d'écriture courante

```cpp
#include <iostream>
#include <fstream>

int main() {
    // put: single character
    std::cout.put('A');          // prints A (no newline)
    std::cout.put('\n');

    // write: raw block (good for binary or fixed-length output)
    const char msg[] = "hello";
    std::cout.write(msg, 5);     // prints "hello"
    std::cout.put('\n');

    // flush: force buffered output to the terminal/file
    std::cout << "progress..." << std::flush; // immediately visible

    // seekp / tellp on file streams
    std::fstream f("out.bin", std::ios::in | std::ios::out | std::ios::binary);
    f.seekp(10);                 // move write head to byte 10
    f.write("XX", 2);           // overwrite bytes 10-11
    std::streampos p = f.tellp(); // p = 12
}
```

---

### 1.13 Groupes d'indicateurs de formatage `ios_base`

**Adjustfield** (alignement) :
```cpp
std::cout << std::left  << std::setw(10) << "hi" << "|\n"; // "hi        |"
std::cout << std::right << std::setw(10) << "hi" << "|\n"; // "        hi|"
std::cout << std::internal << std::setw(10) << -42 << '\n'; // "-       42"
```

**Basefield** (base des entiers) :
```cpp
std::cout << std::dec << 255 << '\n'; // 255
std::cout << std::oct << 255 << '\n'; // 377
std::cout << std::hex << 255 << '\n'; // ff
```

**Floatfield** (style des flottants) :
```cpp
double v = 123456.789;
std::cout << std::defaultfloat << v << '\n';              // 123457
std::cout << std::fixed       << std::setprecision(2) << v << '\n'; // 123456.79
std::cout << std::scientific  << std::setprecision(2) << v << '\n'; // 1.23e+05
std::cout << std::hexfloat    << v << '\n';               // 0x1.e240cap+16
```

**Autres indicateurs courants** :
```cpp
std::cout << std::boolalpha  << true  << '\n'; // true  (not 1)
std::cout << std::noboolalpha << true << '\n'; // 1
std::cout << std::showbase   << std::hex << 255 << '\n'; // 0xff
std::cout << std::showpos    << 42   << '\n';  // +42
std::cout << std::showpoint  << 1.0  << '\n';  // 1.00000
std::cout << std::uppercase  << std::hex << 255 << '\n'; // FF
```

---

### 1.14 Manipulateurs de flux de base

- `std::endl` — insère `'\n'` et vide le tampon
- `std::ends` — insère `'\0'` (utile dans un `ostringstream`)
- `std::flush` — vide le tampon sans retour à la ligne
- `std::ws` — saute les blancs de tête en entrée

```cpp
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::cout << "line 1" << std::endl; // newline + immediate flush
    std::cout << "buffered" << std::flush; // no newline, just flush

    std::ostringstream oss;
    oss << "hello" << std::ends;        // oss contains "hello\0"

    // std::ws: discard whitespace before reading
    std::istringstream ss("   42");
    int n;
    ss >> std::ws >> n;                 // n = 42 (spaces skipped)
}
```

---

## 2. `<iomanip>`

`<iomanip>` fournit des manipulateurs paramétrés pour le formatage.

---

### 2.1 `std::setw(n)` — largeur de champ

Fixe la largeur minimale pour la **prochaine** opération formatée seulement (la largeur se réinitialise après chaque usage).

```cpp
#include <iostream>
#include <iomanip>

int main() {
    std::cout << std::setw(8) << 42     << '\n'; //       42
    std::cout << std::setw(8) << "hi"   << '\n'; //       hi
    std::cout << std::setw(8) << 3.14   << '\n'; //     3.14

    // Combine with setfill and alignment
    std::cout << std::setfill('-') << std::setw(10) << std::left  << "left"  << '\n'; // left------
    std::cout << std::setfill('-') << std::setw(10) << std::right << "right" << '\n'; // -----right
}
```

---

### 2.2 `std::setfill(c)` — caractère de remplissage

Fixe le caractère de remplissage (persiste jusqu'à changement, contrairement à `setw`).

```cpp
#include <iostream>
#include <iomanip>

int main() {
    // Zero-pad numbers (classic use)
    std::cout << std::setfill('0') << std::setw(5) << 42   << '\n'; // 00042
    std::cout << std::setfill('0') << std::setw(5) << 7    << '\n'; // 00007

    // Dot separator for alignment in tables
    std::cout << std::setfill('.')
              << std::setw(20) << std::left << "Item"
              << std::setw(6)  << std::right << 9.99 << '\n';
    // Item................  9.99
}
```

---

### 2.3 `std::setprecision(n)` — précision des flottants

```cpp
#include <iostream>
#include <iomanip>

int main() {
    double pi = 3.14159265358979;

    // Default: n significant digits
    std::cout << std::setprecision(3) << pi << '\n'; // 3.14

    // With fixed: n digits after the decimal point
    std::cout << std::fixed << std::setprecision(5) << pi << '\n'; // 3.14159

    // With scientific
    std::cout << std::scientific << std::setprecision(2) << pi << '\n'; // 3.14e+00

    // Back to default
    std::cout << std::defaultfloat << std::setprecision(6) << pi << '\n'; // 3.14159
}
```

---

### 2.4 `std::setbase(n)` — base des entiers

```cpp
#include <iostream>
#include <iomanip>

int main() {
    int n = 255;
    std::cout << std::setbase(10) << n << '\n'; // 255
    std::cout << std::setbase(16) << n << '\n'; // ff
    std::cout << std::setbase(8)  << n << '\n'; // 377

    // setbase(0) on input: auto-detect prefix (0x = hex, 0 = octal, else decimal)
    int x;
    std::istringstream ss("0xff");
    ss >> std::setbase(0) >> x; // x = 255
}
```

---

### 2.5 `std::showbase` / `std::noshowbase` — préfixe de base

```cpp
#include <iostream>
#include <iomanip>

int main() {
    std::cout << std::hex << std::showbase << 255 << '\n';  // 0xff
    std::cout << std::oct << std::showbase << 255 << '\n';  // 0377
    std::cout << std::hex << std::noshowbase << 255 << '\n'; // ff
}
```

---

### 2.6 `std::showpos` / `std::noshowpos` — signe `+` explicite

```cpp
#include <iostream>
#include <iomanip>

int main() {
    std::cout << std::showpos << 42   << '\n'; // +42
    std::cout << std::showpos << -42  << '\n'; // -42 (sign already there)
    std::cout << std::showpos << 0    << '\n'; // +0
    std::cout << std::noshowpos << 42 << '\n'; // 42
}
```

---

### 2.7 `std::boolalpha` / `std::noboolalpha`

```cpp
#include <iostream>
#include <iomanip>
#include <sstream>

int main() {
    // Output
    std::cout << std::boolalpha  << true << " " << false << '\n'; // true false
    std::cout << std::noboolalpha << true << " " << false << '\n'; // 1 0

    // Input: also affects parsing
    bool b;
    std::istringstream ss("true");
    ss >> std::boolalpha >> b; // b = true
}
```

---

### 2.8 `std::uppercase` / `std::nouppercase`

```cpp
#include <iostream>
#include <iomanip>

int main() {
    std::cout << std::uppercase << std::hex << 0xdeadbeef << '\n'; // DEADBEEF
    std::cout << std::uppercase << std::scientific << 1234.5 << '\n'; // 1.2345E+03
    std::cout << std::nouppercase << std::hex << 0xdeadbeef << '\n'; // deadbeef
}
```

---

### 2.9 `std::showpoint` / `std::noshowpoint`

Force ou supprime la virgule décimale et les zéros de fin pour les valeurs flottantes.

```cpp
#include <iostream>
#include <iomanip>

int main() {
    std::cout << std::showpoint  << 1.0  << '\n'; // 1.00000 (decimal + zeros shown)
    std::cout << std::noshowpoint << 1.0 << '\n'; // 1       (no trailing zeros)
    std::cout << std::showpoint  << 1.5  << '\n'; // 1.50000
}
```

---

### 2.10 `std::skipws` / `std::noskipws`

Contrôle si `>>` saute les blancs de tête. Activé par défaut.

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::istringstream ss("  A  B");
    char c;

    // Default (skipws on): skips spaces before each char
    ss >> c; // c = 'A'
    ss >> c; // c = 'B'

    ss.clear(); ss.str("  A  B");
    ss >> std::noskipws;
    ss >> c; // c = ' ' (space is read as-is)
    ss >> c; // c = ' '
    ss >> c; // c = 'A'
}
```

---

### 2.11 `std::unitbuf` / `std::nounitbuf`

Vide le tampon après chaque opération de sortie (comme le comportement par défaut de `cerr`).

```cpp
#include <iostream>

int main() {
    // With unitbuf: every << flushes immediately (slow but safe for logs)
    std::cout << std::unitbuf;
    std::cout << "step 1\n"; // flushed instantly
    std::cout << "step 2\n"; // flushed instantly

    std::cout << std::nounitbuf; // back to normal buffered output
}
```

---

### 2.12 `std::get_money` / `std::put_money`

Analyse et formate des valeurs monétaires selon la locale du flux.

```cpp
#include <iostream>
#include <iomanip>
#include <sstream>
#include <locale>

int main() {
    // put_money: format a monetary value (in minor units, e.g. cents)
    std::cout.imbue(std::locale("en_US.UTF-8"));
    std::cout << std::showbase << std::put_money(123456) << '\n'; // $1,234.56

    // get_money: parse a monetary value from input
    long double amount;
    std::istringstream ss("$1,234.56");
    ss.imbue(std::locale("en_US.UTF-8"));
    ss >> std::get_money(amount); // amount = 123456 (minor units)
}
```

---

### 2.13 `std::get_time` / `std::put_time`

Analyse et formate des dates/heures via `std::tm`.

```cpp
#include <iostream>
#include <iomanip>
#include <sstream>
#include <ctime>

int main() {
    // put_time: format a std::tm struct
    std::time_t t = std::time(nullptr);
    std::tm* now = std::localtime(&t);
    std::cout << std::put_time(now, "%Y-%m-%d %H:%M:%S") << '\n'; // 2026-04-10 14:30:00

    // get_time: parse a date string into std::tm
    std::tm parsed = {};
    std::istringstream ss("2026-04-10 14:30:00");
    ss >> std::get_time(&parsed, "%Y-%m-%d %H:%M:%S");
    if (!ss.fail())
        std::cout << "Year: " << (parsed.tm_year + 1900) << '\n'; // Year: 2026

    // Common format specifiers:
    // %Y = 4-digit year, %m = month (01-12), %d = day (01-31)
    // %H = hour (00-23), %M = minute, %S = second
    // %A = weekday name, %B = month name, %I = 12h hour, %p = AM/PM
}
```

---

## 3. Combiner les manipulateurs — schémas pratiques

### Sortie en tableau formaté

```cpp
#include <iostream>
#include <iomanip>
#include <string>

int main() {
    const int W1 = 16, W2 = 8, W3 = 10;
    std::cout << std::left
              << std::setw(W1) << "Name"
              << std::setw(W2) << "Score"
              << std::setw(W3) << "Grade" << '\n';
    std::cout << std::string(W1 + W2 + W3, '-') << '\n';

    std::cout << std::setw(W1) << "Alice"
              << std::setw(W2) << std::right << std::fixed << std::setprecision(1) << 95.5
              << std::setw(W3) << "A" << '\n';
    std::cout << std::left
              << std::setw(W1) << "Bob"
              << std::setw(W2) << std::right << 78.0
              << std::setw(W3) << "C+" << '\n';
}
// Name            Score     Grade
// ----------------------------------
// Alice             95.5         A
// Bob               78.0        C+
```

### Lire et valider une saisie utilisateur

```cpp
#include <iostream>
#include <limits>

int readInt(const std::string& prompt) {
    int x;
    while (true) {
        std::cout << prompt;
        if (std::cin >> x) break;             // success
        std::cin.clear();                      // clear error flags
        std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // flush bad input
        std::cout << "Invalid input, try again.\n";
    }
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n'); // flush trailing newline
    return x;
}
```

### Rediriger `cout` pour capturer la sortie

```cpp
#include <iostream>
#include <sstream>

int main() {
    std::ostringstream buffer;
    std::streambuf* old = std::cout.rdbuf(buffer.rdbuf()); // redirect

    std::cout << "Hello, captured world!";

    std::cout.rdbuf(old);                // restore
    std::string captured = buffer.str(); // "Hello, captured world!"
    std::cout << captured << '\n';
}
```

---

## 4. Distinctions importantes

- `<iostream>` te donne les objets/classes de flux et les opérations de flux centrales.
- `<iomanip>` te donne les manipulateurs de formatage (surtout ceux paramétrés : `setw`, `setprecision`, `setfill`, `setbase`, `put_time`, `put_money`).
- La plupart des manipulateurs de type indicateur (`hex`, `fixed`, `left`, `boolalpha`, …) sont persistants — ils restent actifs jusqu'à un changement explicite.
- `setw` est le **seul** manipulateur courant qui se réinitialise après un usage.
- Préfère `'\n'` à `std::endl` dans les boucles où la performance compte ; `endl` vide le tampon à chaque appel.
