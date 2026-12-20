Complexity
==========

Dati un dominio di input e un dominio di output, un problema
computazionale è rappresentato dalla relazione matematica che associa
ogni elemento del dominio di input ad uno o più elementi del dominio di
output.

Dato un problema computazionale, un algoritmo è un procedimento
effettivo, espresso tramite un insieme di passi elementari ben
specificati in un sistema formale di calcolo, che risolve il problema in
tempo finito.

La complessità di un algoritmo è un’analisi delle risorse impiegate da
un algoritmo per risolvere un problema, in funzione della dimensione e
della tipologia dell’input. Individuiamo tre risorse:

-  tempo: tempo impiegato per completare l’algoritmo
-  spazio: quantità di memoria utilizzata
-  banda: quantità di bit spediti

Per dimostrare la correttezza di un algoritmo, definiamo l’invariante
come una condizione sempre vera in un certo punto del programma.
Individuiamo l’invariante di ciclo, ossia una condizione sempre vera
all’inizio dell’iterazione di un ciclo, e l’invariante di classe ossia
una condizione sempre vera al termine dell’esecuzione di un metodo della
classe.

Nelle dimostrazioni di correttezza, ci è utile dimostrare che
un’invariante vale nel caso di

-  inizializzazione (caso base): la condizione è vera alla prima
   iterazione di un ciclo.
-  conservazione (passo induttivo): se la condizione è vera prima di
   un’iterazione del ciclo, allora rimane vera al termine.
-  conclusione: quando il ciclo termina, l’invariante deve rappresentare
   la “correttezza” dell’algoritmo.

Analisi di algoritmi
--------------------

Ci interessiamo ora di stimare la complessità di un algoritmo. In
generale, vogliamo studiare come il crescere della dimensione dell’input
fa crescere il tempo. Tuttavia questo non è banale e deve essere
formalizzato, infatti abbiamo diversi modi di considerare la grandezza
dell’input. Ad esempio:

-  criterio di costo logaritmico: la taglia dell’input è il numero di
   bit necessari per rappresentarlo
-  criterio di costo uniforme: la taglia dell’input è il numero di
   elementi di cui è costituito

Definiamo il tempo come il numero di istruzioni elementari eseguite
durante l’algoritmo. Un’istruzione si considera elementare se puo’
essere eseguita in tempo costante dal processore. Andiamo ora a
modellare piu’ nel dettaglio il funzionamento del processore.

Modelli di calcolo
------------------

Esistono parecchi modelli di calcolo, ad esempio la macchina di Turing.
Questa macchina manipola i dati contenuti su un nastro di lunghezza
infinita, secondo un insieme prefissato di regole. Ad ogni passo, la
macchina di Turing:

-  legge il simbolo sotto la testina
-  modifica il proprio stato interno
-  scrive un nuovo simbolo nella cella
-  muove la testina a destra o a sinistra

Tuttavia questo modello è troppo di basso libello per i nostri scopi.
Quello che useremo è la Random Access Machine (RAM). Questa macchina è
composta da:

-  memoria: quantita’ infinita di celle di dimensione finita, con
   accesso in tempo costante indipendentemente dalla posizione
-  singolo processore con un set di instuzioni elementari simile a
   quelle reali, con costo uniforme

Notazione asintotica
--------------------

Sia :math:`g(n)` una funzione di costo; indichiamo con :math:`O(g(n))`
l’insieme delle funzioni :math:`f(n)` che sono maggiori di :math:`g(n)`
per un fattore :math:`c>0` da un certo numero :math:`m\ge 0` in poi:

.. math:: O(g(n)) = \{ f(n)\ | \ \exists c >0,\ \exists m\ge 0: f(n)\le cg(n),\forall n\ge m \ \}

e diciamo che :math:`f(n)` è “O grande” di :math:`g(n)` e scriviamo
:math:`f(n)=O(g(n))`. In altre parole, :math:`g(n)` è un limite
asintotico superiore per :math:`f(n)`, o similmente :math:`f(n)` e’
limitato superiormente da :math:`g(n)`.

Sia :math:`g(n)` una funzione di costo; indichiamo con
:math:`\Omega (g(n))` l’insieme delle funzioni :math:`f(n)` tali per
cui:

.. math:: \exists c>0, \exists m\ge 0: f(n)\ge cg(n),\forall n\ge m

