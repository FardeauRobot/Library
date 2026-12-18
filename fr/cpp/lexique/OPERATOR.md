# `operator` — faire se comporter ton type comme un type intégré

> 🇬🇧 [English version](../../../en/cpp/lexique/OPERATOR.md)

> **En bref.** `operator` est un mot-clé qui sert à déclarer une fonction surchargeant un opérateur intégré (`+`, `-`, `<<`, `[]`, `()`, conversions, etc.). Ça ressemble à du sucre syntaxique, mais c'est une fonction ordinaire — même convention d'appel, même résolution de surcharge, mêmes décisions à la compilation.

Voir aussi : [`OPERATOR_OVERLOADING.md`](../notions/oop/OPERATOR_OVERLOADING.md) · [`FRIEND.md`](FRIEND.md) · [`EXPLICIT.md`](EXPLICIT.md) · [`THIS.md`](THIS.md)

---

## 1. La syntaxe

```cpp
ReturnType operator<symbol>(parameters);
```

Le mot-clé `operator` suivi du symbole de l'opérateur devient le nom de la fonction. La fonction peut être membre ou libre (selon l'opérateur).

```cpp
class Fixed {
    int _raw;
public:
    Fixed operator+(const Fixed& other) const;          // member
    Fixed& operator++();                                 // member, prefix ++
    Fixed  operator++(int);                              // member, postfix ++ (dummy int param)
    bool operator<(const Fixed& other) const;           // member, comparison
};

std::ostream& operator<<(std::ostream& os, const Fixed& f);   // free, stream insertion
```

C'est tout le principe. Désormais `a + b`, `a < b`, `++a`, `std::cout << a` marchent tous pour ton type.

---

## 2. La liste complète des opérateurs surchargeables (C++98)

```
   arithmetic:      +    -    *    /    %
   compound assign: +=   -=   *=   /=   %=
   bitwise:         &    |    ^    ~    <<   >>
   compound assign: &=   |=   ^=   <<=  >>=
   logical:         !    &&   ||
   comparison:      ==   !=   <    >    <=   >=
   increment/dec:   ++   --
   special:         =    []   ()   ->   ->*   ,
   memory:          new  new[]  delete  delete[]
   conversion:      operator T()
   address:         &    *
```

Tu **ne peux pas** surcharger :

- `.` (accès membre — trop particulier)
- `.*` (accès via pointeur sur membre)
- `::` (résolution de portée)
- `?:` (ternaire)
- `sizeof`
- `typeid`
- les éléments du préprocesseur comme `#`, `##`

Tu **ne peux pas** inventer de nouveaux opérateurs (`**`, `<>`, etc.). Seulement ceux qui existent.

---

## 3. Membre ou fonction libre — lequel est lequel ?

```
    member          when the operator's left-hand operand is YOUR type
                    and you want privileged access to its state.

    free function   when the LHS may not be your type
                    (e.g., 2 * MyVec, std::cout << MyType).
```

Ces opérateurs **doivent** être membres :

| Pourquoi | Opérateurs |
|---|---|
| Sémantique d'accès liée à `this` | `=`, `[]`, `()`, `->`, `->*` |

Ces opérateurs **doivent** être des fonctions libres :

| Pourquoi | Opérateurs |
|---|---|
| Symétriques, l'opérande de gauche peut nécessiter une conversion | (Pas d'obligation formelle, mais `<<` / `>>` pour les flux sont en pratique toujours libres) |

Les autres peuvent être l'un ou l'autre. En règle générale :

- **D'abord l'affectation composée** (`+=`, `-=`, `*=`, etc.) en membres.
- **Puis les versions symétriques** (`+`, `-`, `*`) en fonctions libres définies à partir de l'affectation composée.
- **Les opérateurs de flux** en fonctions libres.

