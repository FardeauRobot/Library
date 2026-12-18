# `template` — du code qui écrit du code

> 🇬🇧 [English version](../../../en/cpp/lexique/TEMPLATE.md)

> **En bref.** Un template est une **recette** de fonction ou de classe. Le compilateur en tamponne une version concrète (une *instanciation*) pour chaque type ou valeur que le programme utilise vraiment. Le mot-clé `template` introduit une liste de paramètres — types ou constantes — dont dépend la recette.

Voir aussi : [`TYPENAME.md`](TYPENAME.md) · [`TEMPLATES.md`](../notions/advanced/TEMPLATES.md) · [`STL.md`](../notions/advanced/STL.md)

---

## 1. La forme

```cpp
template <typename T>
T max(T a, T b) {
    return (a > b) ? a : b;
}
```

`template <typename T>` dit : *« cette fonction a un paramètre de type nommé `T` ; instancie-la selon les besoins »*.

Utilisation :

```cpp
max<int>(3, 5);          // explicit:   T = int
max(3, 5);               // deduced:    T = int
max(3.14, 2.71);         // deduced:    T = double
max(std::string("a"), std::string("b"));  // T = std::string
```

Le compilateur **émet un corps de fonction distinct** pour chaque `T` réellement utilisé. Appeler `max<int>` et `max<double>` produit deux symboles de fonction distincts dans le binaire.

```
   source:                              binary:
   template <typename T> max(T,T)       max<int>(int,int)
                                        max<double>(double,double)
                                        max<std::string>(...)   ← only the ones called
```

C'est la **monomorphisation** — source générique, code spécifique.

---

## 2. Deux sortes de paramètres de template

### 2.1 Paramètre de type

```cpp
template <typename T>      // 'typename' or 'class' — same thing for type params
template <class T>         // identical
```

`T` est un emplacement pour n'importe quel type fourni par l'appelant.

### 2.2 Paramètre non-type (une valeur, qui doit être une constante de compilation)

```cpp
template <int N>
class FixedArray {
    int _data[N];
};

FixedArray<10> a;          // N = 10
FixedArray<20> b;          // N = 20 — DIFFERENT type from FixedArray<10>
```

Sortes de paramètres non-type autorisées en C++98 : entiers (int, char, etc.), enums, pointeurs/références vers des objets à liaison externe, pointeurs sur membres. **Pas** les flottants ni les objets quelconques.

### 2.3 Les mélanger

```cpp
template <typename T, int N>
class Buffer {
    T _data[N];
};

Buffer<int, 100>    bi;
Buffer<double, 50>  bd;
```

---

## 3. Templates de fonctions

```cpp
template <typename T>
void swap(T& a, T& b) {
    T tmp = a;
    a = b;
    b = tmp;
}
```

Trois choses se passent quand tu appelles `swap(x, y)` :

```
   1. argument deduction:  T = decltype(x) (with array-to-pointer, etc., decay rules)
   2. instantiation:       compiler emits swap<T>'s body
   3. type checking:       does T support copy and assignment? if not → compile error
```

Une erreur de compilation issue d'une instanciation de template ressemble à :

```
   error: no match for 'operator>' (operand types are 'X' and 'X')
   note:  in instantiation of 'T max(T, T) [with T = X]'
```

Lis-les **par le bas** — trouve le code utilisateur qui a déclenché l'instanciation, puis remonte pour voir ce que le compilateur voulait vraiment.

### 3.1 Instanciation explicite

```cpp
max<int>(3.14, 2.71);    // forces T = int; argument 3.14 converted to int (truncated to 3)
```

Utilise-la quand la déduction choisirait un mauvais type, ou quand les arguments diffèrent.

### 3.2 Les subtilités de la déduction

```cpp
template <typename T>
void f(T value);

f(42);          // T = int
f("hi");        // T = const char*
f<int>("hi");   // T = int explicitly; "hi" doesn't convert → ERROR

template <typename T>
void g(T &ref);

int x;
g(x);           // T = int; ref is int&
const int y = 5;
g(y);           // T = const int; ref is const int&
```

La déduction par référence conserve les qualificateurs cv ; la déduction par valeur retire le `const` de premier niveau.

---

## 4. Templates de classes

```cpp
template <typename T>
class Stack {
    T   _data[100];
    int _top;
public:
    Stack() : _top(0) {}
    void push(const T& x) { _data[_top++] = x; }
    T    pop()            { return _data[--_top]; }
    bool empty() const    { return _top == 0; }
};

Stack<int>          si;
Stack<std::string>  ss;
```