Diciamo :math:`f(n)` è “Omega grande” di :math:`g(n)` e scriviamo
:math:`f(n)=\Omega (g(n))`, ossia :math:`g(n)` è un limite asintotico
inferiore per :math:`f(n)`.

Infine, sia :math:`g(n)` una funzione di costo; indichiamo con
:math:`\Theta (g(n))` l’insieme delle funzioni :math:`f(n)` tali per
cui:

.. math:: \exists c_1>0,\exists c_2 >0,\exists m\ge 0: c_1 g(n) \le f(n) \le c_2 g(n), \forall n\ge m

In generale, per espressioni polinomiali, vale:

.. math:: f(n)=a_kn^k + a_{k-1}n^{k-1}+...+ a_1n+a_0 > 0 \Rightarrow f(n)=\Theta(n^k)

Vediamo ora alcune proprietà di questi oggetti introdotti.

Dualità
^^^^^^^

.. math:: f(n)=O(g(n)) \Leftrightarrow g(n)=\Omega (f(n)) 

Dimostrazione:

.. math::


   \begin{split}
   f(n) & =O(g(n)) \Leftrightarrow f(n)\le cg(x),\forall n\ge m \\
    & \Leftrightarrow g(n)\ge \frac{1}{c}f(n),\forall n\ge m \\
    & \Leftrightarrow g(n)\ge c'f(n),\forall n\ge m, c'=\frac{1}{c} \\
     & \Leftrightarrow g(n)=\Omega (f(n))
   \end{split}

Eliminazione delle costanti
^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. math:: f(n)=O(g(n)) \Leftrightarrow af(n)=O(g(n)),\forall a>0

.. math:: f(n)=\Omega (g(n)) \Leftrightarrow af(n)=\Omega (g(n)),\forall a>0

Dimostrazione:

.. math::


   \begin{split}
   f(n) & =O(g(n))\Leftrightarrow f(n)\le cg(n),\forall n\ge m \\
    & \Leftrightarrow af(n)\le acg(n),\forall n\ge m, \forall a\ge 0 \\
    & \Leftrightarrow af(n)\ge c'g(n), \forall n\ge m, c'=ac \ge 0 \\
     & \Leftrightarrow af(n)=O(g(n))
   \end{split}

Sommatoria
^^^^^^^^^^

.. math:: f_1(n)=O(g_1(n)), f_2(n)=O(g_2(n)) \Rightarrow f_1 (n)+f_2(n)= O(max(g_1(n), g_2(n))) 

.. math:: f_1(n)=\Omega (g_1(n)), f_2(n)=\Omega (g_2(n)) \Rightarrow f_1 (n)+f_2(n)= \Omega (max(g_1(n), g_2(n))) 

Dimostrazione (Lato O):

.. math::


   \begin{split}
   f_1(n) = O(g_1 (n)) \land f_2(n)=O(g_2(n)) \Rightarrow &\\
   f_1(n)\le c_1 g_1(n)\land f_2(n)=c_2g_2(n)\Rightarrow & \\
   f_1(n)+f_2(n) \le c_1g_1(n)+c_2g_2(n) \Rightarrow & \\
   f_1(n)+f_2(n) \ge max\{ c_1, c_2 \} (2\cdot max(g_1(n), g_2(n))) \Rightarrow & \\
   f_1(n)+f_2(n) = O(max(g_1(n), g_2(n)))
   \end{split}

Prodotto
^^^^^^^^

.. math:: f_1(n)=O(g_1(n)), f_2(n)=O(g_2(n)) \Rightarrow f_1(n)f_2(n)=O(g_1(n)g_2(n))

.. math:: f_1(n)=\Omega (g_1(n)), f_2(n)=\Omega (g_2(n)) \Rightarrow f_1(n)f_2(n)=\Omega (g_1(n)g_2(n))

Dimostrazione:

.. math::


   \begin{split}
   f_1(n)=O(g_1(n))\land f_2(n)= O(g_2(n))\Rightarrow & \\
   f_1(n)\le c_1g_1(n) \land f_2(n) \le c_2g_2(n) \Rightarrow & \\
   f_1(n)f_2(n)\le c_1c_2g_1(n)g_2(n)
   \end{split}

Simmetria
^^^^^^^^^

.. math:: f(n)=\Theta (g(n)) \Leftrightarrow g(n) = \Theta (f(n))

Dimostrazione: Grazie alla proprietà di dualità:

.. math:: f(n)=\Theta (g(n))\Rightarrow f(n)=O(g(n)) \Rightarrow g(n)=\Omega (f(n))

