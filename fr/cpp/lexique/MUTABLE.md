# `mutable` — le membre qui peut changer à travers `const`

> 🇬🇧 [English version](../../../en/cpp/lexique/MUTABLE.md)

> **En bref.** `mutable` permet de modifier un membre même quand on y accède via une fonction membre `const` (ou une instance `const`). Utilise-le pour ce qui change sans changer l'**état observable** — caches, mutex, valeurs paresseuses.

Voir aussi : [`CONST.md`](CONST.md) · [`STATIC.md`](STATIC.md)

---

## 1. La motivation

Parfois une fonction membre `const` a besoin d'écrire *quelque chose* :

```cpp
class Date {
    int _year, _month, _day;
public:
    std::string toString() const {
        // we want to cache the formatted string so we don't recompute it
        // ... but this is a const member function. we can't write _cache.
    }
};
```

Le modèle mental de l'utilisateur, c'est : *« appeler `toString()` ne change pas la date »*. Vrai — ça ne change ni `_year`, ni `_month`, ni `_day`. Mais en interne on veut **mémoïser**. C'est là qu'intervient `mutable`.

```cpp
class Date {
    int _year, _month, _day;
    mutable std::string _cached;       // can be written even from const member fns
    mutable bool        _isCached;
public:
    Date() : _year(0), _month(0), _day(0), _isCached(false) {}

    const std::string& toString() const {
        if (!_isCached) {
            _cached  = format(_year, _month, _day);
            _isCached = true;
        }
        return _cached;
    }
};
```

`toString()` reste **logiquement** const — deux appels consécutifs renvoient la même chaîne et personne à l'extérieur ne peut voir qu'un cache intervient.

---

## 2. La règle

Dans une fonction membre `const` :

```
   non-mutable members   →   read-only  (this is const T*)
   mutable members       →   read/write
```

Un membre `mutable` est traité comme si `this` n'était pas const, *pour ce membre seulement*.

```cpp
class X {
    int           _a;      // const obj → can't write
    mutable int   _b;      // const obj → CAN write
public:
    void f() const {
        _a = 1;   // ERROR — _a is not mutable
        _b = 1;   // OK    — _b is mutable
    }
};
```

---

## 3. Disposition en mémoire — `mutable` ne change rien

`mutable` est une **annotation du système de types** destinée au compilateur. Au niveau matériel, aucune différence :

```
class Date          memory layout (no padding shown):
┌───────────────────────────────────────────────────────────┐
│ _year (int)  │ _month (int) │ _day (int) │ _cached (str)  │
│              │              │            │ _isCached (b)  │
└───────────────────────────────────────────────────────────┘
       all of these are at fixed offsets,
       all are real read/write memory.
       'mutable' doesn't move them; it's a compiler-only hint.
```

Même un `const Date d;` vit en mémoire inscriptible s'il est sur la pile — la page est en lecture/écriture au niveau de l'OS. Le compilateur refuse simplement de compiler des écritures via l'interface `const`. `mutable` découpe une exception.

Si tu places un `const Date` dans `.rodata` (par ex. une globale initialisée par un littéral) puis que tu écris dans un membre `mutable`, tu obtiens un SIGSEGV à l'exécution — les tables de pages se moquent de `mutable`. Ne fais pas ça.

---

## 4. Les usages légitimes

### 4.1 Initialisation paresseuse / mémoïsation

```cpp
class Polynomial {
    std::vector<double> _coeffs;
    mutable bool        _hasRoots;
    mutable std::vector<double> _roots;
public:
    const std::vector<double>& roots() const {
        if (!_hasRoots) {
            _roots    = computeRoots(_coeffs);
            _hasRoots = true;
        }
        return _roots;
    }
};
```

Calculer les racines coûte cher. Le cache est interne. L'appelant ne le voit jamais.

### 4.2 Protection par mutex dans des opérations const

```cpp
class ThreadSafeCounter {
    int _count;
    mutable pthread_mutex_t _mu;
public:
    int get() const {
        pthread_mutex_lock(&_mu);            // mu is mutable → ok
        int c = _count;
        pthread_mutex_unlock(&_mu);
        return c;
    }
};
```

Verrouiller un mutex est une écriture, même pendant une opération de « lecture ». `mutable` est la réponse standard.

### 4.3 Comptage de références / compteurs de débogage

