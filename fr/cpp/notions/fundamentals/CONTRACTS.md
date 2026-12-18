# 🤝 Les contrats — l'ossature cachée du C++

> 🇬🇧 [English version](../../../../en/cpp/notions/fundamentals/CONTRACTS.md)

> **Zoom sur les mots-clés :** [`CONST`](../../lexique/CONST.md) · [`EXPLICIT`](../../lexique/EXPLICIT.md) · [`PUBLIC/PRIVATE/PROTECTED`](../../lexique/PUBLIC_PRIVATE_PROTECTED.md) · [`VIRTUAL`](../../lexique/VIRTUAL.md) · [`STATIC`](../../lexique/STATIC.md)
>
> **Carrefour des sujets :** [`BASICS`](BASICS.md) · [`MEMORY`](MEMORY.md) · [`oop/ORTHODOX_CANONICAL_FORM`](../oop/ORTHODOX_CANONICAL_FORM.md) · [`oop/POLYMORPHISM`](../oop/POLYMORPHISM.md) · [`io-errors/ERROR_MANAGEMENT`](../io-errors/ERROR_MANAGEMENT.md)

---

## En bref

Un **contrat** est une promesse entre deux parties — l'appelant et l'appelé, la classe et ses utilisateurs, toi et le compilateur. Le C++ est le langage où le plus de contrats sont **vérifiés à la compilation**, avant même que ton programme ne tourne. Une fois que tu lis le C++ comme un empilement de contrats, le langage cesse de paraître arbitraire et commence à paraître délibéré.

```
   ┌─────────── CALLER ───────────┐         ┌─────────── CALLEE ───────────┐
   │  I PROMISE to honor your     │ ──────► │  I PROMISE the documented    │
   │  preconditions               │         │  behavior + postconditions   │
   │  I EXPECT  the result        │ ◄────── │  I EXPECT  valid arguments   │
   └──────────────────────────────┘         └──────────────────────────────┘
                       break it  ⇒  UB  /  compile error  /  bug
```

---

## 1. Qu'est-ce qu'un contrat ?

En logiciel, un contrat est l'**accord complet** entre deux morceaux de code sur la façon dont ils coopèrent. Il a trois parties :

| Partie | Signifie | Exemple |
|---|---|---|
| **Préconditions** | Ce qui doit être vrai *avant* d'appeler la fonction | « le pointeur n'est pas nul » |
| **Postconditions** | Ce qui sera vrai *après* le retour de la fonction | « le vecteur contient le nouvel élément » |
| **Invariants** | Ce qui reste vrai tout le temps | « la taille ne dépasse jamais la capacité » |

Cette idée est plus ancienne que le C++ — Bertrand Meyer l'a formalisée dans les années 80 sous le nom de **Design by Contract** (programmation par contrat). Le C++ l'a adoptée par la *syntaxe* : au lieu d'écrire des commentaires en français, tu encodes le contrat dans le code lui-même, et le compilateur fait la police.

---

## 2. Pourquoi le C++ s'appuie autant sur les contrats

Le C et le C++ te laissent tous les deux exprimer des choses dangereuses. La différence :

```
   C:   "Here's a footgun. Try not to shoot yourself."
   C++: "Here's a footgun, plus 50 ways to ask the compiler
         to refuse to let you fire it in the wrong direction."
```

La plupart de la syntaxe C++ qui ressemble à de la décoration (`const`, `explicit`, `private`, `virtual`, `noexcept`...) est en réalité un **contrat que tu signes avec le compilateur**. En échange, le compilateur :

1. Refuse de compiler du code qui rompt le contrat.
2. Génère du code plus rapide parce qu'il peut supposer que le contrat est respecté.
3. Documente l'intention pour le prochain lecteur humain.

Java a des vérifications à l'exécution (`NullPointerException`). Le C++ a des refus à la compilation plus du comportement indéfini — rapide quand tu as raison, brutal quand tu as tort. **Les contrats sont ce qui te garde du bon côté de cette ligne.**

---

## 3. Les contrats cachés en pleine syntaxe

Une vue panoramique. Chaque ligne est un vrai contrat que tu signes ou acceptes des dizaines de fois par jour.