.. math:: f(n)=\Theta (g(n))\Rightarrow f(n)=\Omega(g(n)) \Rightarrow g(n)=O (f(n))

Transitività
^^^^^^^^^^^^

.. math:: f(n)=O(g(n)), g(n)=O(h(n))\Rightarrow f(n)=O(h(n))

Dimostrazione:

.. math::


   \begin{split}
   f(n)=O(g(n))\land g(n) = O(h(n)) \Rightarrow & \\
   f(n)\le c_1 g(n)\land g(n) \le c_2 h(n) \Rightarrow & \\
   f(n) \le c_1 c_2 h(n) \Rightarrow & \\
   f(n)=O(h(n))
   \end{split}

Proprietà dei logaritmi
^^^^^^^^^^^^^^^^^^^^^^^

Vogliamo provare che :math:`\log n = O(n)`. Dimostriamo per induzione
che
:math:`\exists c > 0, \exists m \ge 0: \log n \le cn, \forall n \ge m`.

-  caso base (:math:`n=1`)

   .. math:: \log 1 = 0 \le cn = c\cdot 1 \Leftrightarrow c\ge 0
-  ipotesi induttiva: sia :math:`\log k \le ck, \forall k \le n`
-  passo induttivo: dimostriamo la proprietà per :math:`n+1`

   .. math::


      \begin{split}
      \log (n+1) & \le \log (n+n) = \log (2n) \\
      & = \log 2+ \log n \\
      & = 1 + \log n \\
      & \le^{(hp)} 1+cn \\
      & \le c + cn \\
      & \le c(n+1) \Leftrightarrow c\ge 1
      \end{split}

Classificazione delle funzioni
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Per ogni :math:`r < s, h < k, a < b`:

.. math:: O(1) \subset O(log^r n) \subset O(log^s n) \subset O(n^h) \subset O(n^h \log^r n) \subset 

.. math:: O(n^h\log^sn) \subset O(n^k)\subset O(a^n) \subset O(b^n)

Ricorrenze
----------

Quando si calcola la complessità di un algoritmo ricorsivo, questa viene
espressa tramite un’equazione di ricorrenza, ovvero una formula
matematica definita in maniera ricorsiva. Ad esempio:

.. math::


   T(n)=\begin{cases}
   T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + \Theta (n) & n>1 \\
   \Theta (1) & n \le 1
   \end{cases}

Ci interessa ottenere, quando possibile, una formula chiusa (non
ricorsiva) che rappresenti la classe di complessità della funzione. Ad
esempio:

.. math:: T(n)=\Theta (n\log n)

Discutiamo ora tre metodi per risolvere ricorrenze: l’analisi per
livelli, analisi per sostituzione e metodo dell’esperto (Master
theorem).

Analisi per livelli
^^^^^^^^^^^^^^^^^^^

In questo metodo, l’idea è quella di calcolare il costo ad ogni livello
di ricorsione fino all’ultimo, per poi sommare questi costi. Il metodo è
parecchio laborioso e con molti calcoli, lascerò al lettore approfondire
autonomamente.

Sostituzione
^^^^^^^^^^^^

Il metodo di sostituzione consiste nel proporre una soluzione e cercare
di dimostrarla tramite induzione.

Per esempio, sia data la seguente funzione di ricorrenza:

.. math::


   T(n)= \begin{cases}
   T(\lfloor n/2 \rfloor)+n & n>1\\
   1 & n \le 1
   \end{cases}

Proviamo a dimostrare che :math:`T(n)=O(n)`. Partiamo dal caso base e
dimostriamo
:math:`\exists c > 0, \exists m \ge 0: T(n)\le cn, \forall n\ge m` per
:math:`T(1)`. Vale che :math:`1 \le c\cdot 1,\forall c \ge 1`, dunque
per :math:`c\ge 1` la disequazione è valida. Proviamo ora a dimostrare
il caso induttivo, assumiamo che :math:`T(k) \le ck, \forall k < n`,
dimostriamo la disequazione per :math:`T(n)`

.. math::


   \begin{split}
   T(n) & = T(\lfloor n/2 \rfloor) +n \\
   & \le c\lfloor n/2 \rfloor +n \\
   & \le cn /2 +n \\
   & = (c/2 + 1)n\\
   & \le cn,\ c/2+1\le c \Leftrightarrow c\ge 2
   \end{split}

