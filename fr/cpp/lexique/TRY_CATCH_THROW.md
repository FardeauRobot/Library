# `try` / `catch` / `throw` — la gestion des exceptions

> 🇬🇧 [English version](../../../en/cpp/lexique/TRY_CATCH_THROW.md)

> **En bref.** `throw` lève une exception (une valeur porteuse d'informations sur l'erreur) ; `try` délimite un bloc où des exceptions peuvent être levées ; `catch` liste des gestionnaires qui correspondent à des types d'exceptions. Le runtime remonte la pile d'appels — en détruisant les objets en portée (déroulement de la pile) — jusqu'à trouver un catch correspondant. Présentation détaillée dans [`ERROR_MANAGEMENT.md`](../notions/io-errors/ERROR_MANAGEMENT.md).

Voir aussi : [`ERROR_MANAGEMENT.md`](../notions/io-errors/ERROR_MANAGEMENT.md) · [`MEMORY.md`](../notions/fundamentals/MEMORY.md) · [`ORTHODOX_CANONICAL_FORM.md`](../notions/oop/ORTHODOX_CANONICAL_FORM.md)

---

## 1. La forme

```cpp
try {
    // code that may throw
    if (problem)
        throw std::runtime_error("something broke");
}
catch (const std::runtime_error &e) {
    std::cerr << "runtime error: " << e.what() << '\n';
}
catch (const std::exception &e) {
    std::cerr << "other exception: " << e.what() << '\n';
}
catch (...) {
    std::cerr << "totally unknown error\n";
}
```

Trois morceaux :

```
   try     "I'm worried something below me might throw."
   throw   "Something is wrong; abort this code path with this error."
   catch   "If something below me threw a matching type, I'll handle it."
```

---

## 2. Le flot de contrôle — le déroulement de la pile

Quand `throw` s'exécute :

```
   1. The thrown object is constructed (it's a real value, copied/moved into a runtime-managed slot).
   2. The current function aborts at the throw point.
   3. Local objects in scope are destroyed in reverse order — destructors run.
   4. Control returns to the caller, which also unwinds — destructors run there too.
   5. Continue up the stack until a matching catch is found.
   6. If no match — std::terminate is called → program ends.
```

```
                 throw point
   ┌───────────────────────────────────────────────┐
   │ caller A    locals: F1 F2                      │
   │  ┌─────────────────────────────────────────┐  │
   │  │ caller B    locals: G1                  │  │
   │  │  ┌────────────────────────────────────┐ │  │
   │  │  │ caller C    locals: H1 H2 H3       │ │  │
   │  │  │   throw expr;       ◄───── here    │ │  │
   │  │  └────────────────────────────────────┘ │  │
   │  │  destructors: ~H3, ~H2, ~H1 (reverse)   │  │
   │  └─────────────────────────────────────────┘  │
   │  destructors: ~G1                              │
   │                                                │
   │  ◄── catch found here? handle.                 │
   │      no? continue → caller A's destructors,    │
   │      then up to its caller, etc.               │
   └───────────────────────────────────────────────┘
```

C'est le **déroulement de la pile**. Le RAII (des ressources possédées par des objets de pile munis de destructeurs) brille ici — tes descripteurs de fichiers, verrous de mutex, allocations se nettoient tous automatiquement.

---

## 3. Que peut-on lancer ?

**N'importe quoi.** Tout objet copiable.

```cpp
throw 42;                              // an int — please don't
throw "hello";                         // const char * — please don't
throw std::string("oops");             // a string — please don't
throw std::runtime_error("bad input"); // ✓ exception class — yes
```

Convention : lance des types dérivés de `std::exception`, ce qui garantit une méthode `what()` :

```cpp
class std::exception {
public:
    virtual const char* what() const throw();
};
```

La bibliothèque standard fournit :

```
   std::exception
       ├── std::logic_error
       │       ├── std::invalid_argument
       │       ├── std::domain_error
       │       ├── std::length_error
       │       └── std::out_of_range
       ├── std::runtime_error
       │       ├── std::range_error
       │       ├── std::overflow_error
       │       └── std::underflow_error
       └── std::bad_alloc, std::bad_cast, std::bad_typeid, ...
```

Dans les modules 42, tu feras typiquement :

```cpp
class MyClass {
public:
    class MyException : public std::exception {
    public:
        const char *what() const throw() { return "MyClass error"; }
    };
};

if (bad)
    throw MyClass::MyException();
```

Une classe d'exception imbriquée dans la classe qui lance. Le schéma standard de la norme 42.

---

## 4. La correspondance des catch

Les catch sont essayés dans l'ordre. Le premier dont le type est implicitement convertible depuis l'objet lancé l'emporte.

