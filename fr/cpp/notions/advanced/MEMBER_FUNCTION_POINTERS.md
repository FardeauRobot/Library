# Pointeurs sur fonctions membres

> 🇬🇧 [English version](../../../../en/cpp/notions/advanced/MEMBER_FUNCTION_POINTERS.md)

> **Liens :** [`POLYMORPHISM.md`](../oop/POLYMORPHISM.md) · [`MEMORY.md`](../fundamentals/MEMORY.md) · [`REFERENCE.md`](../fundamentals/REFERENCE.md)

Un **pointeur sur fonction membre** stocke *quelle méthode d'une classe* appeler, plutôt que quelle fonction libre. La syntaxe est hostile, mais l'idée est simple : c'est un pointeur de fonction qui se souvient aussi de la classe à laquelle il appartient, pour que l'appelant puisse fournir l'instance `this` au moment de l'appel.

```cpp
void           (*fp)();           // pointer to a FREE function
void (Harl::*  mp)();             // pointer to a MEMBER function of Harl
```

La raison pour laquelle ce sont des types séparés : appeler une méthode demande **deux choses** — la fonction *et* l'objet (`this`). Un pointeur de fonction ordinaire ne porte que la première ; un pointeur sur fonction membre porte l'information de type nécessaire pour lier la seconde au moment de l'appel.

---

## Table des matières

