# Les références en C++ — guide complet

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/REFERENCE.md)

> **Zoom sur les mots-clés :** [`CONST`](../../lexique/CONST.md) · [`THIS`](../../lexique/THIS.md)

## 1. Qu'est-ce qu'une référence ?

Une **référence** est un *alias* d'une variable existante. Une fois liées, la référence et l'originale désignent le même emplacement mémoire — c'est littéralement le même objet sous deux noms différents.

```cpp
int x = 42;
int &r = x;   // r is now another name for x

r = 100;
std::cout << x;  // prints 100
std::cout << &x << " == " << &r;  // same address
```

Syntaxe : le `&` se place **après le type** dans une déclaration. Il signifie « référence vers ».

---

## 2. Références vs pointeurs (quand on vient du C)

En C, indirection = pointeurs. Le C++ ajoute les références comme alternative plus sûre et plus propre dans la plupart des cas.

| Caractéristique | Pointeur (`int *p`) | Référence (`int &r`) |
|---|---|---|
| Peut être nul | Oui (`NULL` / `nullptr`) | **Non** — doit être liée à la création |
| Doit être initialisé | Non | **Oui** |
| Peut être réassigné à un autre objet | Oui (`p = &y;`) | **Non** — liée à vie |
| Syntaxe pour accéder à la valeur | `*p` | `r` (direct) |
| Syntaxe pour obtenir l'adresse | `p` | `&r` |
| Peut en faire un tableau | Oui | **Non** (`int &arr[10];` illégal) |
| Peut être `const` | Oui (`int *const p`) | Implicitement — une référence est toujours « liée en const » |
| Coût mémoire | Prend de la place (8 octets en 64 bits) | Généralement optimisée par le compilateur |

### Modèle mental
- Pointeur = « une variable qui contient une adresse »
- Référence = « un surnom pour une variable existante »

---

## 3. Les trois règles dures

1. **Doit être initialisée à la déclaration.**
   ```cpp
   int &r;       // ERROR: references must be bound
   int &r = x;   // OK
   ```

2. **Ne peut pas être reliée ailleurs.** Une fois que `r` désigne `x`, elle désigne toujours `x`.
   ```cpp
   int x = 1, y = 2;
   int &r = x;
   r = y;        // This does NOT rebind r to y.
                 // It assigns the value of y to x (r is still x).
   // After this: x == 2, y == 2, r refers to x
   ```

3. **Ne peut pas être nulle.**
   ```cpp
   int &r = *(int*)NULL;  // Undefined behavior — do not do this
   ```
   Une référence valide désigne toujours un objet valide. Pas besoin de tester le null.

---

## 4. Pourquoi les références existent — cas d'usage

### 4.1 Passage par référence (éviter les copies)

En C, pour modifier une variable dans une fonction, tu passes son adresse :
```c
void increment(int *n) { (*n)++; }
increment(&x);
```

En C++, avec les références, c'est plus propre :
```cpp
void increment(int &n) { n++; }
increment(x);  // no &, no *, just works
```

La fonction **modifie directement la variable de l'appelant**, sans copie.

### 4.2 Référence `const` — lecture seule, sans copie

La façon idiomatique de passer de « gros » objets (chaînes, classes) sans les copier *et* sans permettre de les modifier :

```cpp
void print(const std::string &s) {
    std::cout << s;
    // s = "oops"; // ERROR: s is const
}
```

C'est la forme standard pour :
- Les constructeurs de copie : `ClassName(const ClassName &src);`
- L'affectation par copie : `ClassName &operator=(const ClassName &rhs);`
- Tout paramètre de fonction dont tu n'as pas besoin de modifier l'argument.

### 4.3 Retour par référence — permettre l'enchaînement / l'accès en lvalue

```cpp
ClassName &operator=(const ClassName &rhs) {
    // ...
    return *this;   // return reference to the current object
}

a = b = c;   // works because operator= returns a reference
```

Ça permet aussi à une fonction de renvoyer quelque chose qui peut apparaître à **gauche** d'une affectation :
```cpp
int &getElement(int idx) { return arr[idx]; }
getElement(3) = 99;   // modifies arr[3]
```

---

## 5. Les références `const` — la forme la plus courante

```cpp
const int &r = x;   // r is a read-only alias for x
```

Propriété spéciale : une référence `const` peut se lier à un **temporaire (rvalue)** :
```cpp
const int &r = 42;           // OK — lifetime of 42 is extended
const std::string &s = "hi"; // OK — temporary string is kept alive
```

Une référence non const **ne peut pas** :
```cpp
int &r = 42;   // ERROR
```

C'est pourquoi les paramètres de fonction sont presque toujours `const T &` — ils acceptent à la fois des variables et des littéraux/temporaires.

---

## 6. Références vers pointeurs, pointeurs vers références