`Stack<int>` et `Stack<std::string>` sont des types entièrement distincts. Pareil pour toute différence d'arguments de template.

### 4.1 Les fonctions membres sont aussi des templates

Quand tu les définis hors de la classe, tu dois répéter la clause `template` :

```cpp
template <typename T>
void Stack<T>::push(const T& x) {
    _data[_top++] = x;
}
```

`Stack<T>::` rattache le membre au template ; le `template <typename T>` en tête réintroduit `T` pour cette portée.

### 4.2 Tout dans le header

Les templates sont **presque toujours définis entièrement dans les headers**. La raison : l'instanciation a lieu dans l'unité de traduction qui *utilise* le template, et elle a besoin du corps complet, pas seulement d'une déclaration. Mettre le corps dans un `.cpp` marche pour une UT mais casse pour les autres.

Le schéma de la norme 42 :

```cpp
// Stack.hpp
template <typename T>
class Stack {
public:
    void push(const T& x);
};

template <typename T>
void Stack<T>::push(const T& x) {
    // ...
}

// (no Stack.cpp)
```

Ou définis tout dans le corps de la classe. Les deux conviennent.

---

## 5. Spécialisation

Tu peux écrire une implémentation différente pour un type précis :

```cpp
template <typename T>
struct Printer {
    static void print(const T& x) { std::cout << x; }
};

template <>                                  // explicit specialization
struct Printer<bool> {
    static void print(const bool& x) {
        std::cout << (x ? "true" : "false");
    }
};

Printer<int>::print(42);            // 42
Printer<bool>::print(true);         // true (not "1")
```

Le compilateur choisit la version correspondante la plus spécialisée.

Spécialisation partielle (templates de classes seulement — les templates de fonctions ne peuvent pas être partiellement spécialisés en C++) :

```cpp
template <typename T> struct IsPointer        { static const bool value = false; };
template <typename T> struct IsPointer<T*>    { static const bool value = true;  };

IsPointer<int>::value;     // false
IsPointer<int*>::value;    // true
```

Très utilisé dans les traits de type (par ex. `std::is_pointer`).

---

## 6. Vue matérielle/compilation — le coût des templates

### 6.1 À la compilation

Les templates sont lents à compiler parce que :
- Le compilateur doit analyser le corps du template deux fois — une fois à la définition (vérification syntaxique) et une fois par instanciation (vérification sémantique).
- Chaque UT qui utilise une instanciation la réanalyse et la ré-instancie.
- Les grosses bibliothèques génériques (par ex. Eigen, Boost) explosent en de nombreuses instanciations internes.

Remèdes : headers précompilés, `extern template` (C++11), garder les templates simples.

### 6.2 À l'exécution

Coût nul. Le code instancié est exactement aussi rapide qu'une version spécifique écrite à la main. Souvent *plus rapide* que le polymorphisme à l'exécution (pas de vtable, plus d'occasions d'insertion en ligne).

### 6.3 Taille du binaire

Chaque instanciation utilisée apporte son propre code machine :

```
   Stack<int>::push    ─┐
   Stack<int>::pop      ├──── three full sets of methods in the binary
   Stack<int>::empty    │
                        │
   Stack<string>::push  ─┐
   Stack<string>::pop    ├──── another full set
   Stack<string>::empty  │
```

Les binaires grossissent si tu instancies beaucoup. L'éditeur de liens dédoublonne les instanciations identiques entre UT (tu n'as donc pas cinq copies de `Stack<int>::push`), mais des types distincts portent chacun la leur.

---

## 7. Le mot-clé `typename` dans les templates