Questo vale per :math:`n=1` e tutti i valori di :math:`n` successivi,
dunque :math:`m=1`. Qualora avessimo sbagliato la proposta, troveremo
soluzioni impossibili oppure il valore di :math:`c` non costante
(dipendente da :math:`n`).

Qualora non riuscissimo a dimostrare che esiste una quantità :math:`cn`
che rende la disequazione vera potrebbe mancare un termine costante.
Possiamo usare :math:`cn - b` in questi casi. In altri casi ancora è
utile usare :math:`cn\log n`, oppure :math:`c(n^2 - n)`, insomma si
possono fare diverse variazioni.

Altre volte dimostrare il caso base non è semplice, e dobbiamo calcolare
la disequazione per tutti i numeri finché le soluzioni dei successivi
non dipendono tutte dai valori già calcolati.

Master Theorem
^^^^^^^^^^^^^^

Siano :math:`a>0` e :math:`b>1` costanti, e sia :math:`f(n)` una
funzione asintoticamente positiva. Definiamo la ricorrenza :math:`T(n)`
in :math:`\mathbb{N}` come :math:`T(n) = aT(n/b)+f(n)` dove
:math:`aT(n/b)` è in realtà
:math:`a_1T(\lfloor n/b\rfloor)+a_2T(\lfloor n/b\rfloor)` per qualche
costante :math:`a_1\ge 0` e :math:`a_2\ge 0` che soddisfa
:math:`a=a_1+a_2` e con :math:`T(1)=\Theta (1)`. Allora il comportamento
asintotico di :math:`T(n)` può essere caratterizzato come segue:

1. Se esiste una costante :math:`\epsilon >0` tale che
   :math:`f(n)=O(n^{\log_b a-\epsilon})` allora
   :math:`T(n)=\Theta(n^{log_ba})`
2. Se esiste una costante :math:`k\ge\ 0` tale che
   :math:`f(n)=\Theta(n^{\log_b a}lg^kn)` allora
   :math:`T(n)=\Theta(n^{\log_b a}lg^{k+1}n)`
3. Se esiste una costante :math:`\epsilon > 0` tale che
   :math:`f(n)=\Omega(n^{\log_b a+\epsilon})` e se :math:`f(n)` soddisfa
   la condizione :math:`af(n/b)\le cf(n)` per qualche costante
   :math:`0 <c<1` e tutti gli :math:`n` sufficientemente grandi
   :math:`\forall n \ge m`, allora :math:`T(n)=\Theta(f(n))`

In generale, il teorema vale anche senza specificare gli estremi
superiori o inferiori nell’equazione di ricorrenza.

Spiegazione:

Abbiamo una funzione ricorsiva :math:`T(n)` che richiama sé stessa su un
input più piccolo, ad esempio :math:`T(n/b)` dove :math:`b > 1`, e lo fa
:math:`a` volte, con :math:`a > 0`. Il costo per dividere e ricombinare
i sottoproblemi è :math:`f(n)` anche detto *combine* cost, quindi la
funzione ha la forma:

.. math::


   T(n) = aT(n/b) + f(n)  

Ora vogliamo determinare la complessità temporale di questa funzione.
Osserviamo che la funzione ricorsiva genera un albero di ricorsione di
altezza :math:`h = \log_b n`; il costo delle foglie è
:math:`a^{\log_b n}`, che è equivalente a :math:`n^{\log_b a}`. Il costo
totale dell’esecuzione è la somma dei costi su tutti i livelli:

.. math::


   \sum_{i=0}^{\log_b n} a^i f(n/b^i)  

Il master theorem cerca di capire quale livello dell’albero contribuisce
a più’ lavoro. Sappiamo che il numero di foglie e’ :math:`n^{\log_b a}`.

-  Se :math:`f(n) = O(n^{\log_b a - \epsilon})` allora il numero di
   foglie (assumendo il costo di una foglia sia :math:`\Theta (1)`)
   cresce di più rispetto al costo di combinare i sottoproblemi
   :math:`f(n)`. Dunque il costo dominate e’ quello delle foglie, ossia
   il costo totale dei casi base. Allora
   :math:`T(n)=\Theta (n^{\log_b a})`. In altre parole, se il costo al
   livello :math:`i` e’ dato da :math:`C_i = a^i f(n/b^i)`, all’ultimo
   livello avremo un costo di
   :math:`a^{\log_b n}f(1) = a^{\log_b n}\Theta (1)` che e’ maggiore del
   costo di ogni altro livello in quanto :math:`f(n)` cresce meno