### Référence vers un pointeur — légal
```cpp
int *p = &x;
int *&rp = p;   // rp is a reference to the pointer p
rp = &y;        // modifies p, now p points to y
```

Utilisé quand une fonction doit modifier **l'adresse** que contient un pointeur :
```cpp
void allocate(int *&ptr) { ptr = new int(5); }
```

### Pointeur vers une référence — illégal
```cpp
int &*p;   // ERROR: no such thing
```
Parce que les références ne sont pas des objets ayant leur propre adresse — `&r` donne l'adresse de ce que `r` désigne, pas de la référence elle-même.

---

## 7. Pièges courants

### 7.1 Référence pendante

Une référence qui survit à l'objet qu'elle désigne → comportement indéfini.

```cpp
int &bad() {
    int local = 5;
    return local;   // local dies here — returned reference is dangling
}

int &r = bad();
std::cout << r;     // UB: accessing dead memory
```

**Ne renvoie jamais une référence vers une variable locale.** Renvoyer une référence vers un membre, une variable statique ou `*this`, c'est correct.

### 7.2 Confondre affectation et re-liaison

```cpp
int x = 1, y = 2;
int &r = x;
r = y;   // assigns 2 into x. r is still bound to x!
```

Si tu veux un comportement de « re-liaison », utilise un pointeur :
```cpp
int *p = &x;
p = &y;  // now p points to y — actual rebinding
```

### 7.3 Référence comme membre de classe

Si une classe a un membre référence, il **doit** être initialisé dans la liste d'initialisation du constructeur (pas dans le corps) :

```cpp
class HumanA {
private:
    Weapon &_weapon;
public:
    HumanA(std::string name, Weapon &w) : _weapon(w) {}  // MUST use init list
};
```

Conséquence : les classes avec des membres références ne peuvent généralement pas être réaffectées (l'`operator=` généré par le compilateur essaierait de relier la référence, ce qui est impossible).

---

## 8. Quand utiliser une référence ou un pointeur

| Situation | Utiliser |
|---|---|
| Doit exister, pas de cas nul | Référence |
| Peut être nul / optionnel | Pointeur |
| Doit pouvoir désigner des objets différents | Pointeur |
| Stockage dans un conteneur (`std::vector<T&>` est illégal) | Pointeur |
| Paramètre de fonction (gros objet en lecture seule) | `const T&` |
| Paramètre de fonction (modifier la variable de l'appelant) | `T&` |
| Retour de `operator=`, `operator<<`, etc. | Référence |
| Résultat d'une allocation dynamique (`new`) | Pointeur |
| Interopérabilité avec une API C | Pointeur |

**Règle empirique 42 :** préfère les références quand l'objet *doit* exister et que tu n'as pas besoin de le changer. Utilise des pointeurs quand il te faut le null, la re-liaison ou des tableaux.

---

## 9. Exemples rapides

### Passage par référence
```cpp
void swap(int &a, int &b) {
    int tmp = a;
    a = b;
    b = tmp;
}

int x = 1, y = 2;
swap(x, y);   // x == 2, y == 1
```

### Paramètre en référence const (idiomatique)
```cpp
void greet(const std::string &name) {
    std::cout << "Hello, " << name << "\n";
}
```

### Renvoyer *this par référence (OCF)
```cpp
Fixed &Fixed::operator=(const Fixed &rhs) {
    if (this != &rhs)
        _raw = rhs._raw;
    return *this;
}
```

### Membre référence (schéma de l'ex03)
```cpp
class HumanA {
    std::string _name;
    Weapon &_weapon;   // always refers to a real Weapon
public:
    HumanA(std::string name, Weapon &w) : _name(name), _weapon(w) {}
    void attack() { std::cout << _name << " attacks with " << _weapon.getType(); }
};
```

vs `HumanB`, qui n'a pas toujours d'arme — il utilise un pointeur :
```cpp
class HumanB {
    std::string _name;
    Weapon *_weapon;   // can be null
public:
    HumanB(std::string name) : _name(name), _weapon(NULL) {}
    void setWeapon(Weapon &w) { _weapon = &w; }
};
```

C'est exactement pourquoi `HumanA` utilise une référence et `HumanB` un pointeur dans l'exercice ex03.

---

## 10. Antisèche récapitulative

```cpp
int x = 10;

int  &r  = x;       // reference (alias)
const int &cr = x;  // const reference (read-only alias, accepts temporaries)

int *p = &x;        // pointer
int *&rp = p;       // reference to a pointer

void f1(int n);           // by value (copy)
void f2(int *n);          // by pointer (may be null)
void f3(int &n);          // by reference (must exist, modifiable)
void f4(const int &n);    // by const reference (must exist, read-only, no copy)

ClassName &operator=(const ClassName &rhs);  // canonical signature
```

**Règle d'or :** une référence n'est qu'un autre nom pour un objet existant. Si cette idée continue d'avoir du sens partout, tu as compris.
