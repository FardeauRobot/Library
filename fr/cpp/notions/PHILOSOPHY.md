# PHILOSOPHY.md

> 🇬🇧 [English version](../../../en/cpp/notions/PHILOSOPHY.md)

*« Rends-le correct, rends-le clair, rends-le concis, rends-le rapide. Dans cet ordre. »* — Wietse Venema

Un document boussole pour la piscine C++ de 42. Cinq piliers à intérioriser, plus l'état d'esprit qui transforme *« écrire du C++ »* en *« penser en C++ »*. Lis-le une fois maintenant, puis reviens-y quand chaque pilier apparaît dans tes modules.

---

## 🧭 La philosophie en une ligne

> **« Tu ne paies pas pour ce que tu n'utilises pas, et ce que tu utilises, tu ne pourrais pas l'écrire mieux à la main. »** — Bjarne Stroustrup

Chaque décision de conception du C++ découle de ça. Le langage refuse de cacher la machine, et refuse de te facturer des abstractions que tu n'as pas demandées. **Contrôle total, responsabilité totale.**

---

## 📑 En bref — les cinq piliers

| # | Pilier | Slogan | Première apparition |
|---|---|---|---|
| 1 | [Durée de vie des objets & RAII](#1.%20Durée%20de%20vie%20des%20objets%20%26%20RAII) | « Les ressources vivent et meurent avec les objets. » | Mod01 |
| 2 | [Sémantique de valeur & OCF](#2.%20Sémantique%20de%20valeur%20%26%20forme%20canonique%20orthodoxe) | « Qu'est-ce que ça veut dire, me copier ? » | Mod02 |
| 3 | [Const-correction](#3.%20Const-correction%20%26%20sûreté%20des%20types) | « Fais respecter tes contrats par le compilateur. » | Mod02 |
| 4 | [Polymorphisme statique + dynamique](#4.%20Polymorphisme%20%E2%80%94%20statique%20ET%20dynamique) | « Décide à la compilation quand tu peux ; à l'exécution quand tu dois. » | Mod03 / Mod07 |
| 5 | [Disposition mémoire & coût nul](#5.%20Disposition%20mémoire%20%26%20abstraction%20à%20coût%20nul) | « Sache en quoi ton code se compile. » | Mod02+ implicitement |

---

## 1. Durée de vie des objets & RAII

> *« En C++, un objet n'est pas que des données — c'est une chose qui existe entre deux moments précis : la construction et la destruction. »*

### L'idée

Chaque objet a une naissance (constructeur) et une mort (destructeur). Entre les deux, son destructeur *va* s'exécuter — c'est une garantie du langage. Des idiomes entiers du langage reposent là-dessus.

**RAII** = **R**esource **A**cquisition **I**s **I**nitialization (l'acquisition d'une ressource est une initialisation). Lie n'importe quelle ressource — mémoire, descripteur de fichier, mutex, socket, verrou — à la durée de vie d'un objet. Quand l'objet meurt (sortie de portée, exception lancée, retour de fonction), la ressource est libérée *automatiquement*.

### Pourquoi ça compte

En C, `fopen` t'oblige à te souvenir de `fclose` sur chaque chemin de code :

```c
FILE *f = fopen("data.txt", "r");
if (!f) return -1;
if (parse(f) < 0) {
    fclose(f);          // don't forget this one
    return -1;
}
if (validate(f) < 0) {
    fclose(f);          // …or this one
    return -1;
}
fclose(f);              // …or this one
return 0;
```

En C++, le destructeur gère tous les chemins :

```cpp
{
    std::ifstream f("data.txt");      // ← acquires file
    if (!f) return -1;
    parse(f);
    if (bad)
        throw std::runtime_error("nope");  // ← still cleans up
}                                     // ← f.~ifstream() closes the file. Always.
```

**Adieu à des catégories entières de bugs** : descripteurs de fichiers qui fuient, sockets pendantes, mutex jamais libérés, `delete` oubliés.

### Le même schéma, pour toute ressource

```cpp
class Buffer {
    char *_data;
    size_t _size;
public:
    Buffer(size_t n) : _data(new char[n]), _size(n) {}  // acquire
    ~Buffer() { delete[] _data; }                       // release — guaranteed
};
```

Un `Buffer` sur la pile ? Le tas est libéré à la sortie de portée. Comme membre d'une autre classe ? Libéré quand le parent meurt. Dans un `std::vector<Buffer>` ? Chacun libéré à la destruction du conteneur. **Le schéma se compose.**

### Où tu le rencontres

- **Mod01 ex02–06** : quand tu commences à écrire `Zombie`, tu apprends en réalité la différence entre des zombies alloués sur la pile (nettoyage automatique) et des zombies alloués sur le tas (ta responsabilité).
- **Mod02+** : chaque classe avec un `new` dans son constructeur a besoin d'un `delete` dans son destructeur. Le RAII dit *« c'est le travail du même objet »*.

📍 Voir : [`fundamentals/MEMORY.md`](fundamentals/MEMORY.md) · [`lexique/NEW.md`](../lexique/NEW.md) · [`lexique/DELETE.md`](../lexique/DELETE.md)

---

## 2. Sémantique de valeur & forme canonique orthodoxe

> *« Un objet C++ devrait se comporter comme un `int` — copiable, affectable, destructible, sans surprise. »*

### L'idée

C, Rust, Java, Python — chacun a une sémantique par défaut différente. Celle du C++, c'est la **sémantique de valeur** : quand tu affectes ou passes par valeur, tu obtiens une *copie*. Rapide (juste de la mémoire), locale (pas de surprise d'alias), explicite.

Mais pour que la sémantique de valeur marche pour *ta* classe, tu dois **quatre membres** au langage :

```cpp
class Fixed {
public:
    Fixed();                                  // 1. default ctor
    Fixed(const Fixed& other);                // 2. copy ctor
    Fixed& operator=(const Fixed& other);     // 3. copy-assignment
    ~Fixed();                                 // 4. destructor
};
```

C'est la **forme canonique orthodoxe** (OCF) — le terme de 42 pour ce que la communauté C++ appelle la **règle de trois**.

### La règle de trois (C++98)

> *Si tu écris **un** de [destructeur, constructeur de copie, affectation par copie], tu as presque certainement besoin des **trois**.*

Pourquoi ? Si ta classe gère une ressource (pointeur brut, fichier, etc.), la copie **générée par le compilateur** fera la mauvaise chose — elle copie le pointeur en surface, et maintenant deux objets croient le posséder :

```
Before copy:                   After shallow copy:
┌──────┐                      ┌──────┐    ┌──────┐
│ obj1 │──→ [heap data]       │ obj1 │─┐  │ obj2 │
└──────┘                      └──────┘ ├─→[heap data]
                                       │
                              obj2 ────┘
                              ↑
                              Now both will free the same memory → 💥
```

→ Double libération à la destruction. Plantage, comportement indéfini, crise de nerfs de valgrind.

### Le changement d'état d'esprit profond

Pour chaque classe, demande-toi : ***« Qu'est-ce que ça veut dire, me copier ? »***

- Pour un type valeur (`Fixed`, `Vector3D`) : « dupliquer les bits » — facile.
- Pour un type qui possède un pointeur (`Buffer` ci-dessus) : « copier le tampon en profondeur » — à écrire.
- Pour un type « on ne doit jamais me copier » (`std::ifstream`, enveloppe de mutex) : « faire de la copie une erreur de compilation » — en C++98, déclare-les `private` sans corps.

Tu **décides** — mais tu dois décider. Le langage ne choisira pas pour toi.

### Le schéma canonique

```cpp
Fixed::Fixed(const Fixed& other) : _value(other._value) {
    std::cout << "Copy constructor called" << std::endl;
}

Fixed& Fixed::operator=(const Fixed& other) {
    std::cout << "Assignment operator called" << std::endl;
    if (this != &other)             // self-assignment guard
        _value = other._value;
    return *this;                   // return *this for chaining
}
```

Trois détails qui piègent les gens :
1. **Le constructeur de copie prend `const T&`** — pas `T` (récursion infinie !) et pas `T&` (ne peut pas se lier aux temporaires).
2. **`operator=` renvoie `T&`** — pour que `a = b = c` marche.
3. **Test d'auto-affectation** — `a = a` doit être sans effet, pas une destruction.

### Où tu le rencontres

- **Mod02** : littéralement tout le module enseigne l'OCF via `Fixed`.
- **Mod03** : chaque classe dérivée a besoin de sa propre OCF (ou d'utiliser explicitement celle de la base).
- **Mod04** : le destructeur virtuel entre dans l'OCF.
- **Mod05–08** : elle est juste toujours là.

📍 Voir : [`oop/ORTHODOX_CANONICAL_FORM.md`](oop/ORTHODOX_CANONICAL_FORM.md) · [`oop/OPERATOR_OVERLOADING.md`](oop/OPERATOR_OVERLOADING.md)

---

## 3. Const-correction & sûreté des types

> *« Exprime ce que tu veux dire dans le type. Fais du compilateur ton ingénieur qualité. »*

### L'idée

Le système de types du C++ est son outil le plus sous-estimé. La plupart des débutants traitent les types comme des *contraintes à satisfaire*. Les experts les traitent comme des *contrats dont ils tirent parti*.

```cpp
int          getValue() const;             // doesn't modify *this
const int&   getValue() const;             // returns read-only ref (no copy)
void         setValue(int v);              // takes by value (cheap for ints)
void         setName(const std::string&);  // const-ref: no copy, no mutation
```

Chaque `const` est une **promesse** — à l'appelant, au lecteur, au toi du futur. Le compilateur la fait respecter. Tu essaies de modifier un membre dans une méthode `const` ? La compilation échoue. Tu essaies de passer un objet `const` à un setter non `const` ? La compilation échoue. Ce n'est pas agaçant — c'est *le langage qui te sauve d'un bug*.

### L'idée plus profonde : rendre les états illégaux impossibles à représenter

Si une fonction ne doit jamais modifier son argument → prends-le en `const`.
Si une méthode ne doit jamais modifier l'objet → marque-la `const`.
Si une variable ne doit jamais changer → déclare-la `const`.
Si une fonction ne doit jamais lancer d'exception → utilise `throw()` (spécification C++98).

Chacun ferme une porte par laquelle des bugs pourraient entrer.

### Histoire de deux interfaces

```cpp
// Bad — every caller has to read the source to know what's safe
class Account {
    int balance;
    std::string owner;
public:
    int          getBalance();
    std::string  getOwner();
    void         deposit(int amount);
};

// Good — the signatures alone document behavior
class Account {
    int _balance;
    std::string _owner;
public:
    int                  getBalance() const;       // const → "I won't change"
    const std::string&   getOwner() const;         // const-ref → "no copy, read-only"
    void                 deposit(int amount);      // non-const → "I will change"
};
```

En lisant la seconde, un appelant sait immédiatement ce qu'il peut appeler sans risque sur un `const Account&`. Pas besoin de plonger dans les sources.

### L'antisèche de `const`

```cpp
const int x;            // x is an int that cannot be modified
int *p;                 // p is a pointer to int (both mutable)
const int *p;           // p points to a const int (data immutable, p mutable)
int * const p;          // p is a const pointer to int (p immutable, data mutable)
const int * const p;    // both immutable
const std::string& s;   // reference to const string — *the* parameter idiom
```

**Lis de droite à gauche** : `const int * const p` → « p est un pointeur const vers un int const ».

### Le changement d'état d'esprit

Avant d'écrire le corps d'une fonction, écris sa **signature comme un contrat complet**. Puis implémente.

### Où tu le rencontres

- **Mod00** : dès ta première méthode, tu te demanderas *« est-ce qu'elle doit être const ? »*. La réponse est *presque toujours oui*.
- **Mod02** : `getRawBits() const` et `setRawBits(int)` — le contraste canonique.
- **Mod04+** : la const-correction dans les arbres d'héritage devient subtile. Tiens bon.

📍 Voir : [`lexique/CONST.md`](../lexique/CONST.md)

---

## 4. Polymorphisme — statique ET dynamique

> *« Il y a deux façons d'écrire du code qui marche pour de nombreux types : choisir à la compilation (templates), ou choisir à l'exécution (virtual). Les deux sont des citoyens de première classe en C++. »*

### L'idée

La plupart des langages te donnent un seul polymorphisme. Le C++ te donne **les deux**, volontairement, parce qu'ils ont des coûts différents :

| | **Statique (templates)** | **Dynamique (virtual)** |
|---|---|---|
| Type choisi | À la compilation | À l'exécution |
| Coût par appel | **Zéro** (souvent inliné) | Une indirection (consultation de la vtable) |
| Taille du binaire | Plus gros (une copie par type) | Plus petit |
| À utiliser quand | Le type est connu à la compilation, perf max | Collections hétérogènes, plugins |
| Module | Mod07 | Mod03–04 |

### Statique — les templates

```cpp
template <typename T>
T max(T a, T b) {
    return a > b ? a : b;
}

int main() {
    max<int>(3, 7);          // generates max<int>
    max<double>(1.5, 2.0);   // generates max<double>
    max<std::string>("a", "b"); // generates max<std::string>
}
```

Le compilateur **fabrique une version spécialisée** pour chaque type utilisé. Chaque site d'appel saute vers du code machine spécifique, sans surcoût à l'exécution.

### Dynamique — les fonctions virtuelles

```cpp
class Animal {
public:
    virtual void speak() const = 0;       // pure virtual → abstract
    virtual ~Animal() {}                  // virtual dtor → mandatory!
};

class Dog : public Animal {
public:
    void speak() const { std::cout << "Woof!\n"; }
};

class Cat : public Animal {
public:
    void speak() const { std::cout << "Meow!\n"; }
};

Animal *zoo[] = { new Dog(), new Cat(), new Dog() };
for (int i = 0; i < 3; ++i)
    zoo[i]->speak();      // dispatched at runtime via vtable
```

Chaque objet polymorphe porte un **vptr** caché qui pointe vers la **vtable** de sa classe — un tableau de pointeurs de fonction. Appeler `zoo[i]->speak()` devient *« consulte l'emplacement N de la vtable de cet objet »* — une indirection, puis un appel normal.

### Image mémoire (héritage simple)

```
new Dog():                              Dog::vtable (.rodata):
┌─────────────────────┐                 ┌───────────────────────┐
│ vptr                │────────────────►│ &Dog::speak           │
├─────────────────────┤                 │ &Dog::~Dog            │
│ Dog members…        │                 └───────────────────────┘
└─────────────────────┘
```

### Le piège qui définit le Mod04 : le destructeur virtuel

```cpp
class Base { ~Base() {} };                    // BAD: non-virtual dtor
class Derived : public Base { /* owns heap */ };

Base *p = new Derived();
delete p;     // ← only Base::~Base runs. Derived::~Derived skipped. LEAK.
```

Rends `~Base` virtuel — et maintenant `delete p` cherche le destructeur dans la vtable, trouve `~Derived`, l'exécute (qui enchaîne ensuite vers `~Base`). **Rends toujours les destructeurs virtuels dans toute classe destinée à servir de base.**

### La philosophie : ne paie pas un dispatch dont tu n'as pas besoin

Si tu connais le type à la compilation → template, coût nul.
Si tu dois vraiment choisir à l'exécution (liste hétérogène, système de plugins) → virtual, une indirection.
Si tu dégaines `virtual` par réflexe parce que « POO » → tu paies pour rien.

### Le changement d'état d'esprit

Demande-toi *« quand est-ce que je connais vraiment le type ? »*
- À la compilation → template.
- À l'exécution → virtual.

### Où tu le rencontres

- **Mod03** : héritage, chaînes constructeur/destructeur, le problème du diamant.
- **Mod04** : virtual, abstrait, interfaces — le cœur du dispatch dynamique.
- **Mod07** : templates de fonctions et de classes.
- **Mod08–09** : la STL, c'est des templates *jusqu'au bout*.

📍 Voir : [`oop/POLYMORPHISM.md`](oop/POLYMORPHISM.md) · [`advanced/TEMPLATES.md`](advanced/TEMPLATES.md) · [`lexique/VIRTUAL.md`](../lexique/VIRTUAL.md) · [`lexique/TEMPLATE.md`](../lexique/TEMPLATE.md)

---

## 5. Disposition mémoire & abstraction à coût nul

> *« Sache en quoi ton code se compile. Lignes de cache, indirections, copies — tout ça est réel. »*

### L'idée

C'est le pilier qui sépare les programmeurs C++ des *bons* programmeurs C++. Le C++ expose la machine. Une fois que tu comprends :

- **Pile vs tas** — la pile est rapide (on avance un pointeur, nettoyage automatique) ; le tas est flexible mais lent (danse de l'allocateur, nettoyage manuel).
- **Chasse aux pointeurs** — chaque `->` est un défaut de cache potentiel.
- **Taille des objets** — les fonctions virtuelles coûtent 8 octets (`vptr`) ; les références coûtent un pointeur ; le padding peut doubler une struct.
- **Passage par valeur vs par référence const** — copier une `std::string` alloue ; copier un `int` est gratuit.
- **Inlining** — les petites fonctions définies dans les headers peuvent s'inliner jusqu'à disparaître ; la même fonction dans un `.cpp` ne peut pas traverser les frontières d'unités de traduction.

…tu commences à écrire du code qui *a l'air* de haut niveau mais se compile en assembleur épuré. **C'est la promesse du coût nul.**

### L'affirmation célèbre

Ces trois implémentations se compilent en **code machine identique** avec `-O2` :

```cpp
int  add_function(int a, int b)      { return a + b; }
inline int add_inlined(int a, int b) { return a + b; }
template <typename T> T add_tpl(T a, T b) { return a + b; }
```

Tu ne paies pas l'abstraction. Le compilateur voit à travers.

### Les tailles à intérioriser (Apple Silicon, 64 bits)

```cpp
sizeof(char)          == 1
sizeof(int)           == 4
sizeof(long)          == 8
sizeof(double)        == 8
sizeof(void*)         == 8
sizeof(std::string)   == 24      // small-buffer-optimized
sizeof(Empty)         == 1       // empty class still has identity
sizeof(WithVirtual)   == 8       // a vptr appears the moment you add `virtual`
```

Chaque `virtual` que tu ajoutes à une classe coûte un pointeur par objet. Peu importe le nombre de méthodes virtuelles — le coût est un vptr (une vtable par classe, partagée par toutes les instances).

### La vraie leçon : l'intuition pile-vs-tas

```cpp
void fast() {
    Fixed f;                   // stack: 1 instruction (sub rsp, 16)
    use(f);
}                              // 1 instruction to release (add rsp, 16)

void slow() {
    Fixed *f = new Fixed();    // heap: malloc → search free list → maybe sbrk → maybe lock
    use(*f);
    delete f;                  // heap: free → coalesce → maybe split
}
```

Les deux sont corrects. Le premier est **littéralement des centaines de fois plus rapide** quand il est appelé dans une boucle. *Utilise le tas quand tu le dois* (durée de vie plus longue que la fonction, taille inconnue à la compilation, polymorphisme), pas parce que ça fait « plus dynamique ».

### Des outils pour développer l'intuition

- `sizeof(T)` affiché dans `main()` — vérification rapide
- `c++ -S file.cpp -o -` → voir l'assembleur du code non optimisé
- `c++ -O2 -S file.cpp -o -` → voir ce que l'optimiseur en a fait
- [godbolt.org](https://godbolt.org) → assembleur à côté du source, en ligne
- `valgrind` → attrape les utilisations après libération, les fuites, les lectures non initialisées
- `valgrind --tool=cachegrind` → profileur de défauts de cache (pour quand la perf compte)

**Essaie ça une fois pendant la piscine** : prends ton `Fixed` du Mod02, compile avec `c++ -O2 -S Fixed.cpp -o -`, et regarde la sortie pour `Fixed::operator+`. Tu ne verras plus jamais le C++ de la même façon.

### Le changement d'état d'esprit

N'optimise pas prématurément — mais **comprends ce que coûtent tes abstractions**. Puis choisis des abstractions qui ne coûtent rien.

### Où tu le rencontres

- **Implicitement partout**, mais avec des moments explicites :
  - **Mod02 ex02** : `Fixed::operator+` — copies vs références
  - **Mod04** : `sizeof` d'une classe avec des virtuelles
  - **Mod07** : coût d'instanciation des templates (taille du binaire)
  - **Mod08** : disposition des conteneurs STL (`vector` est contigu, `list` est une chasse aux pointeurs)

📍 Voir : [`fundamentals/MEMORY.md`](fundamentals/MEMORY.md) · [`lexique/SIZEOF.md`](../lexique/SIZEOF.md) · [`lexique/INLINE.md`](../lexique/INLINE.md)

---

## 🧠 L'état d'esprit

Les cinq piliers sont *ce qu'il faut* apprendre. Tout aussi important : *comment* penser en codant.

### a) La durée de vie d'abord, le comportement ensuite
Avant *« que fait cette classe ? »*, demande-toi *« combien de temps vit-elle, qui la possède, comment meurt-elle ? »*. La plupart des bugs C++ sont des bugs de durée de vie déguisés.

### b) Sceptique envers la magie
Rien n'arrive automatiquement. Si un constructeur s'est exécuté, *c'est le langage qui l'a appelé*. Si de la mémoire a été libérée, *un destructeur ou un `delete` l'a fait*. Remonte la piste. Le compilateur est déterministe.

### c) Le compilateur comme collaborateur
`-Wall -Wextra -Werror` n'est pas négociable. Un avertissement, c'est le compilateur qui t'offre de l'aide gratuite. Les flags stricts de 42 existent pour une raison — ils attrapent des bugs que le langage seul n'attrape pas.

### d) Cppreference, pas Stack Overflow
[en.cppreference.com](https://en.cppreference.com) est le visage lisible de la norme. Quand tu te demandes *« que renvoie `std::string::find` quand rien n'est trouvé ? »* — va là-bas. SO est souvent dépassé, souvent faux, souvent en C++11+.

### e) Lis ton propre assembleur, au moins une fois
Compile `c++ -O2 -S yourfile.cpp -o -`. Pas besoin de le comprendre en profondeur, mais voir ta boucle `for` devenir 3 instructions pendant qu'un appel virtuel devient un `jmp *(rdi)` construit une intuition qu'aucune lecture ne remplace.

### f) Patient avec toi-même, impitoyable avec le code
Le C++ est difficile. Le Mod02 va te frustrer. Le Mod04 va te faire dessiner des schémas. L'état dans lequel être : *je m'attends à être perdu, je m'attends à des bugs, je creuserai jusqu'à comprendre.* Pas *« pourquoi c'est si dur, le langage est cassé »*. Le langage n'est pas cassé — c'est un outil précis aux bords tranchants.

### g) Construis petit, construis souvent, valgrind toujours
1. Écris 20 lignes.
2. `make && ./prog`.
3. `valgrind --leak-check=full ./prog`.
4. Corrige ce qu'il faut, puis continue.

N'écris jamais 200 lignes en espérant. Le C++ punit ça.

---

## 🗺️ Carte des modules — où apparaît chaque pilier

```
Mod00 ─── Pillar 3 (const) introduced via member functions
       └── Pillar 1 (lifetime) implicit — stack-only objects

Mod01 ─── Pillar 1 (RAII) becomes explicit — Zombie on stack vs heap
       └── Pillar 5 (memory) — first taste of new/delete cost

Mod02 ─── Pillar 2 (OCF) — the entire module
       ├── Pillar 3 (const) deepens — getRawBits() const
       └── Pillar 5 (sizeof, layout) — Fixed must be small

Mod03 ─── Pillar 4 (dynamic polymorphism, base part) — virtual + inheritance
       └── Pillar 1 (lifetime) — ctor/dtor chains

Mod04 ─── Pillar 4 (full polymorphism) — abstract, interface, virtual dtor
       └── Pillar 5 (vtable cost) — sizeof now includes vptr

Mod05 ─── Pillar 1 + 3 — exceptions interact with destructors
       └── try/catch, exception safety

Mod06 ─── Pillar 3 — casts express type intent (static/dynamic/const/reinterpret)

Mod07 ─── Pillar 4 (static polymorphism) — templates
       └── Pillar 5 — template bloat is real, learn to manage it

Mod08–09 ─ Pillar 4 + 5 — STL is the synthesis of everything
```

Quand tu commences un nouveau module, reviens ici, relis le pilier correspondant, puis ouvre le sujet. Le cadre d'abord, les détails ensuite.

---

## 📚 Comment utiliser ce document

- **Maintenant (début de piscine)** : survole le résumé. Lis attentivement les piliers 1, 2, 3. Survole le 4 et le 5.
- **Avant chaque nouveau module** : relis le pilier correspondant d'après la carte des modules.
- **Quand tu bloques** : cherche dans ce document le mot-clé sur lequel tu bloques. Le principe derrière est ici.
- **En fin de piscine** : relis tout. La moitié de ce qui paraissait abstrait le premier jour te paraîtra évidente.

---

## 🌌 Pensée finale

> Le C++ ne récompense pas l'astuce. Il récompense la **compréhension**.
>
> Le programmeur C++ chevronné n'est pas celui qui connaît des astuces — c'est celui qui peut répondre sans hésiter à *« que se passe-t-il, en mémoire, quand cette ligne s'exécute ? »*.
>
> Les cinq piliers sont la façon de construire cette compréhension. Tout le reste — STL, exceptions, pointeurs intelligents, sémantique de déplacement — n'est qu'*un de ces piliers sous un autre costume*.

Maîtrise-les. Fais confiance au processus. Le langage se révélera.

🔥 *Pèlerin, continue ta route.*