```cpp
class Tracked {
    mutable int _accessCount;
public:
    int value() const { ++_accessCount; return _v; }
    int accessCount() const { return _accessCount; }
private:
    int _v;
};
```

Savoir si cela compte comme « état observable » est une affaire de jugement. La norme 42 ne l'interdit pas.

---

## 5. Les usages illégitimes

`mutable` n'est **pas** fait pour :

- **Contourner la const-correction par paresse.** Si tu te retrouves à rendre la moitié de tes membres mutables, ta conception est mauvaise.
- **Stocker un état visible par l'utilisateur.** Si deux appels const renvoient des valeurs différentes pour des raisons qui importent à l'appelant, ce n'est pas const.
- **Contourner une API que tu ne veux pas changer.** Ajoute plutôt une surcharge non const.

Un test :
> *Un appelant raisonnable pourrait-il écrire un test de propriété qui dit « deux appels d'affilée renvoient la même chose » ?*

Si oui — l'état mis en cache est interne — `mutable` convient.
Si non — un état observable change — ta fonction ne devrait pas être `const`.

---

## 6. Astuces et techniques

### 6.1 `mutable` ne retire PAS `const` partout

```cpp
class X {
    mutable int _n;
public:
    void f() const {
        _n = 1;            // OK
        modify(*this);     // ERROR if modify takes X& — *this is still const X&
    }
    void modify(X& x);
};
```

`mutable` assouplit seulement l'accès à **ce membre précis**. Le pointeur `this` reste `const X*` partout ailleurs.

### 6.2 `mutable` et les références

```cpp
class X {
    mutable int& _ref;     // legal — ref binds at construction, can write through it
};
```

Note : une référence `mutable` ne te permet pas de la relier ailleurs (une référence ne se relie jamais), seulement d'écrire à travers elle.

### 6.3 `mutable` ne peut pas s'appliquer à

- **Des membres `const`** — `mutable const int x;` est une contradiction ; le compilateur le rejette.
- **Des membres `static`** — ils ne font pas partie de la disposition par instance ; `mutable` n'a aucun sens sur eux.
- **Des références vers des données const** — `mutable const T&` est aussi rejeté.

### 6.4 Ne le combine pas à la légère avec `volatile`

`mutable volatile T` est valide mais rare — typiquement un registre matériel accédé depuis une enveloppe « logiquement const ». Si tu n'écris pas un pilote, tu n'en as pas besoin.

### 6.5 Documente pourquoi chaque `mutable` existe

En relecture, `mutable` est un drapeau jaune. Un commentaire d'une ligne `// caches result of expensive computeRoots()` le fait passer au vert.

---

## 7. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `assignment of member 'X::_n' in read-only object` | Écriture dans un membre non mutable depuis une fonction membre const | Ajoute `mutable` si c'est un cache ; sinon retire `const` de la fonction |
| `'mutable' is incompatible with 'const'` | `mutable const int x;` | Choisis — `mutable` et `const` ensemble n'ont aucun sens |
| Plantage / SIGSEGV en écrivant un membre mutable d'une globale `const` | L'objet est dans `.rodata` ; l'OS refuse l'écriture | Rends la globale non `const`, ou sors le cache |

---

## 8. Résumé visuel

```
                          class X {
                              int       _a;        ← honor const, observable
                              mutable int _b;      ← const exception, internal
                          };

                                 │
            void f() const  ─────┘
                 │
                 │   compiler view of *this:
                 │   ┌────────────────────────────────────┐
                 ▼   │   _a:   const int   (cannot write) │
                     │   _b:         int   (can write)    │
                     └────────────────────────────────────┘

                   "logical const" but with
                  internal state allowed to mutate
```

---

## 9. Entraînement

1. Pourquoi `mutable static int n;` est-il rejeté ? *(Les membres statiques ne sont pas par instance, donc l'exception sur le this const ne s'applique pas.)*
2. Pourrais-tu implémenter un accesseur `const` thread-safe sans `mutable` ? *(Oui — rends le mutex externe, ou passe-le en paramètre. Mais `mutable` est l'idiome standard.)*
3. Écrire dans un membre `mutable` d'une globale `const X g;` marchera-t-il à l'exécution ? *(Parfois — ça dépend de si l'éditeur de liens a placé `g` dans `.rodata`. Si oui, SIGSEGV. Ne combine pas globale `const` + membre `mutable`.)*