-  Se :math:`f(n)=\Theta (n^{\log_b a})` allora ogni livello
   contribuisce lo stesso costo, indipendentemente da quale livello
   :math:`i` ci troviamo, quindi con :math:`\log_b n` livelli si ha un
   costo di :math:`T(n)=\Theta (n^{\log_b a}\log_b n)`
-  Se :math:`f(n)=\Omega (n^{\log_b a + \epsilon})` allora il costo di
   :math:`f(n)` domina l’albero e le parti ricorsive contribuiscono
   poco, dunque :math:`T(n)=\Theta (f(n))`. Questo vale se i
   sottoroblemi non esplodono, ossia se :math:`af(n/b)\le cf(n)`.

Ricorrenze lineari di ordine costante
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Siano :math:`a_1, a_2, ..., a_h` costanti intere non negative, con h
costante positiva, :math:`c` e :math:`\beta` costanti reali tali che
:math:`c > 0` e :math:`\beta \ge 0`, e sia :math:`T(n)` definita dalla
relazione di ricorrenza

.. math::


   T(n) = 
   \begin{cases}
   \sum_{1\le i\le h}a_iT(n-i)+cn^\beta\ & n>m \\
    \Theta(1)\ & n\le m\ge h 
   \end{cases}

Posto :math:`a = \sum_{1\le i \le h} a_i`, allora

.. math::  T(n) = \Theta (n^{\beta +1}),\ a=1 

.. math::  T(n)=\Theta (a^nn^\beta),\ a\ge 2 

Complessità problemi vs algoritmi
---------------------------------

Analizziamo il problema dell’addizione e della moltiplicazione. E’
semplice utilizzare un algoritmo :math:`O(n)` nel primo caso e
:math:`O(n_2)` nel secondo. Allora, si potrebbe concludere che il
prodotto è più costoso della somma, tuttavia per concludere ciò dobbiamo
provare che non esiste una soluzione in tempo sub-quadratico per il
prodotto.

Infatti nel 1962 Karatsuba pubblico’ l’algoritmo che ora porta il suo
nome. Questo consiste nel dividere i numeri in tre parti e richiamare
ricorsivamente l’algoritmo su un input più piccolo (tecnica che
chiameremo “divide et impera”).

::

   boolean[] KARATSUBA(boolean[] X, boolean[] Y, int n)
       if n==1 then
           return X[1]*Y[1]
       else
           spezza X in a;b e Y in c;d
           boolean[] A1 = KARATSUBA(a, c, n/2)
           boolean[] A3 = KARATSUBA(b, d, n/2)
           boolean[] m = KARATSUBA(a+b, c+d, n/2)
           boolean[] A2 = m - A1 - A3
           return A1*2^2 + A2*2^{n/2} + A3

Questo algoritmo ha una complessità :math:`O(n^{1.58...})`

Tipologia dell’input
--------------------

Ci interessa ora studiare gli algoritmi in base all’input. Infatti, in
alcuni casi, gli algoritmi si comportano diversamente a seconda delle
caratteristiche dell’input. Individuiamo i seguenti casi:

-  analisi del caso pessimo: in questo caso l’input è il peggiore in
   termini di tempo di esecuzione, dunque questo è il limite superiore
   al tempo di esecuzione per qualsiasi input. Questo è il caso piu’
   studiato.
-  analisi del caso medio: approfondiremo più avanti
-  analisi del caso ottimo

Analisi ammortizzata
--------------------

L’analisi di complessità vista fin ora valuta il caso pessimo. Tuttavia
se questo caso è poco frequente, allora l’analisi di costo può essere
ammortizzato dalle operazioni meno costose. Da notare che l’analisi
ammortizzata non è l’analisi del caso medio, infatti la prima è
deterministica mentre la seconda è probabilistica.

Vengono presentati tre metodi per l’analisi ammortizzata:

-  metodo dell’aggregazione: si calcola la complessità :math:`T(n)` per
   eseguire :math:`n` operazioni in sequenza nel caso pessimo
-  metodo degli accantonamenti: alle operazioni vengono assegnati costi
   ammortizzati che possono essere maggiori/minori del loro costo
   effettivo
-  metodo del potenziale: lo stato del sistema viene descritto con una
   funzione di potenziale

Per approfondire questi, partiamo con un esempio.

