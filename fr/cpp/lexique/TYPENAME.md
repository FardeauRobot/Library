# `typename` — « crois-moi, c'est un type »

> 🇬🇧 [English version](../../../en/cpp/lexique/TYPENAME.md)

> **En bref.** Deux rôles sans rapport partagent ce mot-clé : (1) déclarer un paramètre de type de template (interchangeable avec `class`) ; (2) dire au compilateur qu'un *nom dépendant* dans un template désigne un type, pas une valeur.

Voir aussi : [`TEMPLATE.md`](TEMPLATE.md) · [`TEMPLATES.md`](../notions/advanced/TEMPLATES.md) · [`STL.md`](../notions/advanced/STL.md)

---

## 1. Rôle n°1 — déclarer un paramètre de template

```cpp
template <typename T>            // T is a type parameter
void f(T value);

template <class T>               // identical — 'class' is just an older spelling
void g(T value);
```

Dans une liste de paramètres de template, **`typename` et `class` veulent dire la même chose**. C'est une question de style. La plupart du code moderne préfère `typename` (il ne ment pas sur la nature du type — `T` peut être une classe, un int, un pointeur, n'importe quoi).

---

## 2. Rôle n°2 — lever l'ambiguïté des noms dépendants

Voici le problème. Dans un template, le compilateur tombe parfois sur un nom comme `T::foo`. Est-ce que `foo` est :

- Un type imbriqué (par ex. `T::iterator` si `T` est `std::vector<int>`) ?
- Une variable / constante membre statique ?
- Une fonction membre statique ?

Tant que le template n'est pas instancié, le compilateur ne sait pas ce qu'est `T` — et ne peut donc pas trancher. Par défaut, le standard C++ dit : **suppose que c'est une valeur, pas un type, sauf si tu utilises `typename`.**

```cpp
template <typename T>
void f() {
    T::iterator it;          // ERROR — compiler thinks T::iterator is a value
}
```

Dis-le explicitement :

```cpp
template <typename T>
void f() {
    typename T::iterator it; // OK — promised: T::iterator is a type
}
```

---

## 3. Qu'est-ce qu'un nom dépendant ?

Un *nom dépendant* est un nom dont le sens dépend d'un paramètre de template. `T` lui-même est dépendant. Tout ce qu'on atteint à travers `T` l'est aussi :

```cpp
template <typename T>
struct X {
    typename T::value_type     v;        // ✓ — typename needed: type
    typename T::size_type      n;        // ✓
    T::static_constant;                  // would be a value (no typename)
    T t;                                 // ✓ — T is a type already known
};
```

Les noms non dépendants n'ont pas besoin de `typename` :

```cpp
template <typename T>
void f() {
    int x;                               // 'int' is not dependent; no typename needed
    std::vector<int>::iterator i;        // not dependent on T; no typename needed
    typename std::vector<T>::iterator j; // dependent on T; typename required
}
```

La **règle empirique** : si le chemin qui mène au nom contient un paramètre de template, préfixe avec `typename`.

---

## 4. Exemple commenté — utiliser la STL dans un template

```cpp
template <typename Container>
void printAll(const Container& c) {
    typename Container::const_iterator it;       // typename — Container is template param
    for (it = c.begin(); it != c.end(); ++it) {
        std::cout << *it << ' ';
    }
}
```

Sans `typename`, le compilateur proteste :

```
   error: need 'typename' before 'Container::const_iterator' because
          'Container' is a dependent scope
```

Ajoute `typename` devant tout type imbriqué atteint via un paramètre de template.

---

## 5. Le cas compagnon — `template` comme désambiguïsateur

Comme `typename` pour « ceci est un type », il existe un frère pour « ceci est un template membre » :

```cpp
template <typename T>
void f(T t) {
    t.template doSomething<int>();   // 'template' tells compiler doSomething is a template
}
```

Sans lui, le compilateur lit `t.doSomething<int>` comme `(t.doSomething) < int >` — une comparaison, pas un appel de template. Rare, mais tu le verras dans du code très générique.

---

## 6. Pourquoi cette règle existe-t-elle ?

```cpp
template <typename T>
void f() {
    T::foo * p;
}
```

Qu'est-ce que c'est ?