```cpp
class Vec {
    float _x, _y;
public:
    Vec& operator+=(const Vec& other) {
        _x += other._x; _y += other._y;
        return *this;
    }
};

Vec operator+(Vec a, const Vec& b) {     // pass-by-value of LHS, returns a copy
    a += b;
    return a;
}
```

Pourquoi passer `Vec a` par valeur ? Tu vas de toute façon le copier pour produire le résultat ; laisse le compilateur faire la RVO/le déplacement.

---

## 4. Schémas d'implémentation par opérateur

### 4.1 `operator=` (affectation par copie) — voir la forme canonique

```cpp
MyClass& MyClass::operator=(const MyClass& other) {
    if (this != &other) {
        // copy each member
        _data = other._data;
    }
    return *this;
}
```

Trois règles :
1. Prendre par `const&`.
2. Garde contre l'auto-affectation (`if (this != &other)`).
3. Renvoyer `*this` par référence.

### 4.2 `operator==` et `operator!=`

Définis `==` et déduis-en `!=` :

```cpp
bool operator==(const Fixed& a, const Fixed& b) { return a.raw() == b.raw(); }
bool operator!=(const Fixed& a, const Fixed& b) { return !(a == b); }
```

En C++20+, tu utiliserais `<=>` (l'opérateur « vaisseau spatial »), mais ce n'est pas au programme de 42.

### 4.3 `operator<` et compagnie — en définir un, déduire les autres

```cpp
bool operator<(const F& a, const F& b)  { return a.raw() <  b.raw(); }
bool operator>(const F& a, const F& b)  { return  b < a; }
bool operator<=(const F& a, const F& b) { return !(b < a); }
bool operator>=(const F& a, const F& b) { return !(a < b); }
```

C'est le modèle de l'**ordre faible strict**.

### 4.4 `operator++` et `operator--` — préfixe vs suffixe

```cpp
class C {
public:
    C& operator++();         // prefix:  ++c → returns *this by reference
    C  operator++(int);      // postfix: c++ → returns the OLD value by value
};
```

Le paramètre `int` factice est le seul moyen de distinguer préfixe et suffixe au niveau de la syntaxe. N'y fais pas passer de valeur ; c'est une étiquette.

```cpp
C& C::operator++()        { _v += 1; return *this; }
C  C::operator++(int)     { C tmp = *this; ++(*this); return tmp; }
```

Le suffixe est plus coûteux (il fait une copie). Préfère le préfixe quand tu n'as pas besoin de l'ancienne valeur.

### 4.5 `operator[]` — indexation de tableau

```cpp
class Buffer {
    char _data[1024];
public:
    char&       operator[](std::size_t i)       { return _data[i]; }
    const char& operator[](std::size_t i) const { return _data[i]; }
};
```

Deux surcharges — l'une pour l'accès modifiable, l'autre en lecture seule. Le compilateur choisit la bonne selon que le buffer est `const` ou non.

### 4.6 `operator()` — appel de fonction (foncteur)

```cpp
class Adder {
    int _n;
public:
    Adder(int n) : _n(n) {}
    int operator()(int x) const { return x + _n; }      // a "callable"
};

Adder add5(5);
add5(10);          // 15
```

Les foncteurs sont omniprésents dans la STL — `std::sort(v.begin(), v.end(), Adder(...))` et consorts.

### 4.7 `operator<<` pour la sortie

```cpp
std::ostream& operator<<(std::ostream& os, const Fixed& f) {
    return os << (f.raw() / 256.0f);
}
```

Toujours :
- Prendre `os` par référence (non const — les flux se modifient).
- Prendre ton type par référence const.
- Renvoyer `os` pour permettre l'enchaînement (`std::cout << a << b << '\n';`).
- Fonction libre, souvent `friend` si tu as besoin d'un accès privé (ou utilise un accesseur public).

### 4.8 L'opérateur de conversion

```cpp
class Fixed {
public:
    operator float() const { return _raw / 256.0f; }
};

Fixed f(2);
float x = f;       // implicit conversion via operator float
```

En C++98, tu ne peux pas rendre les opérateurs de conversion `explicit`. Sois très prudent — ils se déclenchent dans de nombreux contextes et sont une source majeure de bugs du genre « mais qu'est-ce qui vient de se passer ».

---

## 5. Vue matérielle — comme n'importe quelle fonction

`operator+` n'est qu'une fonction. Il n'y a pas de « souche d'opérateur » ni de chemin spécial. Après la résolution de surcharge :

```cpp
Vec a, b, c;
c = a + b;
```

devient :

```cpp
c.operator=(operator+(a, b));      // free + and member =
```

Ça compile en deux appels de fonction. L'optimiseur peut insérer les deux en ligne, surtout pour de petits types.

```
   source: c = a + b;

   compiler: which 'operator+' fits (Vec, Vec)? → free fn version.
             which 'operator=' fits Vec on Vec? → member version.

   IR: t = operator+(a, b);
       c.operator=(t);

   asm (after inlining):
   addss  xmm0, xmm1            ; vector add (if compiler vectorized)
   ...
```

Il n'y a aucune différence à l'exécution entre `a + b` et `operator+(a, b)`. Ce sont des synonymes.

---

## 6. Résolution de surcharge et `operator`

Les mêmes règles que pour n'importe quelle fonction surchargée :

1. Le compilateur rassemble toutes les surcharges candidates (membres, libres, dans la portée, ADL).
2. Les paramètres de chaque candidate sont confrontés aux types réels des arguments.
3. La meilleure correspondance viable gagne. Une égalité provoque une erreur d'ambiguïté.

C'est pourquoi les déclarations `friend` comptent parfois — pour rendre l'opérateur visible au site d'appel.

---

## 7. Le schéma d'opérateurs de la norme 42

Pour une classe `Fixed` avec un seul `int _raw` privé :

```cpp
// Fixed.hpp
class Fixed {
    int _raw;

public:
    // OCF
    Fixed();
    Fixed(int);
    Fixed(float);
    Fixed(const Fixed& other);
    Fixed& operator=(const Fixed& other);
    ~Fixed();

    // arithmetic (members because we need _raw)
    Fixed operator+(const Fixed& other) const;
    Fixed operator-(const Fixed& other) const;
    Fixed operator*(const Fixed& other) const;
    Fixed operator/(const Fixed& other) const;

    // comparison
    bool operator< (const Fixed& other) const;
    bool operator> (const Fixed& other) const;
    bool operator<=(const Fixed& other) const;
    bool operator>=(const Fixed& other) const;
    bool operator==(const Fixed& other) const;
    bool operator!=(const Fixed& other) const;

    // increment / decrement
    Fixed& operator++();
    Fixed  operator++(int);
    Fixed& operator--();
    Fixed  operator--(int);

    // accessors
    int   getRawBits() const;
    void  setRawBits(int raw);
    float toFloat() const;
    int   toInt() const;
};

// stream insertion (free function)
std::ostream& operator<<(std::ostream& os, const Fixed& f);
```

C'est la forme canonique de la classe Fixed de CPP02.

---

## 8. Astuces et techniques

### 8.1 Ne t'emballe pas — surcharge seulement quand ça a du sens

`operator+` pour les matrices, les vecteurs, les nombres complexes — oui.
`operator+` pour dire « concaténer des logs » ou « ajouter un nœud enfant » — non. Utilise une méthode nommée (`addChild`, `appendLog`).

Le critère : un lecteur qui voit `a + b` saurait-il immédiatement ce que ça fait ? Sinon, donne-lui un nom.

### 8.2 Les opérateurs symétriques doivent commuter (quand les maths l'exigent)

Si `Vec(1) + Vec(2) == Vec(2) + Vec(1)`, ton `+` doit le refléter. Si un opérande qui n'est pas un Vec peut intervenir : fonctions libres, et éventuellement deux surcharges non membres :

```cpp
Vec operator*(float scalar, const Vec& v);
Vec operator*(const Vec& v, float scalar);
```

### 8.3 Ne surcharge pas `&&`, `||`, `,`

Les `&&` et `||` intégrés court-circuitent. Les versions **surchargées**, non — les deux arguments sont évalués. C'est surprenant et propice aux erreurs. Pareil pour `operator,` (l'opérateur virgule).