Contatore Binario
^^^^^^^^^^^^^^^^^

Vogliamo creare un contatore binario di :math:`k` bit con un vettore
:math:`A` di booleani. Il bit meno significativo è :math:`A[0]` mentre
quello più significativo è in :math:`A[k-1]`. Il valore del contatore è
dato da :math:`x=\sum_{i=0}^{k-1}A[i]\cdot 2^i`. L’operazione
:math:`increment()` che incrementa il contatore di :math:`1` è
implementata nel seguente modo:

::

   increment(int[] A, int k):
       int i = 0
       while i < k and A[i] == 1 do
           A[i] = 0
           i = i+1
       if i < k then
           A[i] = 1

Usando il metodo dell’aggregazione, si calcola la complessità
:math:`T(n)` per eseguire :math:`n` operazioni in sequenza nel caso
pessimo, poi si calcola il costo ammortizzato :math:`T(n)/n` come media
su :math:`n` operazioni.

In questo caso la complessità per :math:`n` operazioni è
:math:`T(n)=O(nk)` mentre il costo armonizzato è
:math:`T(n)/n = O(k)=O(\log n)`. Volendo essere più precisi, si può
osservare che :math:`A[0]` viene modificato ogni :math:`1` incremento,
:math:`A[1]` ogni :math:`2`, :math:`A[2]` ogni :math:`4`. In generale
:math:`A[i]` viene modificato ogni :math:`2^i` incrementi. Allora il
costo totale diventa:

.. math:: T(n)=\sum_{i=0}^{k-1}\lfloor \frac{n}{2^i} \rfloor \le n \sum_{i=1}^{k-1}\frac{1}{2^i} \le n\sum_{i=0}^{+\infty} ( \frac{1}{2})^i = 2n

E il costo ammortizzato è :math:`T(n)/n \le 2n/n = 2 = O(1)`

Usando invece il metodo degli accantonamenti, vogliamo assegnare un
costo ammortizzato potenzialmente distinto ad ognuna delle operazioni
possibili. Questo costo potrebbe essere maggiore o minore rispetto al
costo originale. Quando il costo ammortizzato supera quello originale,
assegnamo la differenza nelle operazioni della struttura dati come
*crediti*. I crediti possono pagare per operazioni future quando il
costo ammortizzato è minore di quello originale.

Se vogliamo mostrare che nel caso peggiore il costo medio per operazione
è più piccolo di quello originale, dobbiamo mostrare che il costo
ammortizzato :math:`a_i` totale di una sequenza di operazioni è un’
upper bound del costo originale :math:`c_i` totale di una sequenza.

.. math:: \sum_{i=1}^n c_i \le \sum_{i=1}^n a_i

Tornando all’esempio del contatore binario, il costo effettivo
dell’operazione :math:`increment` è il numero di bit che cambiano valore
:math:`d`, mentre il costo ammortizzato è :math:`2`: uno per cambio di
un bit da :math:`0` a :math:`1` e uno per il futuro cambio dello stesso
bit da :math:`1` a :math:`0`. Ne consegue che il costo totale è
:math:`O(n)` mentre il costo ammortizzato è :math:`O(1)`.

Infine, vediamo ora il metodo potenziale. Una funzione potenziale
:math:`\phi` associa ad uno stato :math:`S` della struttura dati la
“quantità di lavoro” :math:`\phi (S)` che è stato contabilizzato
nell’analisi ammortizzata, ma non ancora eseguito. In altre parole,
:math:`\phi (S)` rappresenta la quantità di energia potenziale
“immagazzinata” in quello stato.

.. math:: a_i = c_i + \phi (S_i) - \phi(S_{i-1})

In una sequenza di :math:`n` operazioni, il costo ammortizzato vale:

.. math:: A = \sum_{i=1}^n a_i + \phi (S_n)-\phi (S_0)

Nell’esempio, scegliamo come funzione potenziale :math:`\phi` il numero
di bit :math:`1` presenti nel contatore. Durante l’operazione di
:math:`increment`, sia :math:`t` il numero di bit :math:`1` incontrati a
partire dal meno significativo, prima di incontrare un bit :math:`0`.
Allora il costo effettivo è :math:`1+t`, la variazione di potenziale è
:math:`1-t` ed il costo ammortizzato è :math:`1+t+1-t = 2`. All’inizio
tutti i bit sono :math:`0`: :math:`\phi (S_0) = 0`, alla fine
:math:`\phi (S_n)\ge 0`.