```cpp
try { throw std::out_of_range("x"); }
catch (const std::logic_error& e)  { /* matches — out_of_range derives from logic_error */ }
catch (const std::exception&  e)  { /* never reached, even though it would also match */ }
```

Donc **liste d'abord les types spécifiques, puis les types généraux**. L'ordre compte.

### `catch (...)` — tout attraper

```cpp
catch (...) {
    // catches anything not caught above; you can't inspect the exception object here
}
```

Avec parcimonie — en général comme nettoyage de dernier recours, souvent suivi immédiatement de `throw;` pour relancer :

```cpp
try { risky(); }
catch (...) {
    cleanup();
    throw;            // re-throw the current exception, preserving its type
}
```

### Attrape par référence — presque toujours

```cpp
catch (const std::exception& e)    // ✓ — reference, no slicing
catch (std::exception e)           // ✗ — by value, slices any derived class
```

Si tu attrapes par valeur, les parties dérivées de l'objet exception sont tranchées — le même problème que le polymorphisme avec une sémantique de valeur. **Attrape toujours par référence const** les exceptions de type classe.

---

## 5. Vue matérielle/exécution — ce que coûtent les exceptions

La gestion des exceptions C++ dans les compilateurs modernes (gcc/clang) utilise un **déroulement à base de tables** (aussi appelé exceptions à coût nul sur le chemin heureux) :

```
   compiler emits, alongside each function:
     • the function's machine code (.text)
     • an unwind table (.eh_frame)
       ─ describes how to find frame pointers and destructors
         at every instruction in the function

   no try → no instructions added to the function body
   no throw → no runtime cost
   throw → runtime walks .eh_frame, runs destructors, transfers to handler
```

Conséquences clés :

- **Le chemin sans lancer n'a aucun surcoût** sur x86_64 moderne.
- **Lancer coûte cher** — le runtime doit chercher dans les tables, exécuter les destructeurs, mettre en place le contexte du gestionnaire. Des centaines de cycles au minimum, souvent des microsecondes.
- **La taille du binaire augmente** — les tables eh ne sont pas gratuites.

N'utilise pas les exceptions pour le flot de contrôle. Utilise-les pour de vraies conditions exceptionnelles.

---

## 6. Spécifications d'exceptions (C++98 seulement — dépréciées, puis supprimées)

```cpp
void f() throw();              // C++98: promises NOT to throw
void g() throw(std::exception); // C++98: promises to only throw types derived from std::exception
```

Si une fonction lance quelque chose qu'elle n'a pas déclaré, `std::unexpected` est appelée → appelle généralement `std::terminate`.

En pratique :
- `throw()` se voit beaucoup, surtout sur les destructeurs.
- Les spécifications à liste de types (`throw(X, Y)`) étaient rarement utilisées et ont été supprimées en C++17.

La norme 42 n'impose pas les spécifications d'exceptions, mais tu les verras sur `what()` :

```cpp
class MyEx : public std::exception {
public:
    virtual const char* what() const throw() { return "..."; }
};
```

Le `throw()` après `const` déclare que ce `what()` ne lance pas.

Le C++11 a déprécié `throw()` au profit de `noexcept`. Pas à 42.

---

## 7. Garanties de sûreté face aux exceptions

Quand tu conçois des classes susceptibles d'être impliquées avec du code qui lance :

| Niveau | Promesse |
|---|---|
| **Sans lancer** | La fonction ne lance jamais. Obligatoire pour les destructeurs et `swap`. |
| **Forte** | Soit la fonction réussit, soit l'état du programme est inchangé (transactionnel). |
| **De base** | La fonction peut échouer, mais aucune ressource ne fuit et les invariants tiennent. |
| **Aucune** | Plus rien n'est garanti. |

On obtient le niveau « de base » par le RAII — posséder les ressources via des objets dont les destructeurs nettoient automatiquement. On obtient le niveau « fort » avec l'**idiome copie-et-échange** (construire le nouvel état à côté, échanger en cas de succès).

```cpp
// strong-exception-safe operator=
MyClass& operator=(MyClass other) {        // copy made; if it throws, original untouched
    swap(*this, other);                     // no-throw swap
    return *this;
}                                           // 'other' destructs, cleaning up old data
```

---

## 8. Les destructeurs ne doivent pas lancer

```cpp
class C {
public:
    ~C() {
        if (problem()) throw std::runtime_error("nope");   // BAD
    }
};
```

Si le destructeur s'exécute pendant un déroulement de pile (en train de gérer une autre exception), lancer une *seconde* exception appelle `std::terminate`. Irrécupérable.

Règle : **les destructeurs ne doivent pas laisser les exceptions se propager.** Soit ne lance pas, soit attrape en interne :