### 8.4 La « règle de zéro » — laisse le compilateur faire le travail

Si ta classe enveloppe des types qui implémentent déjà correctement les opérations (comme `std::string`), laisse le constructeur de copie / le `=` générés par le compilateur faire leur travail. N'écris pas de `=` dont tu n'as pas besoin.

### 8.5 Les opérateurs de flux renvoient toujours le flux

```cpp
std::ostream& operator<<(std::ostream& os, const T& t) {
    // ...
    return os;            // mandatory for chaining
}
```

Tout autre type de retour casse `cout << a << b << '\n';`.

### 8.6 L'opérateur d'appel de fonction est le plus souple

Un foncteur (`operator()`) peut transporter un état et être passé aux algorithmes. En C++11+, les lambdas les remplacent largement, mais en C++98 les foncteurs sont LA façon de faire du « code en tant que données » générique.

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `operator+ must take exactly N arguments` | Mauvaise arité (par ex. binaire écrit comme membre à 1 argument de trop) | Un binaire membre prend 1 paramètre explicite + `this` implicite ; un binaire libre en prend 2 |
| `no match for operator+` | Surcharge non visible / mauvais types | Vérifie le namespace, l'ADL, les signatures |
| `operator= must be a non-static member function` | Défini comme fonction libre | Déplace-le dans la classe |
| `recursive call to operator=` | `*this = other` écrit dans `operator=` | Copie membre par membre ; ne t'appelle jamais toi-même |
| Conversions silencieuses surprenantes | Opérateur de conversion non `explicit` | Rends les conversions explicites ou supprime-les |