| Syntaxe | Le contrat | Qui est protégé |
|---|---|---|
| `const T x` | « Je ne réaffecterai pas x. » | Le toi du futur, le relecteur |
| `const T& param` | « Je ne modifierai pas ce que tu m'as prêté. » | L'appelant |
| `T method() const` | « M'appeler ne changera pas l'objet. » | L'appelant, l'optimiseur |
| `private:` | « Le code extérieur n'a pas le droit d'y toucher. » | Les invariants de la classe |
| `protected:` | « Les sous-classes peuvent, les étrangers non. » | La hiérarchie |
| `public:` | « Ceci fait partie de mon interface publiée. » | Les utilisateurs |
| `virtual` | « Les sous-classes peuvent redéfinir ceci. » | Les sites d'appel polymorphes |
| `= 0` (virtuelle pure) | « Les sous-classes **doivent** implémenter ceci. » | L'abstraction |
| constructeur `explicit` | « Ne m'appelle pas via une conversion implicite. » | L'appelant, le toi du futur |
| `noexcept` | « Je ne lancerai jamais d'exception. » | La machinerie de déroulement de pile |
| `static_cast<T>` | « J'ai vérifié, cette conversion est sûre. » | Le lecteur |
| `dynamic_cast<T*>` | « Vérifie à l'exécution ; null en cas d'échec. » | Les utilisateurs du polymorphisme |
| `T*` renvoyé par `new` | « L'appelant le possède maintenant et doit le `delete`. » | Le tas |
| Référence `T&` | « Liée, non nulle, jamais reliée ailleurs. » | Quiconque l'utilise |
| Le système de types lui-même | « Si les formes correspondent, les types concordent. » | Tout le monde |
| **Comportement indéfini** | « L'appelant promet : pas de déréférencement de null, pas de hors limites, pas de dépassement. » | L'optimiseur |

---

## 4. Quatre échelles de contrat

```
                 ┌──────────────────────────┐
                 │   1. FUNCTION contract   │  smallest, per-call
                 │     parameters/return    │
                 └────────────┬─────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │    2. CLASS contract     │  per-object lifetime
                 │   public API + invariants│
                 └────────────┬─────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │  3. HIERARCHY contract   │  base promises kept by all
                 │   virtual + Liskov       │
                 └────────────┬─────────────┘
                              │
                 ┌────────────▼─────────────┐
                 │  4. LANGUAGE contract    │  you ↔ compiler
                 │  type system + UB rules  │
                 └──────────────────────────┘
```

### 4.1 Au niveau de la fonction

```cpp
// Pre:  v is non-empty
// Post: returns the smallest element
// Inv:  v is unchanged
int min(const std::vector<int>& v);
```

La signature seule t'en dit l'essentiel : `const std::vector<int>&` dit « je ne le modifierai pas et je ne le copierai pas ». Seule la précondition « non vide » a besoin d'un commentaire.

### 4.2 Au niveau de la classe

Le contrat d'une classe, c'est son **interface publique plus ses invariants**. La classe promet que les invariants restent vrais ; les utilisateurs promettent de n'y toucher que par l'API publique.

```cpp
class Stack {
    int *data_;
    size_t size_, cap_;
public:
    void  push(int x);     // public contract
    int   pop();
    size_t size() const;
    // Invariants (private contract with itself):
    //   1. 0 <= size_ <= cap_
    //   2. data_ owns cap_ ints (or is null when cap_ == 0)
};
```

Si un utilisateur *pouvait* toucher `data_` directement, il pourrait rompre l'invariant n°2 et ton destructeur ferait `delete` sur n'importe quoi. `private:` est le verrou ; l'invariant est ce qu'il protège.

### 4.3 Au niveau de la hiérarchie (principe de substitution de Liskov)

Toute fonction qui marche sur un `Base*` doit continuer à marcher quand on lui donne un `Derived*`. Les sous-classes peuvent **renforcer les postconditions** et **affaiblir les préconditions**, mais jamais l'inverse.

```cpp
class Bird           { public: virtual void fly(); };
class Penguin : Bird { public: void fly() override { throw "no!"; } };
                                                   // 💥 contract broken
```

Une fonction qui appelle `bird->fly()` avait reçu la promesse que ça marche. Penguin rompt l'accord. La correction : repenser la hiérarchie (`Bird` ne devrait pas promettre `fly`).

### 4.4 Toi ↔ le compilateur