- `T::foo` (un type) `* p` (déclaration d'un pointeur nommé `p`) ?
- `T::foo` (une valeur) `*` (multipliée par) `p` (un nom quelconque) ?

Sans information, le compilateur doit choisir. Le comité a choisi : **supposer une valeur**. Tu dois donc passer outre avec `typename` :

```cpp
typename T::foo *p;        // declares p as a pointer to T::foo (a type)
```

Cette règle a été adoptée en 1998 et codifiée en C++03 ; tu verras de vieux livres écrits avant qu'elle soit largement supportée.

---

## 7. Astuces et techniques

### 7.1 Mets `typename` chaque fois que tu vas chercher un type dans un paramètre de template

```cpp
template <typename T>
struct Adapter {
    typename T::iterator   begin_;
    typename T::iterator   end_;
    typename T::size_type  size_;
};
```

Mieux vaut un `typename` superflu qu'un `typename` manquant. La plupart des compilateurs le tolèrent.

### 7.2 En C++20+, `typename` n'est plus requis dans certains contextes (pas dans le C++98 de 42)

Le comité a assoupli la règle là où seul un type a du sens (types de retour, type d'une variable membre, etc.). Le C++98/C++17 exige toujours `typename` à ces endroits.

### 7.3 N'utilise pas `typename` hors des templates

```cpp
typename std::vector<int>::iterator it;   // legal but pointless outside templates
                                           // simpler: std::vector<int>::iterator it;
```

`typename` n'a de sens que là où une ambiguïté peut exister — dans les templates.

### 7.4 Lis attentivement : `typename T::iterator` vs `typename T::iterator()`

```cpp
typename T::iterator i;       // declare a variable
typename T::iterator i();     // GOTCHA — declares a function returning T::iterator!
typename T::iterator i = T::iterator();   // construct a default value
```

Le même piège de la « most vexing parse » qui empoisonne le C++ ordinaire.

### 7.5 Des templates qui prennent des templates en paramètre

```cpp
template <template <typename> class Container>
void f() {
    Container<int> c;         // OK — Container is a template, so Container<int> is a type
}
```

Note le `class` intérieur (ou `typename` en C++17+). Ça déclare `Container` comme *paramètre template de template* — un template qui accepte un seul type. Utilisé dans certaines conceptions d'allocateurs/de politiques ; rare à 42.

---

## 8. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `need 'typename' before 'T::iterator'` | Nom imbriqué d'un paramètre de template utilisé sans `typename` | Ajoute `typename` devant |
| `expected ';' before 'p'` (dans `T::foo *p`) | Le compilateur l'a lu comme une multiplication | Utilise `typename T::foo *p;` |
| `expected primary-expression before 'class'` | `template <class T>` utilisé hors d'un template (par ex. dans un appel de fonction) | Retire-le ; `class` ne va que dans les listes de paramètres de template |
| `'doSomething' was not declared in this scope` | Un template membre a besoin du désambiguïsateur `template` | `obj.template doSomething<int>()` |

---

## 9. Résumé visuel

```
              ┌─────────────────────────────────────────┐
              │  keyword: typename                       │
              │                                          │
              │  two jobs:                                │
              │     1. introduce a type parameter        │
              │        (= 'class' here)                  │
              │     2. disambiguate a dependent name     │
              │        as a type                         │
              └────────────────────┬───────────────────┘
                                    │
                ┌───────────────────┼───────────────────┐
                ▼                                       ▼

       template <typename T>             typename T::iterator it;
       template <class T>                ─────────  ─────────────
       (interchangeable                  required when reaching
        in this position)                through a template param
                                          to a nested type.

       (without it, compiler assumes the dependent name is a value.)
```

---

## 10. Entraînement

1. Pourquoi `template <class T>` marche-t-il là où `template <typename T>` marche ? *(Ce sont des synonymes dans les listes de paramètres de template.)*
2. Pourquoi `typename T::iterator i;` est-il nécessaire dans un template de fonction, mais pas en dehors ? *(`T` est un paramètre de template ; le compilateur ne peut pas encore savoir si `T::iterator` est un type ou une valeur. `typename` dit « type ».)*
3. Que fait `t.template foo<int>()` que `t.foo<int>()` ne fait pas ? *(Dans un template, `t.foo<int>` pourrait être lu comme `(t.foo) < int`. Le mot-clé `template` force l'interprétation comme appel d'un template membre.)*
4. Pourrais-tu écrire `class T::iterator i;` ? *(Non — `class` sert à déclarer des types classe ou dans les listes de paramètres de template, pas à lever l'ambiguïté des noms dépendants.)*