---

## 10. Résumé visuel

```
                  ┌────────────────────────────────────────────┐
                  │   keyword: operator                         │
                  │                                              │
                  │   names a function that overloads a         │
                  │   built-in symbol. compile-time dispatch    │
                  │   via normal overload resolution.            │
                  └─────────────────────┬──────────────────────┘
                                        │
            ┌───────────────────────────┼───────────────────────────┐
            ▼                           ▼                           ▼
     member operator             free operator              conversion operator
     ───────────────             ─────────────              ──────────────────
     when LHS is your type       when LHS may not be        operator T() — converts
     and you need this access.   yours (streams, scalar     your type to T. fires
     mandatory for: =, [], (),   * vector, etc.) or you     implicitly in many
     ->, ->*                     prefer symmetry.           contexts; use sparingly.

   pattern:
     1. compound-assign (+=, -=) as members → mutate this
     2. binary symmetric (+, -) as free functions in terms of compound
     3. comparison: implement < and ==, derive the rest
     4. << / >> as free functions (often friends)
```

---

## 11. Entraînement

1. Pourquoi `operator=` doit-il être un membre non statique ? *(Symétrie/convention ; le standard l'exige. L'opérande de gauche est l'objet ; l'opérateur signifie conceptuellement « affecte-moi ».)*
2. Pourquoi la forme suffixe `operator++(int)` est-elle moins efficace que la forme préfixe `operator++()` ? *(Le suffixe renvoie l'ancienne valeur, il doit donc en sauvegarder une copie avant de modifier.)*
3. Pourquoi `&&`, `||` et `,` sont-ils rarement surchargés ? *(Les surcharger désactive la sémantique de court-circuit / de séquencement, ce qui est surprenant.)*
4. Pourquoi `operator<<` ne peut-il pas être membre de ta classe personnalisée ? *(Son opérande de gauche est `std::ostream`. Le `this` d'un opérateur membre serait le flux — et tu ne peux pas ajouter de fonctions membres à `std::ostream`.)*