```cpp
~C() {
    try { cleanup(); }
    catch (...) { /* swallow */ }
}
```

---

## 9. Astuces et techniques

### 9.1 Lance par valeur, attrape par référence

```cpp
throw MyException();                // construct and throw a temporary
catch (const MyException& e)        // bind by const reference
```

### 9.2 Hérite de `std::exception`

Fournis toujours un `what()` qui renvoie un message utile. Les outils (débogueurs, journaux) s'y attendent.

### 9.3 Utilise les exceptions pour les conditions **exceptionnelles**

Pour des choses comme « l'utilisateur a tapé une mauvaise commande » dans ton phonebook, `if (badInput) printError()` suffit — pas besoin d'exceptions. Réserve-les aux situations où le code local ne peut vraiment pas continuer et où l'appelant doit être informé.

### 9.4 Pas de `catch (...)` qui ne fait rien

Avaler les exceptions en silence cache des bugs. Au minimum, journalise :

```cpp
catch (...) {
    std::cerr << "unknown error caught and ignored\n";
}
```

Ou relance.

### 9.5 Relance avec un `throw;` nu

```cpp
catch (const std::exception& e) {
    log(e.what());
    throw;             // preserves the exception type and content
}
```

`throw e;` trancherait si `e` est du type de base — ne copiant que la partie de base. Un `throw;` nu relance l'original.

### 9.6 Le bloc try de fonction — gérer les exceptions du constructeur

```cpp
class C {
    int *_data;
public:
    C(int n) try : _data(new int[n]) {
        // body...
    }
    catch (...) {
        // can clean up here, but cannot suppress; ctor throw always propagates
    }
};
```

Surtout utilisé pour les exceptions lancées depuis la liste d'initialisation des membres. Usage de niche.

### 9.7 Les blocs `try` ont leur propre portée

Les variables déclarées dans `try { … }` ne sont pas visibles après le bloc :

```cpp
try {
    int x = 5;
}
std::cout << x;        // ERROR — x out of scope
```

Si tu as besoin d'une valeur issue d'un bloc try, déclare-la à l'extérieur.

---

## 10. Erreurs courantes

| Erreur | Cause | Correction |
|---|---|---|
| `terminate called after throwing an instance of …` | Exception lancée mais jamais attrapée | Ajoute un `catch` correspondant, ou corrige le bug |
| Tranchage dans `catch (Base e)` | Attrapée par valeur | Attrape par `const Base&` |
| `std::terminate` pendant le nettoyage | Un destructeur a lancé pendant le déroulement | Ne lance pas depuis un destructeur |
| Fuite mémoire après une exception | `new` manuel sans enveloppe RAII | Utilise des objets de pile / pointeurs intelligents / le RAII |
| Ordre des catch inefficace | Catch plus général placé avant un plus spécifique | Réordonne : spécifique d'abord, général ensuite |

---

## 11. Résumé visuel

```
              ┌─────────────────────────────────────────┐
              │   try {                                  │
              │       throw X();   ← raises an exception │
              │   }                                       │
              │   catch (const X& e) { ... }              │
              │   catch (const std::exception& e) { ... } │
              │   catch (...) { ... }                     │
              └────────────────────┬────────────────────┘
                                   │
                                   ▼
              throw causes:
                1. construct exception object
                2. unwind stack — destructors run
                3. find matching catch (specific to general)
                4. transfer control to that catch
                5. no match? std::terminate.

              cost:
                non-throwing path: ~zero on modern x86_64
                throw: hundreds of cycles + destructor work
                binary size: +eh_frame tables

              rules of thumb:
                - throw classes derived from std::exception
                - throw by value, catch by const reference
                - destructors never throw
                - use for exceptional conditions, not control flow
                - RAII makes exception safety almost automatic
```

---

## 12. Entraînement

1. Que se passe-t-il si une exception lancée ne correspond à aucun `catch` ? *(`std::terminate` est appelée → le programme se termine ; aucun destructeur ne s'exécute au-delà de ce que le déroulement avait déjà couvert.)*
2. Pourquoi les destructeurs ne doivent-ils pas lancer ? *(Si un déroulement est déjà en cours pour une autre exception, deux exceptions simultanées provoquent `std::terminate`.)*
3. Pourquoi `catch (const std::exception&)` vaut-il mieux que `catch (std::exception)` ? *(Le passage par valeur tranche l'objet exception — les parties dérivées (y compris la vraie redéfinition de `what()`) sont perdues.)*
4. Quel est le coût à l'exécution d'un `try { ... }` si aucune exception n'est lancée ? *(Pratiquement nul avec les implémentations à déroulement par tables — gcc/clang sur x86_64.)*