Le contrat le plus profond. La norme C++ est une liste de choses que tu promets de ne pas faire (UB) en échange de la performance.

```cpp
int *p = nullptr;
*p = 42;          // YOU broke the contract
                  // compiler is allowed to do anything — including nothing
```

L'UB, ce n'est pas « le programme plante ». C'est « le programme a le droit de faire n'importe quoi », parce que le compilateur a optimisé en supposant que tu ne ferais jamais ça.

---

## 5. L'exemple le plus net, ligne par ligne

Quatre mots, quatre contrats :

```cpp
int sum(const std::vector<int>& v);
//   ↑       ↑           ↑     ↑
//   │       │           │     └── caller: "you lend me this vector"
//   │       │           └──────── callee: "I won't COPY it (& = cheap)"
//   │       └──────────────────── callee: "I won't MODIFY it (const)"
//   └──────────────────────────── callee: "I'll return an int"
```

Chaque promesse est vérifiée par le compilateur :
- Essaie de modifier `v` dans `sum` → erreur de compilation.
- Passe une `std::list<int>` → erreur de compilation.
- Oublie de renvoyer un `int` → erreur de compilation.

C'est pourquoi les programmeurs C++ sont obsédés par les signatures. La signature *est* le contrat.

---

## 6. La forme canonique orthodoxe : un contrat de cycle de vie

📚 [`oop/ORTHODOX_CANONICAL_FORM.md`](../oop/ORTHODOX_CANONICAL_FORM.md)

Quand tu écris les quatre fonctions canoniques, tu signes le contrat de cycle de vie :

```
   ┌──────────────────────────────────────────────────────────┐
   │  1. Default constructor   "I can be born from nothing."  │
   │  2. Copy constructor      "I can be cloned safely."      │
   │  3. Copy assignment       "I can be replaced safely."    │
   │  4. Destructor            "I clean up after myself."     │
   └──────────────────────────────────────────────────────────┘
```

