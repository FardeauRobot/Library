# `volatile` — « le compilateur n'a pas le droit d'optimiser les lectures/écritures »

> 🇬🇧 [English version](../../../en/cpp/lexique/VOLATILE.md)

> **En bref.** `volatile` dit au compilateur : *« chaque lecture et écriture de cette variable doit toucher la mémoire, dans l'ordre du source — ne la garde pas dans un registre, ne réordonne pas, ne supprime rien. »* C'est pour le **matériel mappé en mémoire** et les **gestionnaires de signaux**, pas pour les threads.

Voir aussi : [`CONST.md`](CONST.md) · [`MUTABLE.md`](MUTABLE.md)

---

## 1. Le problème que résout `volatile`

Le compilateur a le droit d'optimiser comme ceci :

```cpp
int status;
while (status == 0) {
    /* spin */
}
```

devient, après optimisation :

```
   load  r1, [status]   ; load once
.L:                     ;
   test  r1, r1         ; check the register over and over
   jz    .L
```

Si `status` est mis à jour par un gestionnaire de signal, une interruption ou un périphérique mappé en mémoire, le compilateur ne le sait pas — et la boucle ne se termine jamais.

```
                        ┌─────────────────────────┐
   compiler thinks:     │ status doesn't change   │
                        │ between iterations      │
                        └────────────┬────────────┘
                                     │
                                     ▼
                        register-cached forever → infinite loop
```

`volatile int status;` impose :

```
   .L:
   load  r1, [status]   ; reload from memory every iteration
   test  r1, r1
   jz    .L
```

---

## 2. Ce que `volatile` veut vraiment dire

Un accès `volatile` est un **effet de bord**, exactement comme une E/S. Le compilateur :

- Doit effectuer la lecture ou l'écriture à l'endroit du programme source.
- Ne doit pas fusionner plusieurs accès `volatile` en un seul.
- Ne doit pas éliminer des accès dont le résultat n'est pas utilisé.
- Doit garder les accès `volatile` dans l'ordre du source **les uns par rapport aux autres**.

Il ne fait **pas** :