Quand tu as un *nom dépendant* (un nom dont le sens dépend d'un paramètre de template), le compilateur ne sait pas si c'est un type ou une valeur. Tu dois le lui dire :

```cpp
template <typename T>
void f() {
    typename T::iterator it;        // 'typename' tells compiler: T::iterator is a type
}
```

Voir [`TYPENAME.md`](TYPENAME.md).

---

## 8. Astuces et techniques

### 8.1 Tout dans le header, c'est la norme

Définis les fonctions templates et les membres des templates de classes dans le header. N'essaie pas de les répartir entre `.hpp/.cpp` — les instanciations des autres UT ne trouveront pas les définitions.

### 8.2 SFINAE et `enable_if` (le C++98 l'a via `std::enable_if<bool, T>::type` — mais à peine utile avant le C++11)

« Substitution Failure Is Not An Error » : un template qui échoue à s'instancier ne provoque pas d'erreur s'il existe un autre candidat qui marche. Très utilisé en programmation générique moderne. Hors du périmètre de 42.

### 8.3 Garde le minimum de paramètres

Un template avec cinq paramètres de type et trois paramètres non-type est difficile à instancier correctement. Les paramètres de template avec argument par défaut (seulement sur les templates de classes en C++98) aident :

```cpp
template <typename T, int N = 10>
class Buffer { /* ... */ };

Buffer<int> b;        // N defaulted to 10
Buffer<int, 20> c;
```

### 8.4 Forcer l'instanciation quand il te faut un symbole

```cpp
template class Stack<int>;       // explicit instantiation — forces the compiler
                                  // to generate all of Stack<int>'s code in this TU
```

Utile dans certaines conceptions de bibliothèques, mais rare à 42.

### 8.5 Les erreurs de compilation sont verbeuses

Une seule mauvaise instanciation produit souvent cinquante lignes d'erreur. Lis la **première** erreur et la ligne qui dit `in instantiation of …` — c'est ton site d'appel.

### 8.6 Les templates sont typés « canard »

```cpp
template <typename T>
T add(T a, T b) { return a + b; }
```

`T` n'a besoin d'être déclaré nulle part ; ce que tu passes doit juste supporter `+`. Sinon, tu obtiens une erreur de compilation depuis l'intérieur du corps du template — à l'endroit du `+`.

C'est de la programmation « à concepts implicites ». Les concepts du C++20 la rendent explicite ; en C++98, tu écris de la documentation.

### 8.7 Ne te bats pas contre le système de types

Si `T` peut être quelque chose pour lequel `+` ne marche pas, tu auras des erreurs de compilation quand quelqu'un l'essaiera avec un type inadapté. Accepte-le, documente les exigences, ou restreins le template à des types connus via la spécialisation.

---

## 9. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `undefined reference to Stack<int>::push()` (éditeur de liens) | Corps du template dans un `.cpp` invisible pour l'UT utilisatrice | Déplace les définitions dans le header |
| `'iterator' in 'class T' does not name a type` | `typename` oublié devant un nom dépendant | Préfixe par `typename` : `typename T::iterator it;` |
| `template argument deduction failed` | Les arguments ne correspondent pas de façon unique à la signature du template | Fournis des arguments de template explicites, ou corrige l'appel |
| `instantiation depth exceeds maximum` | Template récursif qui ne se termine pas | Ajoute une spécialisation de cas de base |
| Compilations d'une heure | Métaprogrammation template lourde | Réduis la profondeur ; mets en cache les instanciations ; utilise des headers précompilés |

---

## 10. Résumé visuel

```
              ┌────────────────────────────────────────────┐
              │  template <typename T>                      │
              │  T max(T a, T b) { return a > b ? a : b; } │
              └──────────────────┬─────────────────────────┘
                                 │
                                 │   compiler emits one body per
                                 │   distinct T actually used:
                                 ▼
              ┌──────────────────────────────────────────┐
              │   max<int>(int, int)        ← in binary  │
              │   max<double>(double, …)    ← in binary  │
              │   max<std::string>(…)       ← in binary  │
              └──────────────────────────────────────────┘

              parameters:   typename T          (a type)
                            class T             (same)
                            int N               (a non-type — value)

              specializations:   template <> struct X<T>{} (full)
                                 template <T> struct X<T*>{} (partial, classes only)

              header-only is the rule. compile-time cost: high.
              runtime cost: zero. binary size: grows per instantiation.
```

---

## 11. Entraînement

1. Pourquoi les templates sont-ils presque toujours définis dans les headers ? *(L'instanciation a besoin du corps complet dans chaque UT qui l'utilise ; une définition dans un `.cpp` séparé n'est pas visible au site d'appel.)*
2. Quelle différence entre `class T` et `typename T` dans la liste des paramètres de template ? *(Aucune — les deux introduisent un paramètre de type.)*
3. Quelle différence entre `Stack<int>` et `Stack<int>` instanciés dans deux UT ? *(C'est le même type. L'éditeur de liens dédoublonne le code ; les deux UT voient un seul symbole par membre.)*
4. Pourquoi les templates de fonctions ne peuvent-ils pas être partiellement spécialisés ? *(Choix de conception du C++98 — la surcharge couvre la plupart des cas ; la spécialisation partielle ne marche que pour les templates de classes.)*