1. [Pourquoi deux types de pointeurs différents ?](#1.%20Pourquoi%20deux%20types%20de%20pointeurs%20différents%20%3F)
2. [Déclarer un pointeur sur fonction membre](#2.%20Déclarer%20un%20pointeur%20sur%20fonction%20membre)
3. [Prendre l'adresse](#3.%20Prendre%20l'adresse)
4. [Appeler via le pointeur](#4.%20Appeler%20via%20le%20pointeur)
5. [Le cas d'usage classique — les tables de dispatch](#5.%20Le%20cas%20d'usage%20classique%20%E2%80%94%20les%20tables%20de%20dispatch)
6. [Méthodes virtuelles et pointeurs sur membres](#6.%20Méthodes%20virtuelles%20et%20pointeurs%20sur%20membres)
7. [Les fonctions membres `static` ne sont pas des membres](#7.%20Les%20fonctions%20membres%20static%20ne%20sont%20pas%20des%20membres)
8. [`typedef` pour dompter la syntaxe](#8.%20typedef%20pour%20dompter%20la%20syntaxe)
9. [Erreurs courantes](#9.%20Erreurs%20courantes)
10. [Dans CPP01](#10.%20Dans%20CPP01)

---

## 1. Pourquoi deux types de pointeurs différents ?

Une fonction libre vit à une seule adresse. Un appel de méthode, en revanche, se développe à peu près en :

```cpp
harl.debug();          // is conceptually: Harl_debug(&harl);
```

Le premier paramètre caché `this` est lié par l'*appelant* (l'opérateur point ou flèche), pas stocké dans le pointeur. Donc un pointeur sur fonction membre doit :

- Savoir **à quelle classe** il appartient (pour que le compilateur sache de quel type doit être `this`).
- Éventuellement porter une **information de vtable** pour les méthodes virtuelles (pour que le dispatch virtuel marche toujours à travers le pointeur).

Ça veut dire qu'un pointeur sur fonction membre n'a **pas la même taille** qu'un pointeur de fonction ordinaire, et n'est **pas convertible** en un tel pointeur. Ce sont des types distincts.

---

## 2. Déclarer un pointeur sur fonction membre

Lis-le de gauche à droite, avec les parenthèses qui regroupent la partie `ClassName::*` :

```cpp
return_type (ClassName::*pointer_name)(arg_types);
```

Exemples :

```cpp
class Harl {
    public:
        void        debug();
        void        info();
        int         level(std::string s) const;
};

void (Harl::*action)();                          // method, no args, returns void
int  (Harl::*query)(std::string) const;          // const method, takes string, returns int
```

Le `const` final fait partie du *type de la fonction* — un pointeur déclaré sans `const` ne peut pas pointer vers une méthode qualifiée `const`, et inversement.

---

## 3. Prendre l'adresse

Utilise le **nom qualifié** avec `&` :

```cpp
void (Harl::*action)() = &Harl::debug;           // correct
```

Tu **ne peux pas** écrire `&harl.debug` — cette forme est illégale en C++98 parce que le résultat ne serait pas un pointeur sur membre (ce serait ambigu avec une liaison anticipée de `this`). Toujours :

```cpp
&ClassName::methodName
```

---

## 4. Appeler via le pointeur

Il te faut une instance pour fournir `this`. Le C++ te donne deux opérateurs spéciaux :

| Opérateur | À utiliser quand tu as... | Exemple |
|---|---|---|
| `.*` | un objet (ou une référence) | `(harl.*action)()` |
| `->*` | un pointeur vers un objet | `(p->*action)()` |

```cpp
Harl  harl;
Harl *p = &harl;

(harl.*action)();        // dot-star
(p->*action)();          // arrow-star
```

**Les parenthèses extérieures autour de `(obj.*ptr)` sont obligatoires.** En termes de priorité, `()` (l'appel) lie plus fort que `.*`. Sans elles :

```cpp
harl.*action()           // parsed as: harl .* ( action() )   ❌ won't compile
```

Moyen mnémotechnique : l'opérateur `.*` dit *« plonge dans cet objet et sors-en la fonction que nomme le pointeur »* ; puis `()` l'appelle.

---

## 5. Le cas d'usage classique — les tables de dispatch

Les chaînes de if/else qui associent une valeur à une méthode, c'est exactement ce que remplacent les pointeurs sur fonctions membres. Compare :

**Sans pointeurs sur membres** — du flot de contrôle :

```cpp
void Harl::complain(std::string level) {
    if (level == "DEBUG")        debug();
    else if (level == "INFO")    info();
    else if (level == "WARNING") warning();
    else if (level == "ERROR")   error();
}
```

**Avec pointeurs sur membres** — des données :

```cpp
void Harl::complain(std::string level) {
    std::string  levels[4] = { "DEBUG", "INFO", "WARNING", "ERROR" };
    void (Harl::*fns[4])() = { &Harl::debug, &Harl::info,
                               &Harl::warning, &Harl::error };

    for (int i = 0; i < 4; ++i) {
        if (levels[i] == level) {
            (this->*fns[i])();
            return;
        }
    }
}
```

Pourquoi la seconde est préférable :

- **Ajouter un niveau = ajouter deux entrées de tableau**, pas modifier des branches.
- La boucle `for` est **générique** — elle ne sait pas ce que font `debug`/`info`/`warning`/`error`.
- Les deux tableaux *décrivent* l'association ; le code qui l'*utilise* est petit et uniforme.

C'est le schéma vers lequel le sujet 42 t'oriente dans **CPP01 ex05/ex06**.

---

## 6. Méthodes virtuelles et pointeurs sur membres

Les pointeurs sur fonctions membres respectent le dispatch `virtual`. Si tu prends l'adresse d'une méthode virtuelle, l'appel via le pointeur invoquera quand même la redéfinition la plus dérivée :

```cpp
class Animal {
    public:
        virtual void speak() { std::cout << "..." << std::endl; }
};

class Dog : public Animal {
    public:
        virtual void speak() { std::cout << "Woof" << std::endl; }
};

void (Animal::*sp)() = &Animal::speak;

Dog     d;
Animal &a = d;
(a.*sp)();                  // prints "Woof" — virtual dispatch still happens
```

Mécanisme : le pointeur sur membre ne stocke pas une adresse brute. Pour une méthode virtuelle, il stocke quelque chose comme *« emplacement N de la vtable »*, et l'appel se résout via la vtable réelle de `a`.

---

## 7. Les fonctions membres `static` ne sont pas des membres

Une méthode `static` n'a **pas de `this`**. C'est une fonction libre qui vit dans le namespace de la classe. Tu prends donc son adresse avec un pointeur de fonction ordinaire :

```cpp
class Foo {
    public:
        static void hello() { std::cout << "hi" << std::endl; }
};

void (*fp)() = &Foo::hello;        // plain function pointer
fp();                              // call directly — no instance needed
```

Essayer d'écrire `void (Foo::*fp)() = &Foo::hello;` est une erreur : incompatibilité de types.

---

## 8. `typedef` pour dompter la syntaxe

Le bruit de la déclaration s'accumule vite. `typedef` te permet de nommer le type une fois :

```cpp
typedef void (Harl::*HarlAction)();        // HarlAction is now a real type

HarlAction  table[4] = { &Harl::debug, &Harl::info,
                         &Harl::warning, &Harl::error };

HarlAction  pick = table[2];
(this->*pick)();
```

C'est la façon conventionnelle en C++98 (pas d'alias `using` en C++98). Ça rend aussi les signatures de fonctions lisibles quand tu les fais circuler.

---

## 9. Erreurs courantes

| Erreur | Résultat | Correction |
|---|---|---|
| `&harl.debug` | erreur de compilation | `&Harl::debug` |
| `harl.*ptr()` | erreur d'analyse | `(harl.*ptr)()` |
| Mélanger des types qualifiés `const` | « cannot convert » | fais correspondre le qualificatif dans la déclaration et la cible |
| Affecter un pointeur sur membre à un simple `void(*)()` | incompatibilité de types | utilise un type `(Class::*)` ou fais-en un `typedef` |
| Appeler sans instance | erreur de compilation | il te faut **toujours** un objet — pas d'appel de membre sans `this` |

---

## 10. Dans CPP01

Tu en auras besoin dans :

- **ex05 — Harl 2.0** : une table de dispatch qui associe `"DEBUG" | "INFO" | "WARNING" | "ERROR"` à quatre méthodes privées.
- **ex06 — Harl filter** : la même table de dispatch, plus un comportement en cascade implémenté avec un `switch` sur l'index trouvé.

L'évaluation te demandera parfois de *justifier* l'usage de pointeurs sur membres plutôt que de `if/else`. La réponse honnête :

> *Les pointeurs sur membres transforment du flot de contrôle en données. Le dispatch est une seule boucle au lieu de quatre branches, et ajouter un niveau revient à ajouter deux entrées de tableau — sans toucher à la logique de correspondance.*

C'est la leçon que teste le sujet. La syntaxe pataude est le prix d'entrée.

---

## Voir aussi

- [`POLYMORPHISM.md`](../oop/POLYMORPHISM.md) — dispatch virtuel, vtables (pourquoi les pointeurs sur membres peuvent encoder des emplacements de vtable).
- [`MEMORY.md`](../fundamentals/MEMORY.md) — comment `this` est passé sous le capot.
- [`modules/CPP01.md`](../../projets/modules/CPP01.md) — parcours de l'exercice Harl.