- De synchronisation entre threads.
- De barrière mémoire sur du matériel multicœur (`x86`, `ARM`, etc. ont chacun leurs propres règles d'ordonnancement).
- D'accès atomiques.

---

## 3. Là où `volatile` est correct

### 3.1 E/S mappées en mémoire (embarqué)

```cpp
volatile uint32_t *uart_status = (uint32_t*)0x4000'1000;
volatile uint32_t *uart_data   = (uint32_t*)0x4000'1004;

void send(char c) {
    while ((*uart_status & TX_READY) == 0) {}   // each read MUST hit the device
    *uart_data = c;
}
```

```
        CPU                            device
         │                              │
   load [uart_status]  ──── bus ───►   register reflects current state
         │                              │
   test bit, loop                       │
         │                              │
   store [uart_data] ───── bus ────►   buffered byte, transmitted
```

Sans `volatile`, le compilateur peut :
- Lire `uart_status` une fois et supposer qu'il ne change jamais → attente active infinie.
- Supprimer l'écriture dans `uart_data` s'il ne voit aucun usage ultérieur de la variable.

### 3.2 Gestionnaires de signaux

```cpp
volatile sig_atomic_t stop = 0;

void handler(int) { stop = 1; }

int main() {
    signal(SIGINT, handler);
    while (!stop) { /* work */ }
    return 0;
}
```

`sig_atomic_t` est le seul type que le standard C++ garantit lisible/inscriptible de façon portable par un gestionnaire de signal. `volatile` assure que la boucle principale relit `stop` en mémoire.

### 3.3 Locales autour de `setjmp` / `longjmp`

Une locale écrite entre `setjmp` et `longjmp` et lue après `longjmp` doit être `volatile`, sinon sa valeur est indéfinie.

---

## 4. Là où `volatile` n'est PAS une solution

### 4.1 Le multithreading

`volatile` n'apporte **aucune** synchronisation sur un CPU multicœur moderne.

```cpp
// BROKEN
volatile bool ready = false;
volatile int  data  = 0;

// thread A
data = 42;
ready = true;

// thread B
while (!ready) {}
use(data);   // may still see data == 0
```

Le CPU et le compilateur peuvent réordonner `data = 42` et `ready = true` l'un par rapport à l'autre du point de vue de B. `volatile` n'empêche pas le réordonnancement vis-à-vis des lectures/écritures non volatiles.

```
       core A                 cache coherence              core B
   ┌──────────────┐                                    ┌──────────────┐
   │ data = 42    │                                    │ load ready   │
   │ ready = true │                                    │ load data    │
   └───────┬──────┘                                    └──────────────┘
           │
   the writes can become visible
   to core B in either order
   on most architectures
```

Le bon outil est `std::atomic<T>` (C++11+) ou un mutex. Le C++98 n'a ni l'un ni l'autre de façon portable — utilise `pthread_mutex_t`.

### 4.2 Déclarer « thread-safe » du code qui ne l'est pas

Ajouter `volatile` ne fait rien pour l'atomicité, les situations de concurrence ou l'ordre de visibilité entre threads. C'est un anti-pattern de culte du cargo.

---

## 5. Syntaxe — mêmes règles que `const`

Lis le type de droite à gauche :

```cpp
volatile int  x;             // a volatile int
int volatile  y;             // identical
volatile int *p;             // pointer to a volatile int
int *volatile q;             // volatile pointer to a (regular) int
const volatile int *r;       // pointer to a const volatile int
                             // (e.g., a hardware status register
                             //  that you must reread but can't write)
```

`const volatile` est une combinaison réelle et utile — parfaite pour des registres matériels en lecture seule qui changent sans que ton code n'y soit pour rien.

---

## 6. `volatile` sur une fonction membre

Le miroir de [`const`](CONST.md) — promet que la fonction peut être appelée sur des objets `volatile` :

```cpp
class Sensor {
    int _value;
public:
    int read() volatile { return _value; }     // can be called on volatile Sensor
};

volatile Sensor s;
s.read();         // OK
```

Presque jamais utile dans du code de niveau 42 ; courant dans le code de pilotes.

---

## 7. Vue matérielle — ce que `volatile` produit vraiment

`volatile` n'est **pas une instruction de barrière mémoire**. Le compilateur émet toujours un simple load/store ; il ne peut juste pas le supprimer ni le réordonner par rapport aux autres accès `volatile`.

```
    int n = *p;          int n = *vp;        (vp is volatile int*)
    int m = *p;          int m = *vp;
    
    optimizer:           optimizer:
    one load             two loads — required
```

Sur x86, ça s'aligne sur le modèle mémoire à cohérence de cache : l'instruction de chargement *verra* une valeur écrite auparavant par un autre cœur, mais l'ordre entre des emplacements sans rapport n'est pas garanti sans instructions de barrière (`mfence`, `lfence`, `sfence`).

---

## 8. Astuces et techniques

### 8.1 Pilotes — enveloppe les registres dans une struct

```cpp
struct UartRegs {
    volatile uint32_t status;
    volatile uint32_t data;
    volatile uint32_t control;
};

UartRegs *uart = reinterpret_cast<UartRegs*>(0x4000'1000);
uart->data = 'A';
```

Plus propre que des pointeurs nus, et `volatile` se propage à chaque accès membre.

### 8.2 N'utilise pas `volatile` pour « je veux que la valeur soit relue pour le débogage »

Compile plutôt avec `-O0`. `volatile` part en production ; « ça fait marcher mon point d'arrêt » n'est pas une vraie raison.

### 8.3 `volatile` et `const_cast`

Tu peux faire `const_cast<volatile T*>(p)` et `const_cast<T*>(vp)` — mêmes règles, qualificateur différent. Ne le fais pas à la légère ; tu arraches un contrat.

### 8.4 Les atomiques le remplacent pour les threads — complètement

```cpp
// C++11+, the right tool:
std::atomic<bool> ready(false);
std::atomic<int>  data(0);
```

Les atomiques te donnent à la fois la garantie « ne pas optimiser » **et** l'ordonnancement mémoire. `volatile` ne donne que la première.

---

## 9. La réalité de 42

Dans les modules CPP de 42, tu n'as presque jamais besoin de `volatile`. Il apparaît dans :

- Les cours d'embarqué (pas les CPP de 42).
- Le dialogue avec des gestionnaires de signaux au niveau OS (pas les CPP de 42).
- Du code copié par culte du cargo que tu devrais réécrire sans lui.

Mais tu le **verras** dans des questions d'entretien et des bases de code de niveau senior — sois prêt à expliquer *exactement* ce qu'il fait et ce qu'il ne fait pas.

---

## 10. Résumé visuel

```
                ┌─────────────────────────────────────┐
                │   "every access hits memory"        │
                │       (compiler can't optimize      │
                │        reads/writes away)           │
                └────────────────────┬────────────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              ▼                      ▼                      ▼
   memory-mapped I/O        signal handlers        setjmp/longjmp locals
   (UART, GPIO,             (sig_atomic_t flag)    (preserve across long jump)
    DMA registers)
              │                      │                      │
              └─────── all single-threaded patterns ────────┘
                                     │
                                     ▼
                           NOT a synchronization tool.
                            Use std::atomic / mutex
                            for cross-thread visibility.
```

---

## 11. Entraînement

1. `volatile int x; x = 1; x = 2; x = 3;` produira-t-il trois écritures dans l'assembleur ? *(Oui — le compilateur doit émettre chaque effet de bord.)*
2. Pourquoi une boucle d'attente active sur un drapeau non volatile peut-elle bloquer en `-O2` ? *(Le compilateur sort le chargement de la boucle et garde la valeur initiale dans un registre pour toujours.)*
3. Pourquoi `volatile std::atomic<int>` est-il redondant sur x86_64 ? *(L'atomique fournit déjà toutes les garanties de `volatile`, et plus — ordonnancement, atomicité. `volatile` n'ajoute aucune sémantique utile par-dessus.)*
