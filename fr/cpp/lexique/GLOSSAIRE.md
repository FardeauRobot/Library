# 📖 GLOSSAIRE — le vocabulaire du C++, décodé

> 🇬🇧 [English version](../../../en/cpp/lexique/GLOSSAIRE.md)

> Un dictionnaire guidé de chaque **concept** technique que tu croiseras dans les modules CPP de 42 — RAII, lvalue, vtable, copie profonde… Chaque entrée : une **définition en une ligne**, un **exemple net**, une **image mentale**, et un **lien** vers la fiche détaillée.
>
> Tu cherches un **mot-clé** du langage (`const`, `switch`, `virtual`…) ? C'est [`INDEX.md`](INDEX.md) — une page chacun, les 63 couverts.
> Lis cette page d'un bout à l'autre pour te construire une carte. Saute dans un lien dès qu'un terme devient flou.
>
> Les entrées gardent leur **terme anglais** en titre — c'est celui que tu croiseras dans les sujets, la doc et les messages du compilateur ; la définition, elle, est en français.

```
                ┌──────────────────────────────────────┐
                │              C++  =                  │
                │  C  +  Classes  +  Templates  +  STL │
                │  +  RAII   +  Exceptions   +  RTTI   │
                └──────────────────────────────────────┘
                          ▲       ▲       ▲
                          │       │       │
                       SAFETY   REUSE  ABSTRACTION
                       (no UB) (generic) (objects)
```

**La bibliothèque, en un coup d'œil :**

| Section | Ce qu'on y trouve |
|---|---|
| [`lexique/`](INDEX.md) | Tu es ici — les 63 mots-clés + ce glossaire de concepts |
| [`notions/`](../notions/INDEX.md) | Les concepts par thème : fondamentaux, POO, STL, E/S, outillage |
| [`projets/`](../projets/INDEX.md) | Les présentations des CPP00→CPP04 de 42 + webserv |

---

## 🗺️ Carte générale

```
                       ┌───────────────────────┐
                       │   YOUR SOURCE FILE    │
                       └──────────┬────────────┘
                                  │
           ┌──────────────────────┼──────────────────────┐
           │                      │                      │
       PREPROCESSOR           COMPILER                 LINKER
       #include / #define     .cpp → .o               .o → executable
                                  │
                ┌─────────────────┼─────────────────┐
                │                 │                 │
              TYPES            OBJECTS           TEMPLATES
              int, bool,       class, struct,    template<T>
              char, ...        vtable, ...       monomorphized
                │                 │                 │
                └─────► RAII ◄────┴────► STL ◄──────┘
                       (lifetime)    (reusable code)
```

---

## 🔤 Accès rapide alphabétique

