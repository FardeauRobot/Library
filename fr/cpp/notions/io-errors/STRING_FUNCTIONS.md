# `std::string` — référence complète

> 🇬🇧 [English version](../../../../en/cpp/notions/io-errors/STRING_FUNCTIONS.md)

`std::string` vit dans `<string>` et est un `typedef` de `std::basic_string<char>`. Tout ce qui suit est du C++98 sauf mention **(C++11)**.

## Modèle mental rapide

Une `std::string` possède un tampon de `char` alloué sur le tas et trois nombres : la **taille** (caractères actuellement stockés), la **capacité** (octets disponibles avant réallocation), et le pointeur. Elle garantit que le tampon reste terminé par un nul pour que `c_str()` marche en O(1).

---

## Construction & affectation

| Fonction | Rôle |
|---|---|
| `string()` | Chaîne vide |
| `string(const string& s)` | Copie |
| `string(const string& s, size_t pos, size_t len = npos)` | Copie de sous-chaîne depuis `s[pos..pos+len]` |
| `string(const char* s)` | Depuis une chaîne C (lit jusqu'au `\0`) |
| `string(const char* s, size_t n)` | Les `n` premiers caractères de `s` (pas besoin de `\0`) |
| `string(size_t n, char c)` | `n` copies de `c` |
| `string(InputIt first, InputIt last)` | Depuis un intervalle d'itérateurs |
| `operator=(const string&)` / `(const char*)` / `(char)` | Affectation |
| `assign(...)` | Mêmes surcharges que les constructeurs ; remplace le contenu |

```cpp
std::string a;                  // ""
std::string b("hello");         // "hello"
std::string c(5, 'x');          // "xxxxx"
std::string d(b, 1, 3);         // "ell"
a.assign("world");              // a = "world"
```

---

## Accès aux éléments

| Fonction | Renvoie | Notes |
|---|---|---|
| `operator[](size_t i)` | `char&` | **Pas de vérification des bornes** ; UB si `i > size()` |
| `at(size_t i)` | `char&` | Lance `std::out_of_range` |
| `front()` **(C++11)** | `char&` | Premier caractère ; UB si vide |
| `back()` **(C++11)** | `char&` | Dernier caractère ; UB si vide |
| `data()` | `const char*` | Pointeur vers le tampon interne (terminé par un nul depuis C++11) |
| `c_str()` | `const char*` | Vue en chaîne C terminée par un nul |

```cpp
std::string s = "abc";
s[0];          // 'a'
s.at(10);      // throws
s.c_str();     // "abc\0..."
```

---

## Itérateurs

| Fonction | Renvoie |
|---|---|
| `begin()` / `end()` | `iterator` |
| `rbegin()` / `rend()` | `reverse_iterator` |
| `cbegin()` / `cend()` **(C++11)** | `const_iterator` |
| `crbegin()` / `crend()` **(C++11)** | `const_reverse_iterator` |

```cpp
for (std::string::iterator it = s.begin(); it != s.end(); ++it)
    std::cout << *it;
```

---

## Capacité

| Fonction | Renvoie | Rôle |
|---|---|---|
| `size()` / `length()` | `size_t` | Nombre de caractères (identiques, les deux existent par compatibilité) |
| `empty()` | `bool` | `size() == 0` |
| `max_size()` | `size_t` | Taille maximale théorique (en général énorme) |
| `capacity()` | `size_t` | Capacité actuellement allouée |
| `reserve(size_t n)` | `void` | Garantit capacité ≥ `n` (évite les réallocations) |
| `resize(size_t n)` | `void` | Fixe la taille à `n` ; complète avec `\0` ou un caractère donné |
| `resize(size_t n, char c)` | `void` | Pareil, mais complète avec `c` |
| `shrink_to_fit()` **(C++11)** | `void` | Demande une réduction de capacité |
| `clear()` | `void` | Met la taille à 0 (ne libère pas la capacité) |

---

## Modificateurs

### Ajout

| Fonction | Rôle |
|---|---|
| `operator+=` | Accepte `string`, `char*`, `char` |
| `append(const string&)` | Concatène |
| `append(const string&, size_t pos, size_t len)` | Ajoute une sous-chaîne |
| `append(const char*)` / `append(const char*, size_t n)` | Depuis une chaîne C |
| `append(size_t n, char c)` | `n` copies de `c` |
| `append(InputIt first, InputIt last)` | Ajout d'un intervalle |
| `push_back(char c)` | Ajoute un seul caractère |

### Insertion

| Fonction | Rôle |
|---|---|
| `insert(size_t pos, const string& s)` | Insère `s` à `pos` |
| `insert(size_t pos, const char* s)` | Depuis une chaîne C |
| `insert(size_t pos, size_t n, char c)` | `n` copies de `c` |
| `insert(iterator p, char c)` | Insère à l'itérateur |
| `insert(iterator p, size_t n, char c)` | Plusieurs caractères à l'itérateur |
| `insert(iterator p, InputIt first, InputIt last)` | Intervalle à l'itérateur |

### Suppression

| Fonction | Rôle |
|---|---|
| `erase(size_t pos = 0, size_t len = npos)` | Supprime `[pos, pos+len)` |
| `erase(iterator p)` | Supprime le caractère en `p` |
| `erase(iterator first, iterator last)` | Supprime l'intervalle |
| `pop_back()` **(C++11)** | Supprime le dernier caractère |

### Remplacement

| Fonction | Rôle |
|---|---|
| `replace(size_t pos, size_t len, const string& s)` | Remplace `[pos, pos+len)` par `s` |
| `replace(size_t pos, size_t len, const char* s, size_t n)` | Variante chaîne C |
| `replace(size_t pos, size_t len, size_t n, char c)` | Variante de remplissage |
| `replace(iterator i1, iterator i2, ...)` | Surcharges par itérateurs pour tout ce qui précède |

### Autres

| Fonction | Rôle |
|---|---|
| `swap(string& other)` | Échange en O(1) |
| `copy(char* dst, size_t len, size_t pos = 0)` | Copie dans un tampon `char*` ; **ne termine pas** par un nul |

```cpp
std::string s = "hello";
s += " world";              // "hello world"
s.insert(5, ",");           // "hello, world"
s.erase(5, 1);              // "hello world"
s.replace(6, 5, "there");   // "hello there"
s.push_back('!');           // "hello there!"
```

---

## Opérations sur les chaînes

### Recherche

Toutes renvoient un `size_t` — soit la position trouvée, soit `std::string::npos` si rien n'est trouvé.

| Fonction | Trouve |
|---|---|
| `find(const string& s, size_t pos = 0)` | Première occurrence de `s` à partir de `pos` |
| `find(const char* s, size_t pos = 0)` | Pareil, chaîne C |
| `find(char c, size_t pos = 0)` | Première occurrence de `c` |
| `rfind(...)` | Dernière occurrence à `pos` ou avant |
| `find_first_of(const string& chars, size_t pos = 0)` | Premier caractère présent dans `chars` |
| `find_last_of(...)` | Dernier caractère présent dans `chars` |
| `find_first_not_of(...)` | Premier caractère **absent** de `chars` |
| `find_last_not_of(...)` | Dernier caractère **absent** de `chars` |

```cpp
std::string s = "hello world";
s.find("world");              // 6
s.find('z');                  // std::string::npos
s.find_first_of("aeiou");     // 1 ('e')
s.find_last_not_of(" ");      // 10 ('d')

if (s.find("xyz") == std::string::npos) { /* not found */ }
```

### Extraction

| Fonction | Renvoie |
|---|---|
| `substr(size_t pos = 0, size_t len = npos)` | Nouvelle `string`, copie de `[pos, pos+len)` |

```cpp
std::string("hello").substr(1, 3);  // "ell"
```

### Comparaison

`compare(...)` renvoie un `int` : `0` si égales, négatif si `*this` < l'argument, positif sinon.

| Fonction | |
|---|---|
| `compare(const string& s)` | Compare les chaînes entières |
| `compare(size_t pos, size_t len, const string& s)` | Compare une sous-chaîne à `s` |
| `compare(size_t pos, size_t len, const string& s, size_t subpos, size_t sublen)` | Sous-chaîne vs sous-chaîne |
| `compare(const char* s)` | vs chaîne C |
| `compare(size_t pos, size_t len, const char* s, size_t n)` | Sous-chaîne vs les `n` premiers caractères d'une chaîne C |

En général, on préfère les opérateurs `==`, `!=`, `<`, `>`, `<=`, `>=` pour l'égalité/l'ordre.

---

## Fonctions non membres

| Fonction | Rôle |
|---|---|
| `operator+` | Concaténation (renvoie une nouvelle `string`) |
| `operator==`, `!=`, `<`, `>`, `<=`, `>=` | Comparaison lexicographique |
| `operator<<` | Écrit dans un `ostream` |
| `operator>>` | Lit un mot délimité par des espaces depuis un `istream` |
| `std::getline(istream& is, string& str, char delim = '\n')` | Lit une ligne entière (ou jusqu'à `delim`) |
| `std::swap(string&, string&)` | Échange en fonction libre |

### Conversions C++11

| Fonction | Rôle |
|---|---|
| `std::to_string(int/long/double/...)` | Nombre → chaîne |
| `std::stoi`, `std::stol`, `std::stoll` | Chaîne → entier |
| `std::stof`, `std::stod`, `std::stold` | Chaîne → flottant |
| `std::stoul`, `std::stoull` | Chaîne → non signé |

```cpp
std::string line;
std::getline(std::cin, line);                // read entire line
std::string combined = "x = " + std::to_string(42);
```

---

## Constantes

| Constante | Valeur |
|---|---|
| `std::string::npos` | `static_cast<size_t>(-1)` — la sentinelle « non trouvé » / « jusqu'à la fin » |

---

## Pièges

- **`operator[]` ne vérifie pas les bornes** — utilise `at()` si tu as besoin de sécurité.
- **`c_str()` n'est valide que jusqu'à la modification de la chaîne** — ne garde pas le pointeur longtemps.
- **`size()` renvoie un `size_t` (non signé).** Soustraire peut boucler par le bas : `s.size() - 10` quand `s.size() < 10` donne un nombre énorme. Convertis en signé ou vérifie d'abord.
- **`find` renvoie un `size_t` ; `-1` vaut `npos`.** Compare toujours à `std::string::npos`, jamais à `-1`.
- **`substr(pos)` avec `pos > size()` lance `std::out_of_range`.** `pos == size()` est permis (renvoie une chaîne vide).
- **Les littéraux de chaîne sont des `const char[]`, pas des `std::string`.** Concaténer deux littéraux (`"a" + "b"`) est de l'arithmétique de pointeurs et échoue. Au moins un opérande doit être une `std::string`.