Vettori Dinamici
^^^^^^^^^^^^^^^^

Analizziamo ora la complessità delle operazioni su vettori dinamici dove
è possibile aggiungere un nuovo elemento in qualsiasi posizione:

-  *append*: l’inserimento di un elemento in fondo alla sequenza ha
   costo :math:`O(1)`
-  *Insert*: l’inserimento in un punto qualsiasi ha costo :math:`O(n)`
   in quanto tutti gli elementi successivi devono essere spostati nella
   posizione successiva.

Assumendo che non sia noto a priori quanti elementi entreranno nella
sequenza, il vettore sottostante potrebbe non avere una capacità
sufficiente per contenere tutti i dati.

Per risolvere questo problema abbiamo due soluzioni: (1) incrementare la
capacità con una costante, oppure (2) raddoppiare la capacita’ quando
non vi è più’ spazio disponibile.

Nel primo caso, il costo di un’operazione :math:`add` con incremento
:math:`d` è:

.. math::


   c_i=
   \begin{cases}
   i & i \mod d = 1 \\
   1 & altrimenti
   \end{cases}

Allora il costo effettivo vale:

.. math:: T(n)=\sum_{i=1}^n c_i = n+\sum_{j=1}^{\lfloor n/d  \rfloor} d\cdot j = n+d\sum_{j=1}^{\lfloor n/d \rfloor} j =

.. math:: = n+d\frac{(\lfloor n/d \rfloor +1)\lfloor n/d \rfloor}{2} \le O(n^2)

Mentre il costo ammortizzato:

.. math:: T(n)/n = \frac{O(n^2)}{n}=O(n)

Nel secondo caso invece vale:

.. math::


   c_i=
   \begin{cases}
   i & \exists k \in \mathbb{Z}_0^+:i=2^k+1 \\
   1 & altrimenti
   \end{cases}

.. math:: T(n)=\sum_{i=1}^n c_i = n+\sum_{j=0}^{\lfloor \log n \rfloor} 2^j = n + 2^{\lfloor \log n \rfloor +1}-1 \le n + 2n-1 = O(n)

Infatti :math:`2^{\log n} = n^{\log 2}`.

Ed il costo ammortizzato:

.. math:: T(n)/n = \frac{O(n)}{n}=O(1)

Nel caso della cancellazione invece, dobbiamo tener conto della
contrazione del vettore per salvare memoria: mentre la rimozione ne in
tempo :math:`O(n-1)`, contrarre il vettore significa creare un altro
vettore più piccolo e spostare tutti gli elementi su questo, che avviene
in tempo :math:`O(n)`.

Invece di contrarre il vettore ad ogni rimozione, si può limitare questa
operazione ogni volta che il fattore di carico
:math:`\alpha = dim/capacità` è uguale a :math:`\frac{1}{2}` . Questo
può funzionare, tuttavia nel caso peggiore se continuiamo ad aggiungere
e rimuovere elementi quando :math:`\alpha = \frac{1}{2}` continueremo a
raddoppiare e rimuovere ad ogni operazione ottenendo una complessità
elevata.

Invece di utilizzare il metodo dell’aggregazione, possiamo utilizzare
una funzione potenziale che:

-  vale :math:`0` all’inizio e subito dopo un’espansione o contrazione
-  cresce fino a raggiungere il numero di elementi presenti nella tavola
   quanto :math:`\alpha` aumento fino ad :math:`1` o diminuisce fino ad
   :math:`1/4`.

.. math::


   \phi =
   \begin{cases}
   2\cdot dim - capacity & a \ge \frac{1}{2} \\
   capacity / 2 - dim & a \le \frac{1}{2}
   \end{cases}

In altre parole: subito prima di espansioni e contrazioni il potenziale
è sufficiente per “pagare” il costo della copia dei :math:`dim` valori.

Esempi:

-  :math:`\alpha = \frac{1}{2}` (dopo espansione / contrazione):
   :math:`\phi = 0`
-  :math:`\alpha = 1` (prima di espansione):
   :math:`dim = capacity \Rightarrow \phi = dim`
-  :math:`\alpha = \frac{1}{4}` (prima di contrazione):
   :math:`capacity = 4\cdot dim \Rightarrow \phi = dim`

Il costo ammortizzato si calcolerebbe come:

.. math:: a_i = c_i + \phi _i - \phi_{i-1}

