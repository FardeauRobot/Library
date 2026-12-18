# `const` — la promesse que tu fais au compilateur

> 🇬🇧 [English version](../../../en/cpp/lexique/CONST.md)

> **En bref.** `const` signifie *« je promets que ceci ne changera pas après l'initialisation »*. Le compilateur fait respecter la promesse ; l'éditeur de liens s'en sert pour placer les données en mémoire en lecture seule ; l'optimiseur s'en sert pour éviter des rechargements inutiles.

Voir aussi : [`BASICS.md`](../notions/fundamentals/BASICS.md#10.%20const%20%E2%80%94%20bien%20plus%20puissant%20qu'en%20C) · [`REFERENCE.md`](../notions/fundamentals/REFERENCE.md) · [`STATIC.md`](STATIC.md) · [`MUTABLE.md`](MUTABLE.md)

---

## 1. Le modèle mental

`const` est **un contrat**, pas une classe de stockage. Il dit : *« à travers ce nom, la valeur ne peut pas être modifiée »*.

Il s'applique à ce qui se trouve **immédiatement à sa gauche** — et s'il n'y a rien à sa gauche, à ce qui se trouve immédiatement à sa droite.

```cpp
const int   a = 1;   // const applies to 'int'         → "constant int"
int   const b = 1;   // identical: 'const' applies to 'int' on its left
const int  *p;       // pointer to const int           → can't change *p
int  *const q = &x;  // const pointer to int           → can't change q
const int *const r = &x; // const pointer to const int → neither can change
```

### Lis de droite à gauche

```
const int *const r;
       │     │
       │     └─ r itself is const
       └─────── what r points to is const
```

```
       int  ← what r points to  ← const ← * ← const ← r
       │                                          │
       └─ "r is a const pointer to a const int"
```

---

## 2. Les quatre endroits où vit `const`

```
   ┌───────────────────────────────────┐
   │ 1. const variable (file/local)    │   const int N = 10;
   ├───────────────────────────────────┤
   │ 2. const reference / pointee      │   void f(const std::string& s);
   ├───────────────────────────────────┤
   │ 3. const member function          │   int getX() const;
   ├───────────────────────────────────┤
   │ 4. const member variable          │   const int _id;
   └───────────────────────────────────┘
```

Chacun dit quelque chose de différent au compilateur. Intériorise-les.

---

## 3. Les variables `const` — où vivent-elles ?

```cpp
const int N = 10;     // file scope
int main() {
    const int M = 20; // local scope
}
```

| Où elle vit | Ce que fait généralement le compilateur |
|---|---|
| **`const` de portée fichier avec initialiseur littéral** | Placée dans une section en lecture seule du binaire (`.rodata`/`.rdata`). Peut même ne pas occuper d'adresse à l'exécution. |
| **`const` locale avec initialiseur littéral** | Souvent éliminée par l'optimisation — la valeur est propagée directement dans les instructions (pliage de constantes). |
| **`const` avec un initialiseur à l'exécution** (`const int n = rand();`) | Vit sur la pile comme toute locale. Le `const` n'est qu'une vérification à la compilation. |

```
Process memory layout (typical Linux/macOS)
┌──────────────────┐ high addr
│      stack       │  ← local 'const' lives here unless optimized away
├──────────────────┤
│       heap       │  ← 'new'-allocated objects
├──────────────────┤
│       BSS        │  ← uninitialized globals
├──────────────────┤
│      data        │  ← initialized globals (writable)
├──────────────────┤
│     rodata       │  ← string literals + 'const' globals
├──────────────────┤
│       text       │  ← machine code
└──────────────────┘ low  addr
```

Vérifie-le sous Linux :
```bash
$ objdump -t a.out | grep " N$"
0000000000002004 g     O .rodata    0000000000000004  N
                            ^^^^^^^^   N is in .rodata — read-only
```

Écrire dans une telle mémoire via un pointeur dont on a retiré le `const` avec `const_cast` est un **comportement indéfini**, et sur la plupart des systèmes ça provoque un SIGSEGV — l'OS marque les pages `.rodata` en lecture seule au niveau de la table des pages.

```
        page table entry              MMU
        ┌────────────────────────┐    
        │ phys addr | R | W | X  │  → if W=0 and the CPU writes,
        │   …       │ 1 │ 0 │ 0  │    you get SIGSEGV (signal 11)
        └────────────────────────┘
```

---

## 4. Paramètres et références `const` — le cheval de trait

C'est de loin l'usage le plus courant de `const` dans du vrai C++ :

```cpp
void print(const std::string& s);   // pass-by-const-reference
```

Ce que ça t'apporte :

- **Pas de copie.** Tu passes un alias — typiquement un pointeur que le compilateur cache — au lieu de dupliquer l'objet.
- **La fonction ne peut pas modifier tes données.** Le compilateur l'impose.
- **Ça se lie aux littéraux et aux temporaires.** Une référence non const ne peut pas se lier à `"hello"` ; une `const std::string&` le peut (après une seule conversion).

```cpp
void f(std::string& s);          // can't accept "hello"
void g(const std::string& s);    // can accept "hello", "x", x, std::string("y"), …
```

### Vue matérielle

```
caller                    callee
┌───────────────┐         ┌────────────────────┐
│ s = "long..." │ ◄─────  │ const std::string& │
│ (heap buffer) │  addr   │  s in callee       │
└───────────────┘         └────────────────────┘
   the heap-allocated buffer is shared. Only the
   address (8 bytes on x86_64) is passed in a register.
```

Compare avec le passage par valeur :

```
caller                    callee
┌───────────────┐         ┌────────────────────┐
│ s = "long..." │ ───┐    │ std::string s      │
│               │    └──► │  (full copy made)  │
└───────────────┘         └────────────────────┘
   a malloc + memcpy happens on every call.
```

**Règle empirique :** si le type est plus gros qu'un `void*` (8 octets) et que tu n'as pas besoin de le copier, passe un `const T&`.

---

## 5. Les fonctions membres `const` — le const à la fin

```cpp
class Circle {
    double _r;
public:
    double area() const { return 3.14159 * _r * _r; }   // const member fn
    void   setRadius(double r) { _r = r; }              // non-const
};
```

Ce que fait le `const` après la liste des paramètres :

- Promet que la fonction ne modifie pas l'état observable de l'objet.
- Donne à `this` le type `const Circle*` au lieu de `Circle*` dans la fonction.
- Est **obligatoire** pour appeler la fonction sur un `const Circle` (ou `const Circle&`, ou `const Circle*`).

```cpp
const Circle c(5.0);
c.area();         // OK
c.setRadius(3);   // ERROR — non-const member fn on const object
```

### Pourquoi la règle existe — la vtable n'y est pour rien

C'est purement une **vérification du système de types**. Rien ne change au niveau du code machine : les mêmes instructions s'exécutent pour les fonctions membres `const` et non const ; seul le compilateur refuse de compiler l'appel.

### Surcharge sur `const`

Tu peux avoir deux fonctions membres de même nom et mêmes paramètres qui ne diffèrent que par `const` :

```cpp
class Buffer {
    char _data[1024];
public:
    char&       operator[](std::size_t i) { return _data[i]; }   //mutable access
    
    const char& operator[](std::size_t i) const { return _data[i]; } //read-only};


Buffer       b;
const Buffer cb;

b[0] = 'x';        // calls non-const overload — OK
char c = cb[0];    // calls const overload — OK
cb[0] = 'x';       // ERROR — const overload returns const char&
```

### La réaction en chaîne de la const-correction

Si `getName()` est `const`, chaque fonction qu'elle appelle sur `*this` doit aussi être `const`. Un seul `const` manquant se propage dans toute ta classe. Ajoute `const` à un accesseur dès le début, pas à la fin.

---

## 6. Les variables membres `const`

```cpp
class Contact {
    const int _id;          // every Contact has its own _id, set once
public:
    Contact(int id) : _id(id) {}   // MUST use init list — assignment in body fails
};
```

Contraintes :
- **Doit être initialisée dans la liste d'initialisation.** Une affectation dans le corps du constructeur serait une écriture dans un `const`.
- **Pas d'affectation par copie par défaut.** L'`operator=` généré par le compilateur devrait écrire `_id`. Si tu as besoin de l'affectation, écris-la toi-même et soit ne mets pas à jour `_id`, soit reconsidère s'il doit vraiment être `const`.

```cpp
Contact a(1), b(2);
a = b;  // ERROR: copy assignment implicitly deleted because _id is const
```

C'est l'une des raisons les plus fréquentes de « la forme canonique compile chez tout le monde sauf chez moi » — un membre `const` égaré désactive silencieusement `operator=`.

---

## 7. Le tableau pointeur/référence

Mémorise-le. Il est la source de 80 % des confusions autour de `const`.

| Déclaration | Peut être réassigné ? | Peut modifier la cible ? |
|---|:-:|:-:|
| `int *p`              | oui | oui |
| `const int *p`        | oui | **non** |
| `int const *p`        | oui | **non** *(identique au précédent)* |
| `int *const p`        | **non** | oui |
| `const int *const p`  | **non** | **non** |
| `int &r`              | n/a *(une référence ne se réassigne jamais)* | oui |
| `const int &r`        | n/a | **non** |

Une référence est *implicitement* « liée de façon constante » — il n'existe pas de syntaxe `int &const r` car elle serait redondante. Seule la *cible* d'une référence peut être `const`.

---

## 8. Constantes vs `#define`

```cpp
#define MAX 100              // C-style — preprocessor textual replacement
const int MAX = 100;         // C++ — typed, scoped, debuggable
```

Pourquoi `const` l'emporte :
- **Il a un type.** `MAX` est un `int`, pas « ce à quoi 100 ressemble au site d'appel ».
- **Il a une portée.** Vivre dans un namespace ou une classe restreint sa visibilité.
- **Il a une adresse.** Tu peux prendre `&MAX` et le passer à une fonction (le compilateur le matérialisera si besoin).
- **Il survit au débogueur.** Les noms `#define` ont disparu quand gdb voit le binaire.

N'utilise `#define` que pour les gardes d'inclusion et la compilation conditionnelle, pas pour les constantes.

---

## 9. Astuces et techniques

### 9.1 Mets `const` sur tout ce que tu ne modifies pas

Vise le « const par défaut ». Le coût mental est faible ; la protection est réelle. Si tu as envie de retirer un `const`, demande-toi d'abord si tu ne devrais pas plutôt changer le flux de données.

### 9.2 La porte de sortie `const_cast` — presque jamais la réponse

```cpp
void legacy_api(char *s);           // takes char*, doesn't actually write

const char *msg = "hello";
legacy_api(const_cast<char *>(msg)); // compiles, but: writing into msg is UB
```

N'utilise `const_cast` que pour t'interfacer avec une vieille API qui *promet* de ne pas écrire mais prend un pointeur non const. Jamais pour « faire disparaître l'erreur ».

### 9.3 `mutable` — l'échappatoire légitime à `const`

Un membre déclaré `mutable` peut être modifié depuis une fonction membre `const`. Utilisé pour les caches, les mutex, l'initialisation paresseuse. Voir [`MUTABLE.md`](MUTABLE.md).

### 9.4 Renvoyer une valeur `const` ? Non.

```cpp
const std::string getName() const;   // the outer 'const' is useless in C++98
```

En C++98, ça bloque juste des appels comme `getName().clear()` — mais ça bloque aussi la sémantique de déplacement en C++11+. Laisse tomber. Rends la *fonction membre* `const`, pas la valeur de retour.

### 9.5 `const` ne veut PAS dire « constante de compilation »

```cpp
const int n = readFromFile();   // legal — n's value is computed at runtime
int arr[n];                     // ILLEGAL in C++98 — needs a constant expression
```

Pour des constantes de compilation en C++98, utilise `enum { N = 10 };` ou un entier `static const` initialisé dans le header. En C++11+, utilise `constexpr`.

### 9.6 Le `const` de premier niveau sur les paramètres est ignoré pour la signature

```cpp
void f(int x);
void f(const int x);    // SAME function. Linker sees one symbol.
```

Mais :

```cpp
void f(int *p);
void f(const int *p);   // DIFFERENT functions. Pointee const matters.
```

Le const de premier niveau sur un paramètre par valeur n'est qu'une indication pour l'implémenteur. Le const sur la cible pointée/référencée fait partie du type.

---

## 10. Erreurs de compilation courantes

| Erreur | Cause | Correction |
|---|---|---|
| `passing 'const X' as 'this' argument discards qualifiers` | Appel d'une fonction membre non const sur un objet const | Ajoute `const` à cette fonction membre |
| `assignment of read-only location` | Écriture dans `*p` alors que `p` est `const T*` | Retire le `const` ou arrête d'écrire |
| `uninitialized const member '_x'` | Membre `const` sans entrée dans la liste d'initialisation | Initialise dans `: _x(value)` |
| `binding reference of type 'X&' to 'const X' discards qualifiers` | Passage d'un objet `const` à un paramètre `T&` | Fais du paramètre un `const T&` |

---

## 11. Résumé visuel

```
                ┌────────────────────────────────────────┐
                │             const X                     │
                │   "this object cannot change"           │
                └─────────────────┬──────────────────────┘
                                  │
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
   const variable          const reference          const member fn
   (data in .rodata        (alias that won't        (this becomes
    or stack, can't be      mutate the target)        const T*; can be
    written through                                   called on const objects)
    that name)
                              │
                              ▼
                       const T&  →  pass-by-reference
                                    + no-copy
                                    + binds temporaries
```

---

## 12. Questions d'entraînement pour te tester

1. Pourquoi `int& r = 42;` échoue-t-il alors que `const int& r = 42;` marche ? *(réponse : une référence non const a besoin d'une vraie lvalue ; une référence const crée un temporaire caché dont la durée de vie est prolongée.)*
2. Deux fonctions membres peuvent-elles se surcharger uniquement sur `const` ? *(oui — c'est le schéma standard des accesseurs qui renvoient des vues modifiables/immuables.)*
3. Où vit, dans le binaire, un `const int N = 10;` de portée fichier ? *(typiquement en `.rodata` si on prend son adresse ; sinon inséré en ligne et jamais matérialisé.)*
4. Pourquoi peut-on déclarer `const int *p` sans l'initialiser, mais pas `const int& r` ? *(les pointeurs peuvent être nuls ; les références doivent se lier à un vrai objet.)*