| | |
|:---:|---|
| **A** | [Abstract class](#Abstract%20class) · [Abstraction](#Abstraction) · [Aggregate](#Aggregate) · [Allocator](#Allocator) · [API](#API) · [Argument](#Argument%20vs%20Parameter) · [Assignment op](#Assignment%20operator) · [Attribute](#Attribute) |
| **B** | [Base class](#Base%20class) · [Block](#Block) · [Bool](#Bool) · [Build](#Build) |
| **C** | [Cast](#Cast) · [Class](#Class) · [Composition](#Composition) · [Const](#Const) · [Const-correctness](#Const-correctness) · [Constructor](#Constructor) · [**Contract**](#Contract) · [Copy ctor](#Copy%20constructor) |
| **D** | [Dangling pointer](#Dangling%20pointer) · [Data member](#Attribute) · [Declaration](#Declaration%20vs%20Definition) · [Deep copy](#Deep%20vs%20Shallow%20copy) · [Definition](#Declaration%20vs%20Definition) · [Delete](#Delete) · [Destructor](#Destructor) · [Diamond problem](#Diamond%20problem) |
| **E** | [Encapsulation](#Encapsulation) · [Enum](#Enum) · [Exception](#Exception) · [Explicit](#Explicit) · [Expression](#Statement%20vs%20Expression) · [Extern](#Extern) |
| **F** | [Field](#Attribute) · [Forward declaration](#Forward%20declaration) · [Friend](#Friend) · [Functor](#Functor) |
| **G** | [Getters/Setters](#Getters%20and%20setters) |
| **H** | [Header](#Header%20file) · [Header guard](#Header%20guard) · [Heap](#Heap) |
| **I** | [Identifier](#Identifier) · [Implementation](#Interface) · [Inheritance](#Inheritance) · [Initialization](#Initialization%20vs%20Assignment) · [Initializer list](#Initializer%20list) · [Inline](#Inline) · [Instance](#Instance) · [Interface](#Interface) · [Iterator](#Iterator) |
| **L** | [Lifetime](#Lifetime) · [Linkage](#Linkage) · [Literal](#Literal) · [Lvalue](#Lvalue) |
| **M** | [Macro](#Preprocessor) · [Member function](#Method) · [Memory leak](#Memory%20leak) · [**Method**](#Method) · [Mutable](#Mutable) |
| **N** | [Name mangling](#Name%20mangling) · [Namespace](#Namespace) · [New](#New) |
| **O** | [Object](#Object) · [OCF](#Orthodox%20Canonical%20Form%20%28OCF%29) · [ODR](#One%20Definition%20Rule%20%28ODR%29) · [Operator overload](#Operator%20overloading) · [Overload](#Overload) · [Override](#Override) |
| **P** | [Parent class](#Subclass) · [POD](#Aggregate) · [Pointer](#Pointer) · [Polymorphism](#Polymorphism) · [Preprocessor](#Preprocessor) · [Private](#Access%20specifiers) · [Pure virtual](#Pure%20virtual) |
| **R** | [RAII](#RAII) · [Reference](#Reference) · [RTTI](#RTTI) · [Rvalue](#Lvalue) |
| **S** | [Scope](#Scope) · [Shallow copy](#Deep%20vs%20Shallow%20copy) · [Signature](#Signature) · [Sizeof](#Sizeof) · [Slicing](#Object%20slicing) · [Stack](#Stack) · [Statement](#Statement%20vs%20Expression) · [Static](#Static) · [STL](#STL) · [Stream](#Stream) · [String](#String) · [Struct](#Struct) · [Subclass](#Subclass) · [Superclass](#Subclass) |
| **T** | [Template](#Template) · [This](#This) · [Throw](#Throw) · [Translation unit](#Translation%20Unit) · [Try/catch](#Try%20and%20catch) · [Type](#Type) · [Typedef](#Typedef) · [Typeid](#Typeid) · [Typename](#Typename) |
| **U** | [Undefined behavior](#Undefined%20behavior%20%28UB%29) · [Using](#Using) |
| **V** | [Virtual](#Virtual) · [Void](#Void) · [Volatile](#Volatile) · [Vptr](#Vtable) · [Vtable](#Vtable) |

---

## 🌉 Synonymes — des ponts entre le vocabulaire courant et celui du C++

Tu entendras ces mots du quotidien chez les profs, dans les articles de blog et dans d'autres langages. Voici comment chacun s'appelle *vraiment* en C++.

| Tu dis peut-être… | Le C++ l'appelle… | En une ligne |
|---|---|---|
| **Méthode** (*method*) | Fonction membre (*member function*) | Une fonction qui appartient à une classe. Même chose. |
| **Champ** / **Attribut** / **Propriété** | Donnée membre / variable membre (*data member*) | Une variable qui vit dans un objet. |
| **Instance** | Objet | Un exemplaire vivant précis d'une classe. |
| **Sous-classe** / **Classe enfant** | Classe dérivée (*derived class*) | Celle qui hérite. |
| **Superclasse** / **Classe parente** | Classe de base (*base class*) | Celle dont on hérite. |
| **Interface** | Virtuelle pure / classe abstraite | Un type qui dit **quoi** mais pas **comment**. |
| **Implémentation** | Définition (d'une classe/fonction) | La partie **comment**. |
| **API** | Interface publique | L'ensemble des méthodes/types publics que tu exposes. |
| **Header** | Fichier de déclarations (`.hpp`) | Ce que les autres fichiers `#include`. |
| **Fichier cpp** | Unité de traduction (après préprocesseur) | Un `.cpp` + tout ce qu'il inclut. |
| **Build** | Préprocesseur + compilation + édition de liens | La chaîne qui va du `.cpp` → exécutable. |
| **Fonction de bibliothèque** | Fonction d'une bibliothèque / de la STL | Par ex. `std::sort` vient *de la STL*. |
| **Variable** | Objet (dans le jargon du standard) | Oui — même `int x;` est techniquement un « objet ». |
| **Transtypage** / **Conversion** | Cast | Les quatre variantes sont dans [`CASTS.md`](CASTS.md). |

> **Règle mentale :** quand un évaluateur 42 (ou un manuel) dit *méthode*, il parle de ce que le C++ appelle une **fonction membre**. Les deux sont interchangeables.

---

## 🧱 1. Fondations et syntaxe

> Les briques. Si elles sont bancales, rien d'autre ne tient.
> 📚 Pour approfondir : [`fundamentals/BASICS.md`](../notions/fundamentals/BASICS.md) · [`fundamentals/CONTRACTS.md`](../notions/fundamentals/CONTRACTS.md)

### Contract
Un **contrat** : une **promesse entre deux morceaux de code** — appelant↔appelé, classe↔utilisateur, toi↔compilateur. La plupart de la syntaxe C++ (`const`, `private`, `virtual`, `explicit`, `noexcept`…) est le langage pour écrire des contrats que le compilateur fait respecter. 📚 [`fundamentals/CONTRACTS.md`](../notions/fundamentals/CONTRACTS.md)

```cpp
int sum(const std::vector<int>& v);
//      ─────────────────────── 3 promises in one signature:
//                              don't copy · don't modify · return an int
```

```
   CALLER  ─── preconditions ─►  CALLEE
   CALLER  ◄── postconditions ── CALLEE
            break it ⇒ UB / compile error
```

### Type
Une étiquette qui dit au compilateur **(a) combien d'octets** réserver et **(b) quelles opérations** sont permises. Les types sont vérifiés à la compilation — c'est pourquoi le C++ attrape des erreurs que le C ne voit jamais.

```cpp
int    i = 42;       // 4 bytes,  arithmetic
double d = 3.14;     // 8 bytes,  floating ops
bool   b = true;     // 1 byte,   logical ops
```

### Object
Un **objet** : n'importe quelle zone mémoire dotée d'un type et d'une durée de vie. Pas seulement une « instance de classe » — `int x;` est aussi un objet.

```
┌──────────┐       memory:  [.... 42 ....]   ← 4 bytes
│  int x   │       lifetime: from `int x;` to `}`
└──────────┘
```

### Scope
La **portée** : la région du texte où un nom est visible. Trois variantes : **bloc** (`{}`), **classe**, **namespace**.

```cpp
int g = 1;           // namespace scope (global)
void f() {
    int x = 2;       // block scope — dies at `}`
    {
        int x = 3;   // shadows outer x
    }
}
```

### Argument vs Parameter
**Paramètre** = l'emplacement réservé dans la signature de la fonction. **Argument** = la valeur réelle au site d'appel.

```cpp
void greet(std::string name);   // `name` is the parameter
greet("Alice");                  // "Alice" is the argument
```

### Header file
Un fichier `.hpp` (ou `.h`) qui contient des **déclarations** que les autres fichiers `#include`. Son rôle est d'apprendre au compilateur ce qui existe, pas comment c'est implémenté.

```
       header (.hpp)              source (.cpp)
       ┌──────────────┐          ┌──────────────┐
       │ class Foo {  │          │ #include     │
       │   void bar();│  ←──┐    │ "Foo.hpp"    │
       │ };           │     └────┤              │
       └──────────────┘          │ void Foo::   │
                                 │ bar() {...}  │
                                 └──────────────┘
```
Les gardes d'inclusion (`#ifndef FOO_HPP`) empêchent les explosions d'inclusions multiples.

### Namespace
Une boîte logique pour les noms. Résout les collisions du type « deux bibliothèques ont chacune un `print` ». 📚 [`lexique/NAMESPACE.md`](NAMESPACE.md)

```cpp
namespace ft { int abs(int x) { return x < 0 ? -x : x; } }
ft::abs(-5);            // explicit
using ft::abs;          // bring one in
```

### Using
Trois rôles : importer un seul nom, importer tout un namespace, ou ré-exposer un membre de la base. 📚 [`lexique/USING.md`](USING.md)

### Typedef
Donne un alias à un type existant. Purement à la compilation — aucun nouveau type n'est créé. 📚 [`lexique/TYPEDEF.md`](TYPEDEF.md)

```cpp
typedef unsigned long size_t;   // size_t IS unsigned long
```

### Bool
Un vrai type booléen. `true == 1`, `false == 0`. Utilise `std::boolalpha` pour afficher des mots. 📚 [`lexique/BOOL.md`](BOOL.md)

```cpp
std::cout << std::boolalpha << (1 < 2);   // "true"
```

### Void
« Pas de valeur. » Trois usages : type de retour de fonction, pointeur générique (`void*`), liste de paramètres vide. 📚 [`lexique/VOID.md`](VOID.md)

### Enum
Des constantes entières nommées. Devient type-safe avec `enum class` (C++11). 📚 [`lexique/ENUM.md`](ENUM.md)

```cpp
enum Level { DEBUG, INFO, WARN, ERROR };  // 0,1,2,3
```

### Identifier
Un **identificateur** : tout nom que tu donnes à une variable, une fonction, un type, etc. Lettres/chiffres/underscore, pas de chiffre en tête, sensible à la casse.

### Block
Un **bloc** : une région `{ … }`. Définit une portée. Les variables nées dedans meurent à `}`.

### Statement vs Expression
**Expression** = produit une valeur (`a + b`, `f(x)`). **Instruction** (*statement*) = fait quelque chose (`int x = 1;`, `if (...) {}`). La plupart des expressions deviennent des instructions quand elles sont suivies d'un `;`.

```cpp
a + b;          // expression statement (value discarded)
int x = a + b;  // declaration statement
```

### Literal
Un **littéral** : une valeur tapée directement dans le source : `42`, `3.14`, `"hello"`, `'a'`, `true`. Les littéraux codés en dur éparpillés dans le code s'appellent des **nombres magiques** — nomme-les plutôt avec `const`.

```cpp
const int MAX_RETRIES = 3;   // ✅ named
for (int i = 0; i < 3; ++i)  // ⚠️ what's 3?
```

### Initialization vs Assignment
**Initialisation** = donner une valeur à un objet **à sa naissance**. **Affectation** = changer la valeur d'un objet **après** qu'il existe. Opérations différentes, opérateurs différents dans ta classe (constructeur de copie vs `operator=`).

```cpp
int x = 5;      // initialization
x = 10;         // assignment

Dog a("Rex");   // initialization (calls constructor)
Dog b = a;      // initialization (copy constructor — surprise!)
b = a;          // assignment (operator=)
```

### Lifetime
La **durée de vie** : la fenêtre pendant laquelle un objet existe en mémoire. Déterminée par l'endroit où tu le déclares :

| Stockage | Naît à | Meurt à |
|---|---|---|
| Automatique (pile) | la déclaration `{` | l'accolade `}` correspondante |
| Statique / global | début du programme | fin du programme |
| Dynamique (tas) | `new` | `delete` |
| Sous-objet membre | naissance de l'objet englobant | mort de l'objet englobant |

> RAII = « lier une ressource à une durée de vie pour que le nettoyage soit automatique ».

---

## 🔧 2. Modèle de compilation — ce que traverse ton code

> Avant que ton programme ne s'exécute, quatre outils l'ont déjà touché.
> 📚 Pour approfondir : [`tooling/MAKEFILE_CPP.md`](../notions/tooling/MAKEFILE_CPP.md) · [`tooling/LIBRARIES.md`](../notions/tooling/LIBRARIES.md)

```
   .cpp + .hpp ──► [PREPROCESSOR] ──► [COMPILER] ──► .o ──► [LINKER] ──► executable
                       ▲                  ▲                    ▲
                  expand #includes,    parse, type-check,    resolve names
                  expand macros        emit assembly         across .o files
```

### Build
**Build = préprocesseur → compilation → édition de liens.** Trois phases qu'on confond souvent :
1. **Préprocesseur** — substitution de texte (`#include`, `#define`, `#ifdef`).
2. **Compilation** — transforme chaque `.cpp` en fichier objet `.o` (code machine avec des références non résolues).
3. **Édition de liens** — assemble tous les `.o` (et les bibliothèques) en un seul exécutable.

### Preprocessor
Le **préprocesseur** : l'étape de substitution de texte qui tourne avant la compilation. Les **macros** (`#define`) sont ses remplacements de texte aveugles — elles ignorent les types et les portées. À utiliser avec parcimonie.

```cpp
#define MAX(a,b) ((a)>(b)?(a):(b))   // works… mostly
MAX(i++, j++);                        // 💥 i or j incremented twice
const int LIMIT = 100;                // ✅ prefer typed const
```

### Header guard
`#include "foo.hpp"` colle littéralement le contenu du fichier à cet endroit. Pour éviter de le coller deux fois (et de casser la règle de définition unique), chaque header reçoit une **garde d'inclusion** :

```cpp
#ifndef FOO_HPP
#define FOO_HPP
// declarations…
#endif
```

### Translation Unit
Une **unité de traduction** : un fichier `.cpp` **plus** chaque fichier qu'il `#include` transitivement, une fois le préprocesseur passé. Le compilateur traite une UT à la fois. L'éditeur de liens les assemble.

```
   foo.cpp  +  iostream  +  Foo.hpp  +  string  →  one big TU
                          ↓
                     compiler
                          ↓
                       foo.o
```

### Declaration vs Definition
La distinction la plus éclairante de tout le langage.

- **Déclaration** = « ce nom existe avec ce type ». N'alloue rien.
- **Définition** = « voici la chose ». Alloue / fournit le corps.

```cpp
extern int g;            // declaration — promise
int g = 42;              // definition — actual storage

void f();                // declaration — function exists
void f() { /* … */ }     // definition — function body

class Foo;               // forward declaration
class Foo { int x; };    // definition
```

Tu peux déclarer autant de fois que tu veux. Tu ne peux **définir qu'une seule fois** (par programme pour les objets/fonctions, par UT pour les types). C'est la…

### One Definition Rule (ODR)
La **règle de définition unique** : chaque entité doit avoir exactement **une définition** dans tout le programme. La violer = programme mal formé (erreurs d'édition de liens ou, pire, mauvaise compilation silencieuse). Les headers contiennent des *déclarations* ; les `.cpp` contiennent des *définitions*. `inline` et les templates sont spéciaux — ils peuvent vivre dans les headers parce que le compilateur traite leurs définitions comme compatibles avec l'ODR.

### Forward declaration
Une **déclaration anticipée** : une *déclaration sans le corps*, utilisée pour casser des dépendances circulaires ou éviter d'inclure un header lourd.

```cpp
class Window;                  // forward declaration
void render(Window* w);        // pointer/ref is enough — no body needed
```

### Signature
L'identité d'une fonction pour le compilateur : **nom + types des paramètres** (le type de retour ne compte pas, sauf pour les templates). Deux fonctions peuvent coexister si leurs signatures diffèrent — c'est la surcharge.

```cpp
int  f(int);          // signature: f(int)
int  f(double);       // different signature — OK to overload
double f(int);        // 💥 same signature, conflicting return — error
```

### Linkage
La **liaison** : « l'éditeur de liens peut-il voir ce nom depuis une autre unité de traduction ? »

| Liaison | Ce que ça veut dire | Exemples |
|---|---|---|
| **Externe** | Nom visible entre UT (par défaut pour les globales/fonctions) | `int g;` au niveau fichier |
| **Interne** | Nom visible seulement dans sa propre UT | `static int g;`, namespace anonyme |
| **Aucune** | Local — pas l'affaire de l'éditeur de liens | locales de bloc |

### Name mangling
La **décoration de noms** : le compilateur **encode** les signatures de fonctions en symboles uniques pour l'éditeur de liens, pour que la surcharge et les namespaces fonctionnent. Le C ne le fait pas — c'est ce que `extern "C"` désactive.

```cpp
int f(int)        // mangled symbol like  _Z1fi
int f(double)     // mangled symbol like  _Z1fd
extern "C" int f();   // raw symbol         f
```

```
   C++ source        →  mangled symbol      →  linker
   "ft::Vec::push"   →  "_ZN2ft3Vec4pushEi" →  unique
```

C'est aussi pourquoi mélanger différentes versions de compilateur peut tourner à l'enfer de l'édition de liens — elles peuvent décorer différemment.

---

## 🧠 3. Mémoire et durée de vie

> Où vivent tes octets. Si cette image est fausse → segfaults, fuites, comportement indéfini.
> 📚 Pour approfondir : [`fundamentals/MEMORY.md`](../notions/fundamentals/MEMORY.md)

### Stack
La **pile** : mémoire automatique, rapide, LIFO. Les variables nées sur la pile meurent à l'accolade fermante `}` — gratuitement.

```
   ┌─────────────────┐  ← high addresses
   │   main's frame  │
   ├─────────────────┤
   │   f()'s  frame  │
   ├─────────────────┤
   │   g()'s  frame  │  ← stack pointer
   ├ ─ ─ ─ ─ ─ ─ ─ ─ ┤
   │     (free)      │
   ├─────────────────┤
   │      heap       │
   └─────────────────┘  ← low addresses
```

### Heap
Le **tas** : mémoire dynamique que tu demandes et que tu dois rendre. Plus lente, mais flexible.

```cpp
int *p = new int(42);   // heap
delete p;               // give it back, or you leak
```

### New
Alloue **et** construit. Renvoie un pointeur typé. 📚 [`lexique/NEW.md`](NEW.md)

```cpp
T *p   = new T;          // single object
T *arr = new T[10];      // array
```

### Delete
Détruit **et** désalloue. La forme doit correspondre au `new`. 📚 [`lexique/DELETE.md`](DELETE.md)

```cpp
delete p;        // matches new
delete[] arr;    // matches new[]
```

```
   new T   ↔  delete       ✅
   new T[] ↔  delete[]     ✅
   new T   ↔  delete[]     💥 UB
   new T[] ↔  delete       💥 UB
```

### Pointer
Un **pointeur** : une variable qui contient une adresse. Peu coûteux, peut être nul, peut être réorienté. Style C.

```cpp
int  x = 5;
int *p = &x;    // p stores the address of x
*p = 10;        // x is now 10
```

### Reference
Une **référence** : un alias — un autre nom pour un objet existant. Jamais nulle, jamais réorientée. 📚 [`fundamentals/REFERENCE.md`](../notions/fundamentals/REFERENCE.md)

```cpp
int  x = 5;
int &r = x;     // r IS x
r = 10;         // x is now 10
```

```
        Pointer                 Reference
   ┌─────────────────┐    ┌─────────────────┐
   │  p ──► [ 42 ]   │    │  r ═══ [ 42 ]   │
   │  can be null    │    │  cannot be null │
   │  can re-aim     │    │  bound for life │
   └─────────────────┘    └─────────────────┘
```

### Memory leak
Une **fuite mémoire** : une allocation sur le tas jamais `delete`-ée. Les octets sont inaccessibles jusqu'à la fin du processus. Le RAII (plus bas) est le remède.

### Dangling pointer
Un **pointeur pendant** : un pointeur dont la cible a déjà été supprimée/détruite. Le lire = comportement indéfini.

```cpp
int *p = new int(7);
delete p;
*p = 42;        // 💥 dangling — p still holds the old address
```

### RAII
**Resource Acquisition Is Initialization** (l'acquisition d'une ressource est une initialisation). L'idiome C++ le plus important : lier toute ressource (mémoire, fichier, verrou, socket) à la durée de vie d'un objet. Le destructeur la libère automatiquement.

```cpp
{
    std::ifstream f("data.txt");  // open
    // use f
}                                  // f.close() called by destructor
```

### Lvalue
**lvalue** = a un nom et une adresse (tu peux la mettre à gauche de `=`). **rvalue** = un temporaire, sans adresse persistante.

```cpp
int x = 42;     // x is an lvalue, 42 is an rvalue
x = 10;         // ✅ assigning to lvalue
42 = x;         // ❌ can't assign to rvalue
```

### Sizeof
Nombre d'octets d'un type ou d'une expression, calculé à la compilation. 📚 [`lexique/SIZEOF.md`](SIZEOF.md)

```cpp
sizeof(int)   // 4 (typical)
sizeof(char)  // 1 (always)
```

### Undefined behavior (UB)
Le **comportement indéfini** : le compilateur a **le droit de faire n'importe quoi** quand ton code enfreint les règles : planter, marcher très bien, formater ton disque. Un UB n'est pas une erreur d'exécution — c'est une violation de contrat. Exemples : déréférencer un pointeur nul, lire de la mémoire non initialisée, dépassement d'entier signé.

---

## 🛡️ 4. Qualificateurs de type et stockage

> Des décorations sur un type qui changent les règles du jeu.

### Const
« Promesse : je ne modifierai pas ceci via ce nom. » 📚 [`lexique/CONST.md`](CONST.md)

```cpp
const int x = 42;       // x cannot be reassigned
int const *p;           // pointer to const int  (read right-to-left)
int *const p;           // const pointer to int
const int *const p;     // both
```

### Const-correctness
La **const-correction** : la discipline qui consiste à marquer `const` tout ce qui ne modifie rien. Ça documente l'intention **et** laisse le compilateur attraper des bugs.

```cpp
class Vec {
public:
    int  size() const;   // ← const member: doesn't modify *this
    void push(int);      // ← non-const: modifies *this
};
```

### Static
Trois rôles : 📚 [`lexique/STATIC.md`](STATIC.md)
1. Liaison **locale au fichier** (reprend le `static` du C)
2. Variable locale **persistante** (conservée entre les appels)
3. Membre **de classe** (une seule copie partagée par toutes les instances)

```cpp
class Counter {
    static int count;     // shared
};
int Counter::count = 0;   // must define out-of-class
```

### Mutable
La « trappe de secours » légitime face à `const`. Permet de modifier un membre précis depuis une méthode `const` (caches, mutex). 📚 [`lexique/MUTABLE.md`](MUTABLE.md)

### Volatile
« N'optimise pas les lectures/écritures de ceci. » Pour les E/S mappées en mémoire et les gestionnaires de signaux. **Pas** pour la synchronisation entre threads. 📚 [`lexique/VOLATILE.md`](VOLATILE.md)

### Explicit
Bloque les conversions sournoises via les constructeurs à un argument. 📚 [`lexique/EXPLICIT.md`](EXPLICIT.md)

```cpp
class S { public: S(int); };
S a = 5;        // ✅ implicit conversion (surprising)

class T { public: explicit T(int); };
T b = 5;        // ❌ refused
T b(5);         // ✅ direct init still fine
```

### Inline
Un indice donné au compilateur pour insérer l'appel en ligne **et** un assouplissement de la règle de définition unique pour les fonctions définies dans les headers. 📚 [`lexique/INLINE.md`](INLINE.md)

### Extern
« Défini ailleurs — fais l'édition de liens, n'alloue pas. » Plus `extern "C"` pour l'interopérabilité avec le C. 📚 [`lexique/EXTERN.md`](EXTERN.md)

```cpp
extern "C" int c_func(int);  // disable C++ name mangling
```

---

## 🧬 5. Orientation objet

> Regrouper **données + comportement** + faire respecter des **invariants**.
> 📚 Pour approfondir : [`oop/INHERITANCE.md`](../notions/oop/INHERITANCE.md) · [`oop/POLYMORPHISM.md`](../notions/oop/POLYMORPHISM.md) · [`oop/ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

### Class
Une **classe** : un type défini par l'utilisateur qui regroupe des membres (données) et des fonctions membres (comportement), privés par défaut. 📚 [`lexique/CLASS.md`](CLASS.md)

```cpp
class Dog {
    std::string name_;            // private data
public:
    Dog(std::string n);           // constructor
    void bark() const;            // behavior
};
```

### Struct
La même chose que `class` — sauf que les membres sont **publics par défaut**. Convention : `struct` pour les données simples, `class` pour les « vrais » objets avec des invariants. 📚 [`lexique/STRUCT.md`](STRUCT.md)

### Instance
Un exemplaire vivant précis d'une classe — aussi appelé **objet**. `Dog rex;` crée une instance de `Dog`. La classe est l'emporte-pièce ; l'instance est le biscuit.

```
        class Dog              instances
        ┌──────────┐          ┌──────┐ ┌──────┐ ┌──────┐
        │ blueprint│  ──────► │ rex  │ │ buddy│ │ luna │
        └──────────┘          └──────┘ └──────┘ └──────┘
```

### Method
Une **méthode**, aussi appelée **fonction membre** — même chose, deux noms. Une fonction qui appartient à une classe et reçoit un pointeur caché `this` vers l'objet courant. La plupart des langages disent « méthode » ; le standard C++ dit « fonction membre ». Utilise le terme que ton public préfère.

```cpp
class Dog {
public:
    void bark() const;   // a method (a.k.a. member function)
};
rex.bark();              // method call
```

### Attribute
Un **attribut**, aussi appelé **champ** ou **donnée membre** — trois noms pour la même chose : une variable qui vit dans un objet. Le C++ dit *data member* ; Java/UML disent *field* ; la littérature POO dit *attribut*. Même concept.

```cpp
class Dog {
    std::string name_;   // ← data member / field / attribute
    int         age_;    // ← also a data member
};
```

### Access specifiers
Les **spécificateurs d'accès** : contrôle de visibilité à la compilation. Aucun coût à l'exécution. 📚 [`lexique/PUBLIC_PRIVATE_PROTECTED.md`](PUBLIC_PRIVATE_PROTECTED.md)

| Spécificateur | Visible depuis… |
|---|---|
| `public` | partout |
| `protected` | la classe **et** ses classes dérivées |
| `private` | seulement la classe elle-même |

```
              ┌────────────────┐
              │  public:  ✅   │  ← outside world
              │  protected: ⚠   │  ← children only
              │  private: 🔒   │  ← same class only
              └────────────────┘
```

### Encapsulation
Cacher l'intérieur derrière une interface stable. Concrètement : données `private` + méthodes `public`. La classe devient responsable de faire respecter ses propres invariants.

### This
Le premier paramètre caché de chaque fonction membre non statique : un pointeur vers l'objet courant. 📚 [`lexique/THIS.md`](THIS.md)

```cpp
void Dog::rename(std::string n) {
    this->name_ = n;     // explicit
    name_ = n;           // implicit — same thing
}
```

### Constructor
Le **constructeur** : un membre spécial qui **initialise** un objet. Pas de type de retour. Même nom que la classe. S'exécute une fois, à la création de l'objet.

```cpp
Dog::Dog(std::string n) : name_(n) { }
                       // ↑ initializer list (preferred)
```

### Initializer list
La **liste d'initialisation** : la syntaxe `: x_(arg), y_(arg)` qui initialise les membres **avant** l'exécution du corps du constructeur. Obligatoire pour les membres `const` et les références.

```cpp
class A {
    const int id_;
    int      &ref_;
public:
    A(int i, int &r) : id_(i), ref_(r) { } // only way
};
```

### Destructor
Le **destructeur** : un membre spécial nommé `~ClassName()` qui s'exécute en fin de vie. Le point d'accroche du nettoyage pour le RAII.

```cpp
~Dog() { /* free resources, log, etc. */ }
```

### Copy constructor
Le **constructeur de copie** : construit un nouvel objet **à partir** d'un objet existant. Signature : `T(const T& other)`.

```cpp
Dog rex("Rex");
Dog clone(rex);          // ← copy ctor
Dog clone2 = rex;        // ← also copy ctor (not assignment!)
```

### Assignment operator
L'**opérateur d'affectation** : remplace le contenu d'un objet **déjà construit**. Signature : `T& operator=(const T& other)`.

```cpp
Dog a("A"), b("B");
a = b;                   // ← assignment, not copy ctor
```

### Deep vs Shallow copy
**Copie superficielle** (*shallow*) = copier les octets (par défaut). **Copie profonde** (*deep*) = cloner aussi les ressources possédées sur le tas.

```
   shallow copy of struct{int*p}:   deep copy:
   a → [ p* ]──┐                    a → [ p* ]──► [42]
   b → [ p* ]──┘                    b → [ p* ]──► [42]
        both alias the same int      separate ints
```

Si tu fais `delete` sur des pointeurs copiés superficiellement depuis deux destructeurs → **double libération**.

### Orthodox Canonical Form (OCF)
La **forme canonique orthodoxe**, la « règle des 4 » canonique à 42 : chaque classe gère son propre cycle de vie. 📚 [`oop/ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

```cpp
class T {
public:
    T();                         // 1. default constructor
    T(const T& other);           // 2. copy constructor
    T& operator=(const T& rhs);  // 3. copy assignment
    ~T();                        // 4. destructor
};
```

### Aggregate
Un **agrégat** : un type « plain old data » (aussi appelé **POD**) — organisé en mémoire comme une struct C. Trivialement copiable, compatible avec memcpy.

### Friend
Un laissez-passer ciblé : cette fonction/classe peut voir mes parties privées. À utiliser avec parcimonie. 📚 [`lexique/FRIEND.md`](FRIEND.md)

```cpp
class Box {
    int secret_;
    friend std::ostream& operator<<(std::ostream&, const Box&);
};
```

### Operator overloading
La **surcharge d'opérateurs** : définir ce que `+`, `<<`, `==`, etc. signifient pour ta classe. 📚 [`oop/OPERATOR_OVERLOADING.md`](../notions/oop/OPERATOR_OVERLOADING.md) · [`lexique/OPERATOR.md`](OPERATOR.md)

```cpp
Vec operator+(const Vec& a, const Vec& b);
std::cout << my_obj;     // calls operator<<(cout, my_obj)
```

### Getters and setters
Des **accesseurs et mutateurs** : méthodes publiques pour accéder de façon contrôlée à des données privées. 📚 [`oop/GETTERS_SETTERS.md`](../notions/oop/GETTERS_SETTERS.md)

```cpp
int  getAge() const   { return age_; }   // getter — const
void setAge(int a)    { age_ = a;    }   // setter
```

---

## 🌳 6. Héritage et polymorphisme

> Réutilisation + aiguillage. La relation « est-un ».
> 📚 Pour approfondir : [`oop/INHERITANCE.md`](../notions/oop/INHERITANCE.md) · [`oop/POLYMORPHISM.md`](../notions/oop/POLYMORPHISM.md)

### Inheritance
L'**héritage** : la classe B « **est une** » classe A — B réutilise l'interface et les données de A, puis ajoute/affine.

```cpp
class Animal {            class Dog : public Animal {
public:                   public:
    void breathe();           void bark();
};                        };

   ┌──────────┐
   │  Animal  │  ← base class
   └────┬─────┘
        │ public
   ┌────▼─────┐
   │   Dog    │  ← derived class (gets breathe() for free)
   └──────────┘
```

### Base class
La **classe de base** : celle dont on hérite. L'inverse est la **classe dérivée**, qui hérite. Synonymes : parent/enfant, super/sous.

### Subclass
**Sous-classe** et **superclasse** sont des noms courants du quotidien — identiques à **classe dérivée** / **classe de base**. Java et la plupart des manuels de POO disent *sous-classe / superclasse* ; la littérature C++ dit *dérivée / base*. Interchangeables.

```
        Animal      ←── superclass / base / parent
          │
          ▼
        Dog         ←── subclass / derived / child
```

### Overload
La **surcharge** : plusieurs fonctions avec le **même nom, des paramètres différents**. Résolue à la compilation.

```cpp
void log(int);
void log(const std::string&);
void log(double);
```

### Override
La **redéfinition** : une classe dérivée réimplémente une fonction **virtuelle** de la base. Résolue à l'exécution.

```cpp
class Animal { public: virtual void speak() const; };
class Dog : public Animal { public: void speak() const; };
                          // ↑ overrides Animal::speak
```

### Virtual
Active le polymorphisme à l'exécution via une recherche dans la vtable. 📚 [`lexique/VIRTUAL.md`](VIRTUAL.md)

```cpp
Animal *a = new Dog;
a->speak();   // calls Dog::speak — only because speak is virtual
```

### Vtable
L'implémentation de `virtual`. Chaque classe polymorphe reçoit une **vtable** (par classe). Chaque instance porte un **vptr** caché (par objet) qui pointe vers elle.

```
   Dog object                vtable for Dog
   ┌──────────┐              ┌──────────────────┐
   │  vptr   ─┼─────────────►│ &Dog::speak      │
   ├──────────┤              │ &Animal::breathe │
   │  data... │              └──────────────────┘
   └──────────┘
```

### Pure virtual
Une fonction **virtuelle pure** : une virtuelle sans implémentation : `= 0`. Force les classes dérivées à la redéfinir.

```cpp
class Shape {
public:
    virtual double area() const = 0;   // pure virtual
};
```

### Abstract class
Une **classe abstraite** : une classe avec au moins une virtuelle pure. **Ne peut pas être instanciée** directement — seulement héritée.

```cpp
Shape s;             // ❌ abstract
Shape *p = new Circle(...);   // ✅
```

### Polymorphism
Le **polymorphisme** : « même appel, comportement différent selon le type réel ». Le combo pointeur de base + virtual + redéfinition.

```cpp
std::vector<Animal*> zoo;
for (auto *a : zoo) a->speak();   // each one speaks its own way
```

### Object slicing
Le **découpage d'objet** : copier un objet dérivé **par valeur** dans une base — les morceaux dérivés sont tranchés.

```cpp
Dog d;
Animal a = d;     // 💥 only the Animal sub-object copied
a.speak();        // calls Animal::speak, NOT Dog::speak
```
Remède : passe/stocke des **références** ou des **pointeurs** vers la base.

### Diamond problem
Le **problème du diamant** : héritage multiple où deux parents partagent un grand-parent → ambiguïté.

```
        Animal
        /    \
     Dog    Cat
        \    /
       DogCat   ← which Animal does it have? virtual base solves it
```

---

## ⚙️ 7. Templates et généricité

> Du code qui écrit du code. Programmation paramétrée par les types.
> 📚 Pour approfondir : [`advanced/TEMPLATES.md`](../notions/advanced/TEMPLATES.md) · [`lexique/TEMPLATE.md`](TEMPLATE.md)

### Template
Un plan où un ou plusieurs types sont des paramètres. Le compilateur **instancie** une version concrète par type utilisé.

```cpp
template <typename T>
T max(T a, T b) { return a > b ? a : b; }

max(3, 7);          // T = int
max(3.0, 7.0);      // T = double — separate compiled function
```

### Typename
Deux rôles : 📚 [`lexique/TYPENAME.md`](TYPENAME.md)
1. Déclarer un paramètre de type de template (interchangeable avec `class`)
2. Lever l'ambiguïté d'un nom dépendant en indiquant que c'est un type

```cpp
template <typename T>
void f() {
    typename T::value_type x;   // tell compiler this is a TYPE
}
```

### Function template
Un **template de fonction** : un template qui produit une fonction — comme `max` ci-dessus.

### Class template
Un **template de classe** : un template qui produit une classe — comme `std::vector<T>`.

```cpp
template <typename T>
class Box { T value_; public: T get() const { return value_; } };

Box<int>    bi;
Box<std::string> bs;
```

### Specialization
Une **spécialisation** : une implémentation sur mesure d'un template pour un type précis.

```cpp
template <> class Box<bool> { /* bit-packed version */ };
```

### Monomorphization
La **monomorphisation** : le processus, géré par le compilateur, qui produit une fonction/classe concrète par instanciation de template. C'est pourquoi les templates vivent dans les headers.

---

## 🎭 8. Casts et RTTI

> Conversions de type, explicites et à l'exécution.
> 📚 Pour approfondir : [`CASTS.md`](CASTS.md)

### Cast
Une conversion de type explicite. Le C++ a quatre casts typés (contre le `(T)x` brutal du C) :

| Cast | But | Exemple |
|---|---|---|
| `static_cast<T>(x)` | Conversions raisonnables vérifiées à la compilation | `static_cast<int>(3.14)` |
| `const_cast<T>(x)` | Ajouter ou retirer `const`/`volatile` | `const_cast<char*>(s)` |
| `reinterpret_cast<T>(x)` | Réinterprétation au niveau des bits. Dernier recours. | `reinterpret_cast<int*>(buf)` |
| `dynamic_cast<T>(x)` | Downcast sûr dans une hiérarchie polymorphe. Renvoie null/lance en cas d'échec. | `dynamic_cast<Dog*>(animal_ptr)` |

### RTTI
**Run-Time Type Information** (information de type à l'exécution). Permet de demander le type réel d'un objet à l'exécution — implémenté via la vtable. Le coût n'existe que si tu l'utilises.

### Typeid
L'opérateur RTTI. Renvoie un `std::type_info` qui décrit le type réel. 📚 [`lexique/TYPEID.md`](TYPEID.md)

```cpp
Animal *a = new Dog;
std::cout << typeid(*a).name();   // "Dog" (mangled, but resolvable)
```

---

## 📦 9. Standard Template Library (STL)

> Des conteneurs + algorithmes tout faits et génériques.
> 📚 Pour approfondir : [`advanced/STL.md`](../notions/advanced/STL.md)

### STL
Une bibliothèque de **conteneurs**, d'**itérateurs** et d'**algorithmes** templatés — la boîte à outils que tu arrêtes de réinventer.

```
       ┌──────────┐    ┌─────────────┐    ┌──────────────┐
       │ Container│───►│  Iterator   │───►│  Algorithm   │
       │ vector   │    │ begin()/end │    │ find/sort/...│
       │ map list │    │             │    │              │
       └──────────┘    └─────────────┘    └──────────────┘
```

### Container
Un **conteneur** : un objet qui possède et organise une collection de valeurs. Les plus utilisés :

| Conteneur | Insertion (Big-O) | Recherche (Big-O) | Quand l'utiliser |
|---|---|---|---|
| `std::vector<T>` | O(1) en fin | O(n) | Par défaut. Tableau favorable au cache. |
| `std::list<T>` | O(1) n'importe où | O(n) | Beaucoup d'insertions au milieu. |
| `std::map<K,V>` | O(log n) | O(log n) | Clé→valeur triée. |
| `std::set<T>` | O(log n) | O(log n) | Clés uniques triées. |
| `std::deque<T>` | O(1) aux deux bouts | O(n) | Insertion aux deux extrémités. |
| `std::stack<T>` | O(1) | — | LIFO. |
| `std::queue<T>` | O(1) | — | FIFO. |

### Iterator
Un **itérateur** : un objet façon pointeur qui parcourt un conteneur. La colle entre conteneurs et algorithmes.

```cpp
std::vector<int> v = {1, 2, 3};
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it)
    std::cout << *it;
```

### Allocator
L'**allocateur** : la source de mémoire interchangeable des conteneurs STL. 99 % du temps tu l'ignores ; le `std::allocator` par défaut convient.

### String
`std::string` — un tampon de caractères géré sur le tas avec longueur, copie et concaténation automatiques. Le remède au `char*` fuyard du C. 📚 [`io-errors/STRING_FUNCTIONS.md`](../notions/io-errors/STRING_FUNCTIONS.md)

```cpp
std::string s = "hello";
s += " world";
std::cout << s.size();   // 11
```

---

## 🌊 10. Flux d'E/S

> Entrée et sortie bufferisées et typées.
> 📚 Pour approfondir : [`io-errors/FSTREAM_GUIDE.md`](../notions/io-errors/FSTREAM_GUIDE.md) · [`io-errors/OPEN.md`](../notions/io-errors/OPEN.md)

### Stream
Un **flux** : une abstraction au-dessus d'une suite d'octets. La vue de l'OS (fichier/pipe/terminal) enveloppée dans un tampon typé.

```
                ┌───────────────────────────────────┐
                │     std::cout    →   stdout       │
                │     std::cin     ←   stdin        │
                │     std::cerr    →   stderr (raw) │
                │     std::ifstream /  std::ofstream│
                │     std::stringstream             │
                └───────────────────────────────────┘
```

```cpp
int x;
std::cin >> x;                    // formatted input
std::cout << "got " << x << '\n'; // formatted output
```

### Stream state flags
Les **indicateurs d'état d'un flux** : `good`, `eof`, `fail`, `bad`. Traité comme un booléen : `if (cin >> x)` est l'idiome pour « la lecture a réussi ».

---

## 🚨 11. Erreurs et exceptions

> Quand ça tourne mal, échoue bruyamment, échoue proprement.
> 📚 Pour approfondir : [`io-errors/ERROR_MANAGEMENT.md`](../notions/io-errors/ERROR_MANAGEMENT.md) · [`lexique/TRY_CATCH_THROW.md`](TRY_CATCH_THROW.md)

### Exception
Un **saut non local** + un objet porteur — sert à signaler des erreurs que le code local ne sait pas gérer.

### Throw
Lève une exception. Le déroulement de la pile commence immédiatement.

```cpp
throw std::runtime_error("file missing");
```

### Try and catch
L'endroit où les exceptions sont attrapées et gérées. Les `catch` sont testés dans l'ordre — mets les types dérivés en premier.

```cpp
try {
    risky();
} catch (const std::out_of_range& e) {
    /* specific */
} catch (const std::exception& e) {
    /* generic fallback */
}
```

### Stack unwinding
Le **déroulement de la pile** : quand une exception vole, chaque objet local entre le `throw` et le `catch` voit son **destructeur appelé**, dans l'ordre inverse. Le RAII garantit le nettoyage même en pleine erreur.

```
        throw
          │
   ┌──────▼─────┐
   │  ~Lock()   │   ← destructors fire on the way out
   │  ~File()   │
   │  ~Buffer() │
   └──────┬─────┘
          ▼
        catch
```

### Exception safety levels
Les **niveaux de sûreté face aux exceptions** :

| Niveau | Garantie |
|---|---|
| **No-throw** | L'opération ne lance jamais. |
| **Forte** | Soit elle réussit, soit elle annule tout (aucun changement observable). |
| **De base** | Pas de fuite, pas d'UB, mais l'état peut avoir changé. |
| **Aucune** | À éviter. |

---

## 🧪 12. Idiomes à la sauce 42

> Les schémas que tu verras de CPP00 à CPP04.
> 📚 Pour approfondir : [`modules/WALKTHROUGH.md`](../../../en/cpp/projets/modules/WALKTHROUGH.md) (EN)

| Idiome | Où | Ce qu'il enseigne |
|---|---|---|
| **Megaphone** | [`modules/CPP00.md`](../projets/modules/CPP00.md) | Premier contact avec `std::string`, `std::cout` |
| **PhoneBook** | [`modules/CPP00.md`](../projets/modules/CPP00.md) | Classe à état privé + formatage iostream |
| **OCF / règle des 4** | [`modules/CPP01.md`](../projets/modules/CPP01.md) | Constructeur par défaut, de copie, op=, destructeur |
| **Virgule fixe** | [`modules/CPP02.md`](../projets/modules/CPP02.md) | Surcharge d'opérateurs, conversions |
| **Chaîne ClapTrap** | [`modules/CPP03.md`](../projets/modules/CPP03.md) | Héritage, puis base virtuelle (diamant) |
| **Hiérarchie Animal** | [`modules/CPP04.md`](../projets/modules/CPP04.md) | Polymorphisme, classes abstraites, copie profonde |

### Le réflexe des normes 42
- Tabulations uniquement. Les fichiers finissent en `.hpp` / `.cpp`.
- Une classe par paire de fichiers.
- Des gardes `#ifndef` sur chaque header.
- Pas de `using namespace std;` dans les headers — qualification complète (`std::cout`).
- `-Wall -Wextra -Werror -std=c++98`.

---

## 🛠️ 13. Outillage

| Sujet | Fichier |
|---|---|
| Makefiles pour le C++ | [`tooling/MAKEFILE_CPP.md`](../notions/tooling/MAKEFILE_CPP.md) |
| Bibliothèques statiques vs partagées | [`tooling/LIBRARIES.md`](../notions/tooling/LIBRARIES.md) |
| `<cmath>` | [`fundamentals/CMATH.md`](../notions/fundamentals/CMATH.md) |

---

## 🧭 14. Antisèche — quoi utiliser et quand

```
   ┌─────────────────────────────────────────────────────────────┐
   │ Need a container of unknown size?                           │
   │     → std::vector<T>                                        │
   │ Want type-safe input?                                       │
   │     → std::cin >> x;  if (cin.fail()) ...                   │
   │ Want automatic cleanup of a resource?                       │
   │     → wrap it in a class, free in destructor (RAII)         │
   │ Same operation on different types?                          │
   │     → template<typename T>                                  │
   │ Same call, different behavior per subtype?                  │
   │     → virtual + base pointer/reference                      │
   │ "Should this be a class or struct?"                         │
   │     → invariants? class. plain data? struct.                │
   │ "Should I use new?"                                         │
   │     → only if lifetime exceeds the current scope            │
   │ "Should I make this const?"                                 │
   │     → yes, until proven otherwise                           │
   └─────────────────────────────────────────────────────────────┘
```

---

## 🪜 15. Où aller ensuite

1. Tu débutes ? → [`fundamentals/BASICS.md`](../notions/fundamentals/BASICS.md)
2. Tu veux le modèle mental derrière tout ça ? → [`fundamentals/CONTRACTS.md`](../notions/fundamentals/CONTRACTS.md)
3. Tu te bats avec la mémoire ? → [`fundamentals/MEMORY.md`](../notions/fundamentals/MEMORY.md) + [`lexique/NEW.md`](NEW.md) / [`lexique/DELETE.md`](DELETE.md)
4. Tu construis ta première classe ? → [`oop/ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)
5. L'héritage ne passe pas ? → [`oop/INHERITANCE.md`](../notions/oop/INHERITANCE.md) → [`oop/POLYMORPHISM.md`](../notions/oop/POLYMORPHISM.md)
6. Les templates te semblent magiques ? → [`advanced/TEMPLATES.md`](../notions/advanced/TEMPLATES.md)
7. La STL t'est encore inconnue ? → [`advanced/STL.md`](../notions/advanced/STL.md)
8. Les exceptions explosent ? → [`io-errors/ERROR_MANAGEMENT.md`](../notions/io-errors/ERROR_MANAGEMENT.md)
9. Tous les mots-clés, un clic chacun → [`lexique/INDEX.md`](INDEX.md)

> **La règle empirique :** si un terme d'un sujet 42 te perturbe, trouve-le sur cette page → clique → 5 minutes plus tard tu le comprends. S'il n'y est pas, la page est incomplète — ajoute-le.

---

## 🧾 16. Notions que tu entendras dans la bouche des profs

Des définitions rapides pour le vocabulaire POO de haut niveau qui flotte autour du C++.

### Abstraction
Cacher le *comment* derrière un *quoi* clair. Une `std::string` est abstraite — peu t'importe comment les caractères sont stockés. Les mots-clés pour **construire** des abstractions : `class`, `private`, virtuelle pure, `template`.

### Composition
« **A-un** » au lieu de « **est-un** ». Une `Car` *a* un `Engine` (composition) ; une `SportsCar` *est* une `Car` (héritage).

```cpp
class Engine { /* … */ };
class Car {
    Engine engine_;        // composition: Car has-an Engine
};
class SportsCar : public Car { … };  // inheritance: SportsCar is-a Car
```

> Règle empirique : **préfère la composition**. N'hérite que quand le comportement doit être substituable.

### Interface
Le *quoi* — les méthodes publiques, le contrat. En C++, généralement exprimé par une classe abstraite avec des virtuelles pures. L'**implémentation** correspondante est le *comment* — la classe concrète avec les corps.

```cpp
class IShape {                          // interface
public:
    virtual double area() const = 0;
    virtual ~IShape() {}
};
class Circle : public IShape {          // implementation
    double r_;
public:
    double area() const { return 3.14 * r_ * r_; }
};
```

### API
« **Application Programming Interface** » (interface de programmation) — l'ensemble des types, fonctions et méthodes publics que ton code ou ta bibliothèque expose aux autres. En C++, « API » ≈ « la partie publique d'un header ».

### Functor
Un **foncteur**, aussi appelé **objet-fonction** : une classe avec `operator()` surchargé — pour pouvoir appeler ses instances comme des fonctions. La façon C++98 de faire circuler un comportement (les lambdas sont arrivées en C++11).

```cpp
struct Greater {
    bool operator()(int a, int b) const { return a > b; }
};
std::sort(v.begin(), v.end(), Greater());   // pass behavior
```

```
   regular function:    int  cmp(int a, int b);     ← state-less
   functor:             Greater g; g(3, 5);         ← can carry state in members
```