Si tu en sautes une et que le compilateur synthétise un défaut incorrect (copie superficielle d'un pointeur possédé, par exemple), tu as fait une promesse que tu ne peux pas tenir — et le bug apparaît à des kilomètres de là où il a été causé.

---

## 7. Contrats et propriété

📚 [`fundamentals/MEMORY.md`](MEMORY.md)

`new` et `delete` forment un **contrat de propriété** entre appelant et appelé :

```cpp
Zombie* spawn();        // returns a heap pointer
                        // contract: caller must delete the result
```

Rien dans le système de types ne l'impose en C++98 — c'est exprimé dans le **nom et la documentation**. C'est exactement pourquoi les bugs de propriété sont fréquents en C et ont été une motivation majeure des pointeurs intelligents en C++ moderne. En C++98, tu compenses par la discipline :

- Documente qui possède chaque pointeur qui traverse une frontière de fonction.
- Préfère les **valeurs et les références** aux pointeurs quand la propriété n'est pas transférée.
- Associe chaque `new` à un destructeur clair qui s'exécute (RAII).

---

## 8. Contrats et exceptions

📚 [`io-errors/ERROR_MANAGEMENT.md`](../io-errors/ERROR_MANAGEMENT.md)

Les exceptions existent pour les **contrats rompus que le code local ne peut pas réparer**.

```cpp
int Stack::pop() {
    if (size_ == 0)
        throw std::out_of_range("pop on empty stack");
    return data_[--size_];
}
```

La précondition de la fonction était « la pile n'est pas vide ». L'appelant l'a rompue. Lancer une exception, c'est la façon bruyante de dire « ta moitié du contrat a échoué ; je refuse de produire silencieusement n'importe quoi ».

Les quatre **garanties de sûreté face aux exceptions** sont elles-mêmes des contrats que la fonction propose :

| Niveau | Contrat |
|---|---|
| **No-throw** (aucune exception) | « Je ne lancerai jamais d'exception. » |
| **Forte** | « Soit je réussis, soit je laisse le monde inchangé. » |
| **De base** | « Je ne fuirai pas et ne corromprai rien — mais l'état peut différer. » |
| **Aucune** | « Je ne promets rien. Évite-moi. » |

---

## 9. Comment *lire* le C++ comme des contrats

Quand une ligne paraît confuse, analyse-la comme un contrat. Trois gains rapides :

```cpp
void log(const std::string& msg) const noexcept;
//        ──────────────────────  ─────  ────────
//        won't modify msg        won't  won't throw
//                                modify
//                                *this
```

Analyse de l'extérieur vers l'intérieur : chaque qualificatif est une promesse. La signature seule te dit ce qu'il est sûr de faire, ce qu'il est sûr de supposer, et sur quelles garanties tu peux compter au site d'appel.

---

## 10. Comment *écrire* le C++ comme des contrats

Trois habitudes qui se cumulent :

1. **`const` par défaut.** Ne le retire que quand tu as vraiment besoin de modifier. La plupart des paramètres, des méthodes, des variables → `const`.
2. **Rends l'API publique minimale et les invariants privés explicites.** Commente l'invariant une fois en haut de la classe. Chaque méthode le préserve ou le rétablit.
3. **Fais confiance aux signatures, valide aux frontières.** À l'intérieur de ta base de code, fais confiance aux appelants pour honorer le contrat. Aux bords (entrée utilisateur, E/S fichier, réseau) — valide, puis fais confiance.

```
   ┌────────────────────── BOUNDARY ──────────────────────┐
   │ validate here  │ trust everywhere   │ validate here  │
   │ (user, file)   │ inside             │ (network out)  │
   └──────────────────────────────────────────────────────┘
```

Dans la zone de confiance, les contrats remplacent le code défensif. C'est comme ça que le code C++ reste à la fois rapide et correct.

---

## 11. Bugs de contrat courants (et comment les repérer)

| Symptôme | Le contrat rompu | La correction |
|---|---|---|
| `delete` appelé deux fois | Deux propriétaires → chacun se croit responsable | Un seul propriétaire ; les autres détiennent des pointeurs non propriétaires |
| Utilisation après libération | Le lecteur a supposé durée de vie ≥ utilisation | Lier la durée de vie à une portée (RAII) |
| `const` retiré par cast | Promesse faite puis révoquée | Ne mens pas — rends-le non const s'il doit être modifié |
| Découpage (slicing) | Le contrat de base a été tenu, mais les parties dérivées ont disparu | Passe par référence/pointeur, pas par valeur |
| `override` manquant | La sous-classe *croyait* redéfinir mais ne l'a pas fait | Utilise `override` (C++11) ou vérifie soigneusement les signatures en C++98 |
| Exception non gérée à travers une ABI | Contrat `noexcept` violé | Enveloppe la frontière dans un `try/catch` |

---

## 12. Résumé visuel

```
                  ┌────────────────────────────────┐
                  │      Every C++ symbol is       │
                  │       a contract somewhere     │
                  └────────────────┬───────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
   ┌────▼─────┐              ┌─────▼─────┐              ┌─────▼─────┐
   │  const   │              │  private  │              │  virtual  │
   │ "I won't │              │  "Hands   │              │ "Override │
   │ change"  │              │   off."   │              │  if you   │
   └──────────┘              └───────────┘              │  wish."   │
                                                        └───────────┘
        │                          │                          │
   ┌────▼─────┐              ┌─────▼─────┐              ┌─────▼─────┐
   │ explicit │              │  ~Class() │              │   = 0     │
   │ "Don't   │              │ "I'll     │              │ "Override │
   │ convert  │              │  clean up │              │  you must"│
   │ secretly"│              │  myself." │              └───────────┘
   └──────────┘              └───────────┘

         All of them: enforced at compile time → no runtime cost.
```

---

## 13. Questions d'entraînement

1. Quel contrat fait `int& at(size_t i) const;` ? À quoi s'applique le `const` — à la référence, au paramètre ou à la méthode ?
2. Une fonction renvoie `std::string&`. Quel invariant l'appelant doit-il supposer ? Où ça pourrait-il mal tourner ?
3. Tu vois `void f(T* p);` sans commentaire. Quels trois contrats de propriété différents pourraient être en jeu, et comment déciderais-tu lequel ?
4. Pourquoi le comportement indéfini existe-t-il, au lieu que la norme impose « ceci doit planter » ?
5. Une classe a 12 setters et 12 getters et aucun invariant — quel contrat manque, et qu'est-ce que ça signifie pour la classe ?

> Réponses dans ta tête, pas sur papier. Si trois sur cinq te semblent flous, relis les sections 3–5 — c'est là que se trouve le levier.
