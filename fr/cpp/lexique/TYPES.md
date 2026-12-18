# `char` / `int` / `float` / `double` / `short` / `long` / `signed` / `unsigned` / `wchar_t` — les types fondamentaux

> 🇬🇧 [English version](../../../en/cpp/lexique/TYPES.md)

> **En bref.** Les types valeur intégrés hérités du C. `int` pour les entiers, `double` pour les flottants, `char` pour les octets/caractères, `bool` pour le vrai/faux — ça couvre 95 % du code 42. `short`, `long`, `signed`, `unsigned` sont des **modificateurs** qui échangent de l'amplitude contre de la taille. Les tailles sont des *minimums*, pas des garanties.

Voir aussi : [`BOOL.md`](BOOL.md) · [`VOID.md`](VOID.md) · [`SIZEOF.md`](SIZEOF.md) · [`ENUM.md`](ENUM.md) · calcul en virgule fixe : [`CPP02.md`](../projets/modules/CPP02.md)

---

## 1. La gamme (macOS/Linux 64 bits typique)

| Type | Taille | Amplitude (typique) | À utiliser pour |
|---|---|---|---|
| `bool` | 1 o | `true` / `false` | valeurs de vérité |
| `char` | 1 o | −128…127 | un octet, un caractère ASCII |
| `unsigned char` | 1 o | 0…255 | octets bruts |
| `short` | 2 o | ±32 767 | rarement — stockage compact |
| `int` | 4 o | ±2,1 × 10⁹ | **entier par défaut** |
| `unsigned int` | 4 o | 0…4,2 × 10⁹ | masques de bits, jamais des « comptes » |
| `long` | 8 o | ±9,2 × 10¹⁸ | quand `int` risque de déborder |
| `float` | 4 o | ~7 chiffres | **seulement quand le sujet le demande** (CPP02) |
| `double` | 8 o | ~15 chiffres | **flottant par défaut** |
| `wchar_t` | 4 o | caractère large | chaînes larges — jamais à 42 |

Le standard promet seulement `char ≤ short ≤ int ≤ long`. `sizeof(char)` vaut **toujours 1** ; tout le reste dépend de la plateforme — c'est à ça que sert [`sizeof`](SIZEOF.md).

## 2. Les littéraux choisissent un type

```cpp
42      // int
42u     // unsigned
42l     // long
3.14    // double  ← note: NOT float
3.14f   // float
'a'     // char
"a"     // const char[2] — array, not char!
```

C'est pourquoi CPP02 te fait écrire `roundf(3.14f)` — mélanger `float` et `double` provoque une promotion silencieuse.

## 3. Conversions — là où sont enterrés les cadavres

```cpp
int    i = 3.99;        // 3     — truncation, not rounding
char   c = 300;         // 💥 implementation-defined — doesn't fit
double d = 1 / 2;       // 0.0   — INTEGER division happened first
double e = 1.0 / 2;     // 0.5   — one double infects the expression
```

**La comparaison signé/non signé** est le grand classique :

```cpp
std::string s = "hi";
for (int i = 0; i < s.size(); ++i)   // ⚠️ int vs size_t warning
```
`s.size()` renvoie un type non signé ; si `i` était négatif, la comparaison deviendrait folle (−1 devient énorme). Utilise `std::string::size_type` ou `size_t` pour les index.

```
   unsigned wraparound:      0
                          ▲  │
                 4294967295◄─┘ −1 "underflows" to the top
```

**Dépassement :** le non signé reboucle (comportement défini). Le dépassement signé est un **UB** — le compilateur peut supposer qu'il n'arrive jamais.

## 4. Les promotions en une image

```
   char, short ──► int ──► unsigned ──► long ──► float ──► double
                  (everything small is promoted to int before math)
```

Deux conséquences : `char + char` est un `int` ; et afficher le résultat d'un calcul sur un `char` peut demander un cast retour : `static_cast<char>(c + 1)`.

## 5. Astuces

- Paire par défaut : `int` + `double`. N'en prends d'autres qu'avec une raison (le sujet, un tampon d'octets, un masque de bits).
- `unsigned` pour « ne peut pas être négatif » est un piège — la soustraction passe sous zéro. Utilise-le pour des **bits**, pas pour des **comptes**.
- Comparer des flottants avec `==` échoue après des calculs ; compare `fabs(a-b) < epsilon`. C'est tout l'enjeu de CPP02.
