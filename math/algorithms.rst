Algorithms and Data Structures
==============================

Introduzione
------------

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
^^^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^^^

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
~~~~~~~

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
~~~~~~~~~~~~~~~~~~~~~~~~~~~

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
~~~~~~~~~~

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
~~~~~~~~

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
~~~~~~~~~

.. math:: f(n)=\Theta (g(n)) \Leftrightarrow g(n) = \Theta (f(n))

Dimostrazione: Grazie alla proprietà di dualità:

.. math:: f(n)=\Theta (g(n))\Rightarrow f(n)=O(g(n)) \Rightarrow g(n)=\Omega (f(n))

.. math:: f(n)=\Theta (g(n))\Rightarrow f(n)=\Omega(g(n)) \Rightarrow g(n)=O (f(n))

Transitività
~~~~~~~~~~~~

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
~~~~~~~~~~~~~~~~~~~~~~~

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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Per ogni :math:`r < s, h < k, a < b`:

.. math:: O(1) \subset O(log^r n) \subset O(log^s n) \subset O(n^h) \subset O(n^h \log^r n) \subset 

.. math:: O(n^h\log^sn) \subset O(n^k)\subset O(a^n) \subset O(b^n)

Ricorrenze
^^^^^^^^^^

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
~~~~~~~~~~~~~~~~~~~

In questo metodo, l’idea è quella di calcolare il costo ad ogni livello
di ricorsione fino all’ultimo, per poi sommare questi costi. Il metodo è
parecchio laborioso e con molti calcoli, lascerò al lettore approfondire
autonomamente.

Sostituzione
~~~~~~~~~~~~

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
~~~~~~~~~~~~~~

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
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^^^

Ci interessa ora studiare gli algoritmi in base all’input. Infatti, in
alcuni casi, gli algoritmi si comportano diversamente a seconda delle
caratteristiche dell’input. Individuiamo i seguenti casi:

-  analisi del caso pessimo: in questo caso l’input è il peggiore in
   termini di tempo di esecuzione, dunque questo è il limite superiore
   al tempo di esecuzione per qualsiasi input. Questo è il caso piu’
   studiato.
-  analisi del caso medio: approfondiremo più avanti
-  analisi del caso ottimo

Ordinamento
-----------

In questo capitolo vogliamo studiare il problema dell’ordinamento. Data
una sequenza :math:`A=a_i, a_2, ..., a_n` di :math:`n` valori, un
algoritmo di ordinamento deve restituire una sequenza
:math:`B=b_1,b_2,...,b_n` che sia una permutazione di :math:`A` e tale
per cui :math:`b_1\le b_2 \le ... \le b_n`.

Selection Sort
^^^^^^^^^^^^^^

::

   SelectionSort(Item[] A, int n):
       for i=1 to n-1 do
           int min=min(A, i, n)
           A[i] iff A[min]

::

   int min(Item[] A, int i, int n):
       int min = i
       for j=i+1 to n do
           if A[j] < A[min] then
               min=j
       return min

Nel caso pessimo, la complessità risulta :math:`O(n^2)`.

Insertion sort
^^^^^^^^^^^^^^

Insertion sort è usato spesso per ordinare piccoli insieme di elementi,
si basa sul principio di ordinamento di una “mano” di carte da gioco

::

   insertionSort(Item[] A, int n):
       for i=2 to n do
           ITEM temp = A[i]
           int j=i
           while j>1 and A[j-1]>temp do
               A[j]=A[j-1]
               j=j-1
           A[j]=temp

In altre parole, prendo un elemento alla volta e lo sposto a sinistra
finché non si trova dopo un elemento più piccolo.

Merge sort
^^^^^^^^^^

::

   Merge(item A[], int start, int end, int mid):
       int i, j, k, h
       i = start
       j = mid + 1
       k = start
       while i<=mid and j<=end do
           if A[i]<=A[j] then
               B[k]=A[i]
               i=i+1
           else
               B[k]=A[j]
               j=j+1
           k=k+1
       j=end
       for h=mid downto i do
           A[j]=A[h]
           j=j-1
       for j=start to k-1 do
           A[j]=B[j]

::

   MergeSort(Item A[], int start, int end):
       if start < end then
           int mid = floor((start+end)/2)
           MergeSort(A, start, mid)
           MergeSort(A, mid+1, end)
           Merge(A, start, end, mid)

Merge ha un costo computazionale di :math:`O(n)` mentre il costo di
MergeSort è :math:`O(nlogn)`, infatti l’equazione di ricorrenza è data
da:

.. math::


   T(n)=
   \begin{cases}
   c& n=1\\
   2T(n/2)+dn & n>1
   \end{cases}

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

Alberi
------

Un albero consiste in un insieme di nodi e un insieme di archi orientati
che connettono coppie di nodi, con le seguenti proprietà:

-  un nodo dell’albero è designato come nodo *radice*
-  ogni nodo :math:`n`, a parte la radice, ha esattamente un arco
   entrante
-  esiste un cammino unico dalla radice ad ogni nodo
-  l’albero è connesso

Un albero si potrebbe anche definire in modo ricorsivo come un’ insieme
vuoto oppure un nodo radice e zero o più sotto-alberi, ognuno dei quelli
è un albero; la radice è connessa alla radice di ogni sotto-albero con
un arco orientato.

Introduciamo ora della terminologia, sia dato un albero come il
seguente:

::

     A
   /   \
   B   C 

:math:`A` è la *radice* ed è *padre* di :math:`B` e :math:`C`, che sono
sono suoi *figli*. Loro stessi sono radici dei sotto-alberi e vengono
chiamati *fratelli*. I nodi all’ultimo livello sono *foglie*.

La *profondità* di un nodo è la lunghezza del cammino semplice dalla
radice al nodo. Un livello è un insieme di nodi alla stessa profondità.
L’altezza di un albero è la profondità massima delle sue foglie.

Alberi Binari
^^^^^^^^^^^^^

Un albero binario è un albero radicato in cui ogni nodo ha al massimo
due figli, identificati come figlio *sinistro* e figlio *destro*.

In un albero binario possono essere eseguite le seguenti operazioni:

::

   % Costruisce un nuobo nodo, contenente u, senza figli o genitori
   Tree(Item u)
   % Legge il valore memorizzato nel nodo
   Item read()
   % Modifica il valore memorizzato nel nodo
   wirte(Item u)
   % Restituisce il padre, oppure nil se questo nodo è radice
   Tree parent()
   % Restituisce il figlio sinistro / destro, o nil se assente
   Tree left()
   Tree right()
   % Inserisce il sottoalbero radicato in t come figlio sinistro / destro
   insertLeft(Tree t)
   insertRight(Tree t)
   % Distrugge (ricorsivamente) il figlio sinistro / destro
   deleteLeft()
   deleteRight()

Per visitare tutti i nodi di un albero, possiamo utilizzare due
strategie principali:

-  visita in profondità’ (DFS): si visita ricorsivamente ognuno dei suoi
   sotto-alberi. Richiede uno stack.
-  visita in ampiezza (BFS): ogni livello dell’albero viene visitato,
   uno dopo l’altro, partendo dalla radice. Richiede una queue.

::

   dfs(Tree t)
       if t == nil then
           return

       % Pre-order visit
       print t
       dfs(t.left())
       % In-order visit
       print t
       dfs(t.right())
       % Post-order visit
       print t

Il costo di una visita di un albero contenente :math:`n` nodi è
:math:`\Theta(n)`, in quanto ogni nodo viene visitato al massimo una
volta.

Esistono diversi modi per memorizzare un albero più o meno indicati a
seconda del numero massimo e medio di figlio presenti, ad esempio:

-  vettore dei figli
-  primo figlio, prossimo fratello
-  vettore di padri

Alberi binari di ricerca
^^^^^^^^^^^^^^^^^^^^^^^^

L’idea sotto gli alberi binari di ricerca (ABR) è quella di memorizzare
associazioni chiave-valore utilizzando un albero binari per effettuare
operazioni di :math:`lookup`, :math:`insert` e :math:`remove` assumendo
che le chiavi appartengono ad un insieme totalmente ordinato.

In un albero binario di ricerca valgono le seguenti proprietà:

-  le chiavi contenute nei nodi del sotto-albero sinistro di :math:`u`
   sono minori di :math:`u.key`
-  le chiavi contenute nei nodi del sotto-albero destro di :math:`u`
   sono maggiori di :math:`u.key`

Allora, una possibile implementazione di :math:`lookup` sarebbe la
seguente:

::

   Tree lookupNode(Tree T, Item k)
       Tree u = T
       while u != nil and u.key != k do
           if k < u.key then
               u = u.left
           else
               u = u.right
       return u

Tramite un’albero binario di ricerca possiamo risolvere altri problemi,
per esempio:

-  minimo-massimo: il minimo valore si può trovare andando sempre a
   sinistra partendo dalla radice, invece il massimo andando sempre a
   destra
-  successore-predecessore: sia noto che il successore di un nodo
   :math:`u` è il più piccolo nodo maggiore di u. Possiamo trovare il
   successore guardando all’elemento più’ piccolo nel suo sotto-albero
   di destra, oppure se non presente è l’elemento più’ piccolo del
   sotto-albero di sinistra del padre.
-  inserimento: scorrere l’albero e creare un nuovo nodo

L’operazione di remove è più complicata in quanto gli elementi dei
sotto-alberi del nodo rimosso devono essere riassegnati. Possiamo
individuare tree casi di cancellazione:

1. il nodo da eliminare :math:`u` non ha figli. In questo caso basta
   semplicemente eliminare il nodo
2. il nodo da eliminare :math:`u` ha un solo figlio :math:`f`, allora si
   elimina :math:`u` e si attacca :math:`f` all’ex-padre :math:`p` di
   :math:`u` in sostituzione di :math:`u`
3. Se il nodo da eliminare :math:`u` ha due figli, allora:

   -  si individua il successore :math:`s` di :math:`u`
   -  dato che :math:`s` è sicuramente :math:`\ge` dei nodi del
      sotto-albero sinistro di :math:`u`, e :math:`\le` dei nodi del
      sotto-albero destro di :math:`u`, allora si sostituisce a
      :math:`u`
   -  dato che il successore non ha figlio sinistro, si ricade nel caso
      2

Per quanto riguarda il tempo computazionale, il caso peggiore si ha
quando ogni nodo ha un solo figlio, trasformando l’albero in una
semplice lista. Allora l’altezza :math:`h` è :math:`n` e il tempo di
ricerca :math:`O(n)`. Se l’albero fosse bilanciato, il tempo sarebbe
:math:`O(\log n)`. Vediamo ora come costruire questo tipo di alberi.

ABR Bilanciati
^^^^^^^^^^^^^^

Come discusso sopra, l’altezza di un albero nel caso pessimo è
:math:`O(n)`. Discutiamo ora una tipologia diversa di alberi, detti
alberi binari di ricerca *bilanciati*, che utilizzano tecniche per
diminuire l’altezza dell’albero. Per quantificare il miglioramento
definiamo un *fattore di bilanciamento* :math:`\beta(u)` di un nodo
:math:`u` come la massima differenza di altezza fra i sotto-alberi di
:math:`u`. Sono state individuate diverse tecniche per ottenere certi
fattori di bilanciamento come gli alberi AVL che mantengono
:math:`\beta(v)\le 1` per ogni nodo :math:`u` tramite rotazioni, oppure
gli alberi 2-3 dove :math:`\beta (u)=0` per ogni nodo :math:`u` tramite
merge/split. Per quanto interessanti, ci concentriamo ora su un’altra
tipologia di alberi, detti *Red-Black*.

Gli alberi Red-Black sono alberi di ricerca in cui:

-  ogni nodo è colorato di rosso o di nero
-  le chiavi vengono mantenuto solo nei nodo interni nell’alberi
-  le foglie vengono costituite da nodi speciali *nil*
-  Vengono rispettati i seguenti vincoli:

   -  la radice è nera
   -  tutte le foglie sono nere
   -  entrambi i figli di un nodo rosso sono neri
   -  ogni cammino semplice da un nodo :math:`u` ad una delle foglie
      contenute nel suo sotto-albero ha lo stesso numero di nodi neri.

Possiamo memorizzare un albero Red-Balck nel seguente modo:

::

   Tree {
       Tree parent
       Tree left
       Tree right
       int color
       Item key
       Item value
   }

L’altezza nera :math:`bh(u)` di un nodo :math:`u` è il numero di nodi
neri lungo ogni cammino da :math:`u` (escluso) ad ogni foglia (includa)
del suo sotto-albero. L’altezza nera di un albero Red-Black è pari
all’altezza nera della sua radice. Più colorazioni sono possibili.

Durante la modifica di un albero Red-Black, è possibile ribilanciare
l’albero tramite rotazioni in modo da mantenere i vincoli. In
particolare, possiamo avere due tipo di rotazioni: rotazioni a sinistra
e rotazioni a destra.

::

   Tree rotateLeft(Tree x):
       Tree y = x.right
       Tree p = x.parent
       x.right = y.left
       if y.left != nil then
           y.left.parent = x
       x.left = x
       y.parent = p
       if p != nil then
           if p.left = x then
               p.left = y
           else
               p.right = y
       return y

Durante l’inserimento possiamo scorrere l’albero come per gli alberi
binari di ricerca, possiamo poi ribilanciare l’albero con le rotazioni.
Individuiamo 7 casi possibili:

1. Il nuovo nodo :math:`u` non a padre: in questo caso di colora
   :math:`u` di nero.j
2. Il padre :math:`p` di :math:`t` è nero: nessun vincolo violato
3. …

*Teoremi*: In un albero :math:`RB`, un sotto-albero di radice :math:`u`
contiene :math:`n\ge 2^{bh(u)}-1` nodi interni (nodi non foglie *nil*).

*Dimostrazione per induzione*: Partiamo dal caso base con :math:`h=0`.
Se :math:`h=0`, :math:`u` è una foglia :math:`nil`, il sottoalbero con
radice :math:`u` contiene :math:`n\ge 2^{bh(u)}-1=2^0 - 1 = 0` nodi
interni. Passiamo ora al passo induttivo :math:`h>1`, allora :math:`u` è
un nodo interno con due figli. Ogni figlio :math:`v` di :math:`u` ha
un’altezza nera :math:`bh(v)` pari a :math:`bh(u)` se rosso, o
:math:`bh(u)-1` se nero. Per ipotesi induttiva, ogni figlio ha
:math:`\ge 2^{bh(u)-1}` nodi interni. Quindi, il numero di nodi interni
del sottoalbero con radice :math:`u` è :

.. math:: n\ge 2(2^{bh(u)-1}-1)+1=2^{bh(u)}-2+1=2^{bh(u)}-1

In un albero :math:`RB`, almeno la meta’ dei nodi dalla radice ad una
foglia deve essere nera. Infatti la situazione in cui sono presenti il
minor numero di nodi neri è il caso in cui rossi e neri sono alternati
perché bisogna rispettare il fatto che entrambi i figli di un nodo rosso
sono neri.

In un albero :math:`RB`, dati due cammini dalla radice a due foglie, non
è possibile che uno sia più lungo del doppio dell’altro. Infatti dal
lemma precedente, ne consegue che al limite uno dei due cammini è
costituito da solo nodi neri, mentre l’altro è costituito da nodi neri e
rossi alternati.

L’altezza massima di un albero rosso-nero con :math:`n` nodi interni è
al più :math:`2\log (n+1)`. Infatti:

.. math::


   \begin{aligned}
   n \ge 2^{br(r)}-1 & \iff n\ge 2^{h/2}-1 \\
   & \iff n + 1\ge 2^{h/2} \\
   & \iff \log (n+1) \ge h/2 \\
   & \iff h \le 2\log (n+1) \\
   \end{aligned}

La complessità totale è :math:`O(\log n)`

L’algoritmo di cancellazione per alberi Red-Black è costituito
sull’algoritmo di cancellazione per alberi binari di ricerca. Dopo la
cancellazione si deve decidere si è necessario ribilanciare o meno. Le
operazioni di ripristino del bilanciamento sono necessarie solo quando
il nodo cancellato è nero, infatti se il nodo cancellato è rosso allora
l’altezza non cambia e nessun vincolo viene violato.

Hashing
-------

Funzioni hash
^^^^^^^^^^^^^

Una struttura molto utile con svariate applicazioni è un dizionario, una
struttura dati utilizzata per memorizzare insiemi dinamici di coppie
(:math:`chiave`, :math:`valore`). Si possono fare operazioni di

-  :math:`lookup(key) \rightarrow value`
-  :math:`insert(key, value)`
-  :math:`remove(key)`.

Vi sono molteplici possibili implementazioni con diversi tempi per
operazione (array non ordinato, array ordinato, lista, alberi RB…). L’
implementazione ideale con minor tempo per operazione utilizza delle
tabelle hash: si memorizzano le coppie chiave-valore in un vettore
:math:`T[0..m-1]` di dimensione :math:`m` detto tabella hash. L’insieme
delle possibili chiavi è rappresentato dall’insieme universo :math:`U`
di dimensione :math:`u`.

Definiamo una funzione hash :math:`h: U\rightarrow \{0,1,...,m-1\}`. In
una tabella hash si memorizza la coppia chiave-valore :math:`(k,v)` in
un vettore nella posizione :math:`h(k)`. Quando due o più chiavi nel
dizionario hanno lo stesso valore hash, diciamo che è avvenuta una
collisione, idealmente vogliamo funzioni hash senza collisioni. Un caso
particolare di tabelle hash sono le tabelle ad accesso diretto, dove
l’insieme :math:`U` è un’insieme abbastanza piccolo in
:math:`\mathbb{Z}^+` da essere utilizzato come chiave per la tabella,
allora la funzione hash può essere definita semplicemente come
:math:`h(k)=k`.

.. _funzioni-hash-1:

Funzioni hash
^^^^^^^^^^^^^

Una funzione hash :math:`h` si dice perfetta se è iniettiva, ovvero se
non da origine a collisioni:

.. math:: \forall k_1,k_2 \in U: k_1 \ne k_2 \Rightarrow h(k_1)\ne h(k_2)

Nella pratica è difficile ottenere una funzione hash perfetta, tuttavia
si puo’ cercare di minimizzare il numero di collisioni. Per ottenere
ciò, vogliamo funzioni che distribuiscono uniformemente le chiavi negli
indici :math:`[0..m-1]` della tabella hash. Possiamo quantificare
l’uniformità calcolando la probabilità che una chiave finisca nella
cella :math:`i` con la formula:

.. math:: Q(i) = \sum_{k\in U: h(k)=i} P(k)

Diciamo che una funzione hash :math:`h` gode di uniformità semplice se:

.. math:: \forall i \in [0,...,m-1]: Q(i)=\frac{1}{m}

Anche in questo caso è difficile trovare una funzione hash che soddisfi
quanto sopra, in quanto la distribuzione di probabilità :math:`P` spesso
non è nota.

Creare una funzione hash
^^^^^^^^^^^^^^^^^^^^^^^^

Per realizzare una funzione hash possiamo applicare trasformazioni sulla
chiave. In primo luogo, la chiave deve essere tradotta in valore
numerico, per esempio interpretando la sua rappresentazione in memoria
come un numero (ASCII, UTF-8). Vediamo ora dei metodi per creare
funzioni hash.

Per trasformare la chiave in un valore compreso tra :math:`[0,m-1]`
possiamo prendere un sottoinsieme di :math:`p` bits presi dalla
rappresentazione binaria di :math:`k`, dove :math:`p = \log_2 m`.
Tuttavia questo può generare collisioni.

Una tecnica alternativa potrebbe essere effettuare lo XOR tra
sottoinsiemi di :math:`p` bits dall’hash (con eventualmente padding), ma
anche in questo caso permutazioni della stessa stringa possono generare
lo stesso valore hash e quindi collisioni. Ad esempio, con
:math:`m=2^{16}` possiamo dividere la chiave in :math:`5` gruppi di
:math:`16` bit e con 8 zeri di padding; in questo caso si avrebbe che
:math:`h('montresor') = h('sontremor')`.

Altra tecnica può essere calcolare il modulo della chiave:

.. math:: h(k) = int(k) \mod m

Pero’ in questo modo con :math:`m=2^p` solo i :math:`p` bit meno
significativi vengono considerati, e tutte le permutazioni di stringhe
da :math:`2^p` caratteri in poi avranno lo stesso valore hash.

L’ultima tecnica che vediamo è il metodo della moltiplicazione (da
Knuth) dove si calcola la hash di una chiave :math:`k` con:

.. math:: h(k)=\lfloor m \cdot (C\cdot int(k) - \lfloor C \cdot int(k) \rfloor ) \rfloor

Notiamo che :math:`m` viene moltiplicato con un valore compreso tra
:math:`0` e :math:`1` con :math:`C\in [0;1] \in \mathbb{R}`.

Per testare queste funzioni si possono fare test statistici, e misurare
l’avalanche effect ossia quando si cambia un bit nella chiave deve
cambiare almeno la meta’ dei bit del valore hash. Funzioni hash moderne
sono FNV hash, Murmur Hash, City Hash, Farm Hash e molte altre.

Gestione Collisioni
^^^^^^^^^^^^^^^^^^^

Nel caso di collisione, una tabella hash salvata su un vettore non è in
grado di indicizzare una chiave in modo univoco, dunque bisogna trovare
una posizione alternativa per le chiavi, possibilmente con :math:`O(1)`
nel caso medio e :math:`O(n)` nel caso pessimo.

Vediamo ora due possibili tecniche: le liste di trabocco e
l’indirizzamento aperto.

Liste / vettori di trabocco
~~~~~~~~~~~~~~~~~~~~~~~~~~~

L’idea dietro le liste di trabocco è memorizzare le chiavi con lo stesso
valore hash :math:`h` in una lista o vettore dinamico. La tabella hash
memorizza un puntatore a questa lista invece della hash di una chiave.
Nel caso pessimo, quando si hanno tutte collisioni, l’inserimento (in
testa o in coda) può avvenire in :math:`\Theta(1)` mentre il
:math:`lookup` e :math:`remove` deve scorrere l’intera lista in tempo
:math:`\Theta (n)`. Nel caso medio invece, assumendo che la funzione di
hashing sia uniforme semplice, il valore atteso della lunghezza di una
lista è pari ad :math:`\alpha = \frac{n}{m}` dove :math:`n` è il numero
di elementi nella tabella, e :math:`m` è la capacita’ della tabella.
Chiamiamo :math:`\alpha` il fattore di carico. In una ricerca senza
successo si ha un costo atteso di :math:`\Theta (1) + \alpha`, in una
ricerca con successo si devono scorrere in media meta’ delle chiavi
nella lista, quindi si ha costo atteso :math:`\Theta (1) + \alpha / 2`.
Se :math:`n=O(m)`, tutte le operazioni sono :math:`O(1)`.

Indirizzamento aperto
~~~~~~~~~~~~~~~~~~~~~

L’idea dietro l’indirizzamento aperto è quella di memorizzare tutte le
chiavi nella tabella stessa, dove ogni slot contiene una chiave oppure
:math:`nil`. Nel caso di inserimento quando lo slot prescelto è già
utilizzato si cerca uno slot “alternativo”, vedremo come. Invece nel
caso di ricerca si controlla prima lo slot prescelto e poi quelli
alternativi finché non si trova la chiave oppure :math:`nil`.

Definiamo una sequenza di ispezione :math:`[h(k,0),h(k,1),...,h(k,m-1)]`
come una permutazione degli indici :math:`[0,...,m-1]` corrispondente
all’ordine in cui vengono esaminati gli slot. Alcuni esempi di sequenze
di ispezione sono:

-  Ispezione lineare (linear probing):
   :math:`h(k,i) = (h_1(k) + i) \mod m`
-  Ispezione quadratica: :math:`h(k,i) = (h_1(k) + i^2) \mod m`
-  Doppio hashing: :math:`h(k,i) = (h_1(k) + i \cdot h_2(k))\mod m`

La cancellazione invece non è triviale, infatti non possiamo
semplicemente sostituire la chiave che si vuole cancellare con un
:math:`nil` in quanto questo “romperebbe” alcune permutazioni di indici,
fermandole prematuramente. Invece, per eliminare uno slot pieno lo si
marca come :math:`deleted`. Durante la ricerca si trattano gli slot
:math:`deleted` come slot pieni, mentre durante l’inserimento li si
trattano come vuoti.

Esempio implementazione ricerca:

::

   int scan(Key k, boolean insert)
       int delpos = m     % prima posizione deleted
       int i = 0          % numero di ispezione
       int j = h1(k)      % posizione attuale
       while keys[j] != k and keys[j] != nil and i < m do
           if keys[j] == deleted and delpos == m then
               delpos = j
           j = (j + h1(k)) mod m    % prossima ispezione
           i = i + 1
       if insert and keys[j] != k and delpos < m then
           return delpos
       else
           return j

Per quanto riguarda il tempo computazionale, sia nel caso di ricerca con
successo sia in quella di insuccesso, il limite di numero di accessi
quando il load factor :math:`0 \le \alpha < 1` tende ad :math:`1` è
:math:`+\infty`. Invece utilizzando le liste trabocco la crescita è
lineare su :math:`\alpha`.

Per concludere, l’hashing viene usato in tante strutture dati come
Distributed Hash Tables e Bloom Filters. Alcuni problemi sono la scarsa
data locality che porta a tante cache miss, inoltre non è possibile
ottenere le chiavi in ordine perché sono salvate in base alla loro hash.

Insiemi e Dizionari
^^^^^^^^^^^^^^^^^^^

Un’insieme (set) è una collezione di oggetti nell’intervallo
:math:`1..m` senza ripetizioni che permette operazioni di lookup, insert
e remove, insieme a union, difference e intersection. Una possibile
implementazione potrebbe essere fatta tenendo un vettore di :math:`m`
booleani che tiene conto se un elemento è stato già inserito o meno.
Nonostante sia una soluzione semplice, occupa :math:`O(m)` memoria
indipendentemente dal numero di elementi inseriti.

Alternativamente, gli insiemi possono essere implementati tramite:

-  alberi bilanciati: ricerca, inserimento e cancellazione in
   :math:`O(\log n)`, iterazione in :math:`O(n)` con ordinamento
-  hash table: ricerca, inserimento e cancellazione in :math:`O(1)`,
   iterazione :math:`O(m)`.

Grafi
-----

Definizioni
~~~~~~~~~~~

Definiamo un grafo orientato come una coppia :math:`G=(V,E)` dove:

-  :math:`V` è un insieme di *nodi* o *vertici*
-  :math:`E` è un insieme di coppie ordinate di nodi :math:`(u, v)`
   dette *archi* o *lati*

Introduciamo la seguente terminologia:

-  un vertice :math:`v` è detto *adiacente* a :math:`u` se esiste un
   arco :math:`(u, v)`
-  un arco :math:`(u, v)` è detto *incidente* da :math:`u` a :math:`v`
-  in un grafo indiretto, la relazione di adiacenza è simmetrica

Sia :math:`n = |V|` il numero di noti, e :math:`m = |E|` il numero di
archi. Allora in un grafo non orientato,
:math:`m \le \frac{n(n-1)}{2} = O(n^2)` mentre in un grafo orientato
:math:`m \le n^2 -n = O(n^2)`.

Grafi e alberi
~~~~~~~~~~~~~~

-  un albero libero è un grafo connesso con :math:`m=n-1`
-  un albero radicato è un albero libero nel quale uno dei nodi è
   designato come radice
-  un insieme di albero è un grafo detto *foresta*

Grado di un grafo
~~~~~~~~~~~~~~~~~

In un grafo non orientato, diciamo che il *grado* in un nodo è il numero
di archi incidenti su di esso. In un grafo orientato, il *grado
entrante* (in-degree) di un nodo è il numero di archi incidenti *su* di
esso, mentre il *grado uscente* (out-degree) di un nodo è il numero di
archi incidenti *da* esso.

Cammino
~~~~~~~

In un grafo :math:`G=(V,E)` (orientato oppure no), un *cammino*
:math:`C` di lunghezza :math:`k` è una sequenza di nodi
:math:`u_0, u_1,...,u_k` tale che :math:`(u_i, u_{i+1})\in E` oer
:math:`0 \le i \le k-1`.

API Grafi dinamici
^^^^^^^^^^^^^^^^^^

Nella versione più generale, il grado è una struttura di dati dinamica
che permette di aggiungere / rimuovere nodi e archi.

::

   Graph()         % Crea un nuovo grafo
   Set V()         % Restituisce l'insieme di tutti i nodi
   int size()      % Restituisce il numero di nodi
   Set adj(Node u) % Restituisce l'insieme dei nodi adiacenti a u
   insertNode(Node u)
   insertEdge(Node v, Node v)
   deleteNode(Node u)
   deleteEdge(Node u, Node v)

Memorizzare grafi
~~~~~~~~~~~~~~~~~

Per memorizzare grafi vi sono due possibili approcci: matrici di
adiacenza e liste di adiacenza. Vediamo questi due casi più nel
dettaglio.

Per quanto riguarda grafi orientati, possiamo usare una matrice di
adiacenza tale che:

.. math::


   m_{}=\begin{cases}
   1 & (u,v)\in E \\
   0 & (u,v)\notin E
   \end{cases}

Questa matrice richiede uno spazio di :math:`n^2` bit. Una lista di
adiacenza invece è un insieme che contiene gli elementi:

.. math::

   G.adj(u) = \{ v\ |\ (u,v)\in E \}

e richiede :math:`an + bm` bit, dove :math:`a` e :math:`b` sono
rispettivamente il numero di bit necessari per memorizzare un puntatore
alla lista, e un elemento della lista. Dunque lo spazio è
:math:`O(m+n)`.

Nel caso dei grafi non orientati invece, la matrice di adiacenza occupa
la meta’ dei bits (:math:`n(n-1)/2`) dato che meta’ delle informazioni
sono ridondanti, mentre una lista di adiacenza occupa il doppio dello
spazio dato che i lati devono essere salvati in entrambe le direzioni
(:math:`an+2\cdot bm`).

Per quanto riguarda il costo per verificare se :math:`u` è adiacente a
:math:`v`, in una matrice di adiacenza può esser fatto in :math:`O(1)`
mentre in una lista di adiacenza può esser fatto in :math:`O(n)`. Invece
iterare su tutti gli elementi richiede tempo :math:`O(n^2)` in una
matrice di adiacenza, e :math:`O(n+m)` in una lista di adiacenza. Dunque
le matrici di adiacenza sono più’ adatte per grafi densi, mentre le
liste per quelli sparsi.

Grafi pesati
~~~~~~~~~~~~

I grafi possono avere un peso, dato da una funzione peso
:math:`w: V\times V \rightarrow \mathbb{R}`.

BFS
^^^

Breadth-first search è un’algoritmo di visita di nodi a distanze
crescenti dalla sorgente. Un’implementazione potrebbe essere la
seguente:

::

   bfs(Graph G, Node r)
       Queue Q = Queue()
       S.enqueue(r)
       boolean[] visited = new boolean[G.size()]
       foreach u in G.V() \ {r} do
           visited[u] = false
       visited[r] = true
       while not Q.isEmpty() do
           Node u = Q.dequeue()
           { visita il nodo u }
           foreach v in G.dj(u) do
               { visita l'arco (u,v) }
               if not visited[v] then
                   visited[v] = true
                   Q.enqueue(v)

Un’esempio di applicazione di una BFS è il calcolo del numero di Erdos,
ossia la distanza tra due nodi di un grafo.

La complessità di una BFS è :math:`O(m+n)` in quanto ognuno degli
:math:`n` nodi viene inserito nella coda al massimo una volta grazie
all’array visited, e ogni volta che un nodo viene estratto, tutti i suoi
archi vengono analizzato una volta sola

DFS
^^^

In maniera diversa dalla BFS, la Depth First Search esplora l’intero
grafo in modo ricorsivo: per ogni nodo, si esplorano immediatamente i
nodi adiacenti. Un’implementazione puo’ essere la seguente:

::

   dfs(Graph G, Node r):
       Stack S = Stack()
       S.push(r)
       boolean[] visited = new boolean[G.size()]
       foreach u in G.V() do
           visited[u] = false
       while not S.isEmpty() do
           Node u = S.pop()
           if not visited[u] then
               { visita il nodo u (pre-order) }
               visited[u] = true
               foreach v in G.adj(u) do
                   { visita l'arco (u,v) } % pre-order
                   S.push()

Anche in questo tempo la complessità è :math:`O(m+n)`.

Componenti connesse
^^^^^^^^^^^^^^^^^^^

Alcune definizioni:

-  Un nodo :math:`v` è detto *raggiungibile* da un nodo :math:`u` se
   esiste almeno un cammino da :math:`u` a :math:`v`.
-  Un grafo non orientato :math:`G=(V,E)` è *connesso* se e solo se ogni
   suo nodo è raggiungibile da ogni altro suo nodo
-  Un grafo :math:`G' = (v',E')` è una componente connessa di :math:`G`
   se e solo se :math:`G'` è un sottografo connesso e massimale di
   :math:`G`
-  :math:`G'` è un *sottografo* di :math:`G` e scriviamo
   :math:`(G' \subseteq G)` se e solo se :math:`V' \subseteq V` e
   :math:`E' \subseteq E`
-  :math:`G'` è massimale se e solo se :math:`\nexists` un altro
   sottografo :math:`G''` di :math:`G` tale che :math:`G''` è connesso e
   più grande di :math:`G'`, i.e. :math:`G'\subseteq G'' \subseteq G`

Per controllare se un grafo è connesso, possiamo usare una DFS: un grafo
è connesso se tutti i nodi del grafo sono stati visitati durante la DFS.

::

   int[] cc(Graph G)
       int[] id = new int[G.size()]
       foreach u in G.V() do
           id[u] = 0
       int counter = 0
       foreach u in G.V() do
           if id[u] == 0 then
               counter = counter + 1
               ccdfs(G, counter, u, id)    
   return id

   ccdfs(Graph G, int counter, Node u, int[] id)
       id[u] = counter
       foreach v in G.adj(u) do
           id id[v] == 0 then
               ccdfs(G,counter,v,id)

Ciclo
^^^^^

In un grafo non orientato :math:`G=(V,E)`, un *ciclo* :math:`C` di
lunghezza :math:`k>2` è una sequenza di nodi :math:`u_0,u_1,...,u_k`
tale che :math:`(u_i,u_{i+1})\in E` per :math:`0\le i \le k-1` e
:math:`u_0 = u_k`.

Un grafo non orientato che non contiene cicli è detto *aciclico*.
Possiamo utilizzare una DFS per controllare se un grafo è aciclico o
meno.

::

   bollboolean hasCycleRec(Graph G, Node u, Node p, boolean[] visited)
       visited[u] = true
       foreach v in G.adj(u) - {p} do
           if visited[v] then
               return true
           else if hasCycleRec(G,v,u,visited) then
               return true
       return false

Un grafo orientato che non contiene cicli è detto *DAG* (Directed
Acyclic Graph). Per controllare se un grafo orientato non è un DAG non
possiamo usare l’algoritmo che abbiamo visto per i grafi non orientati,
infatti un grafo potrebbe essere connesso ma da certi nodi è possibile
non raggiungerne altri (per esempio, nodi con solo archi entranti), per
ciò è necessario un algoritmo differente. Per svilupparne uno,
distinguiamo tre tipologie di archi:

-  Se :math:`u` è un antenato di :math:`v` in :math:`T`, :math:`(u,v)` è
   detto *arco in avanti*
-  Se :math:`u` è un discendente di :math:`v` in :math:`T`,
   :math:`(u,v)` è detto *arco all’indietro*
-  Altrimenti, viene detto *arco di attraversamento*

Tenendo conto di queste distinzioni, possiamo strutturare una DFS nel
seguente modo:

::

   % dt: discovery time
   % ft: finish time
   dfs-schema(Graph G, Node u, int &time, int[] dt, int[] ft)
       { visita il nodo u (pre-oder) }
       time = time + 1; dt[u] = time;
       foreach v in G.adj(u) do
           { visita l'arco (u,v) (qualsiasi) }
           if dt[v] == 0 then
               { visita l'arco (u,v) (albero) }
               dfs-schema(G, v, time, dt, ft)
           else if dt[u] > dt[v] and ft[v] == 0 then
               { visita l'arco (u,v) (indietro) }
           else if dt[u] < dt[v] and ft[v] != 0 then
               { visita l'arco (u,v) (avanti) }
           else
               { visita l'arco (u,v) (attraversamento) }
       { visita il nodo u (post-order) }
       time = time + 1; ft[u] = time;

*Teorema*: un grafo orientato è aciclico se e solo se non esistono archi
all’indietro nel grafo.

-  *Dimostrazione*: se esiste un ciclo, sia :math:`u` il primo nodo del
   ciclo che viene visitato e sia :math:`(v,u)` un arco del ciclo. Il
   cammino che connette :math:`u` ad :math:`v` verrà prima o poi
   visitato, e da :math:`v` verrà scoperto l’arco all’indietro
   :math:`(v,u)`. Se esiste un arco all’indietro :math:`(u,v)`, dove
   :math:`v` è un antenato di :math:`u`, allora esiste un cammino da
   :math:`v` a :math:`u` e un arco da :math:`u` a :math:`v`, ovvero un
   ciclo.

Allora l’algoritmo per controllare se ci sono cicli può banalmente
controllare se ci sono archi all’indietro.

::

   boolean hasCycleRec(Graph G, Node u, int &time, int[] dt, int[] ft)
       time = time + 1; dt[u] = time
       foreach v in G.adj(u) do
           if dt[v] == 0 then
               if hasCycleRec(G,v,time,dt,ft) then
                   return true
           else if dt[u] > dt[v] and ft[v] == 0 then
               return true
       time = time + 1; ft[u] = time
       return false

Ordinamento topologico
^^^^^^^^^^^^^^^^^^^^^^

Dato un DAG G, un *ordinamento topologico* di :math:`G` è un ordinamento
lineare dei suoi nodi tale che se :math:`(u,v)\in E`, allora :math:`u`
appare prima di :math:`v` nell’ordinamento. Si noti che esistono più
ordinamenti topologici, mentre se il grafo contiene un ciclo non esiste
alcun ordinamento topologico.

Un’algoritmo naive per computare l’ordinamento topologico potrebbe
essere il seguente:

-  trovare un nodo senza archi entranti
-  aggiungere questo nodo nell’ordinamento e rimuoverlo dal grafo,
   insieme a tutti i suoi archi
-  ripetere questa procedura fino a quando tutti i nodi sono stati
   rimossi

Questo algoritmo puo’ essere basato su una DFS, dove l’operazione di
visita consiste nell’aggiungere il nodo in testa alla lista di
ordinamento in post-ordine.

::

   Stack topSort(Graph G)
       Stack S = Stack()
       boolean[] visited = boolean[G.size()]
       foreach u in G.V() do
           visited[u] = false
       foreach u in G.V() do
           if not visited[u] then
               ts-dfs(G,u,visited,S)
       return S

   ts-dfs(Graph G, Node u, boolean[] visited, Stack S)
       visited[u] = true
       foreach v in G.adj(u) do
           if not visited[v] then
               ts-dfs(G.v,visited,S)
       S.push(u)

Questo algoritmo funzione perché quando un nodo è “finito” e viene
aggiunto alla lista, tutti i suoi discendenti sono stati già scoperti e
aggiunti alla lista.

L’ordinamento topologico viene usato in molti problemi come la
risoluzione delle dipendenze dei linker, Makefile o gestione di
pacchetti software.

Componenti fortemente connesse
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Diciamo che un grafo orientato :math:`G=(V,E)` è fortemente connesso se
e solo se ogni suo nodo è raggiungibile da ogni altro suo nodo. Diciamo
che un grafo :math:`G'=(V',E')` è una *componente fortemente connessa*
di :math:`G` se e solo se :math:`G'` è un sottografo connesso e
massimale di :math:`G`.

Kosaraju Algorithm
~~~~~~~~~~~~~~~~~~

Per individuare le componenti fortemente connesse di un grafo :math:`G`,
possiamo usare l’algoritmo di Kosaraju (1978):

-  Effettua una visita DFS del grafo G
-  Calcola il grafo trasposto :math:`G_t`
-  Esegui una visita DFS sul grafo :math:`G_t` utilizzando :math:`cc`,
   esaminando i nodi nell’ordine inverso di tempo di fine della prima
   visita
-  Le componenti connesse (e i relativi alberi DF) rappresentano lo
   componenti fortemente connesse di :math:`G`.

::

   int[] scc(Graph G)
       Stack S = topSort(G) % O(m+n)
       GT = trasnpose(G)    % O(m+n)
       return cc(GT, S)     % O(m+n)
       
   cc(Graph G, Stack S)
       int[] id = new int[G.size()]
       foreach u in G.V() do
           id[u] = 0
       int counter = 0
       while not S.isEmpty() do
           u = S.pop()
           if id[u] == 0 then
               counter = counter + 1
               ccdfs(G,counter,u,id)
       return id
       
   ccdfs(Graph G, int counter, Node u, int[] id)
       id[u] = counter
       foreach v in G.adj(u) do
           if id[v] == 0 then
               ccdfs(G,counter,v,id)

:math:`scc` ha un costo computazionale di :math:`O(m+n)`.

Dimostrazione
~~~~~~~~~~~~~

Sia :math:`G=(V,E)` un grafo orientato. Per la dimostrazione
dell’algoritmo, costruiamo un grafo :math:`C(G)` dove i nodi fortemente
connessi tra di loro vengono rappresentati come un unico nodo,
mantenendo i lati con i nodi di altre componenti connesse. Osserviamo
che :math:`C(G^T) = C(G)^T` (penso che si possa dimostrare per induzione
costruendo un grafo semplice poi aggiungendo un nodo, ma la
dimostrazione non è stata vista in classe). Per ogni componente connessa
:math:`C` definiamo il discovery time :math:`dt` e final time :math:`ft`
come:

.. math:: dt(C)=\min \{ dt(u)\ |\ u \in C \}

.. math:: ft(C) = \max \{ ft(u)\ | \ u\in C \}

Siano :math:`C_x` e :math:`C_y` due SCC distinte nel grafo orientato
:math:`G=(V,E)`, vale:

.. math:: \exists(C_x,C_y) \Rightarrow ft(C_x) > ft(C_y)

Invece nel grafo trasposto, se esiste un arco :math:`(x,y)\in E^T` tale
che :math:`c\in C_x` e :math:`y\in C_y`, allora
:math:`ft(C_x) < ft(C_y)`.

Dato che l’algoritmo visita il grafo in ordine topologico inverso (è
inverso perché è stato trasposto), non esistono cammini tra :math:`C_y`
e :math:`C_x` in :math:`G^T`, dunque la visita delle componenti connesse
di :math:`C_y` non raggiungerà :math:`C_x` ed assegnerà correttamente
gli identificatori delle componenti ai nodi.

Strutture dati speciali
-----------------------

Code con priorità
^^^^^^^^^^^^^^^^^

Una coda con priorità è una struttura dati astratta, simile ad una coda,
in cui ogni elemento inserito possiede una sua “priorità”

-  min-priority queue: estrazione per valori crescenti di priorità
-  max-priority queue: estrazione per valori decrescenti di priorità

La coda con priorità permette operazioni di inserimento in coda, di
estrazione dell’elemento con priorità di valore min/max, e di modifica
di priorità di un elemento inserito.

::

   MinPriorityQueue:
       PriorityQueue PriorityQueue(int n)
       boolean isEmpty()
       Item min()
       Item deleteMin()
       PriorityItem insert(Item x, in p)
       decrease(PriorityItem y, int p)

L’implementazione può’ essere fatta utilizzando diverse strutture dati
di supporto come lista vettore non ordinato, lista ordinata, vettore
ordinato, albero RB. Un’implementazione nota è detta Heap, che mette
insieme sia i vantaggi di un albero (esecuzione in tempo
:math:`O(\log n)`) sia i vantaggi di un vettore (memorizzazione
efficiente). Vediamo ora come è implementata con alberi binari.

Alberi binari heap
~~~~~~~~~~~~~~~~~~

Un albero *max-heap* (o min-heap) è un albero binario completo tale che
il valore memorizzato in ogni nodo è maggiore (o minore) dei valori
memorizzati nei suoi figli.

Un albero binario completo è un albero tale che:

-  tutte le foglie hanno profondità :math:`h` o :math:`h-1`
-  tutti i nodi a livello :math:`h` sono “accatastati” a sinistra
-  tutti i nodi interni hanno grado 2, eccetto al più uno
-  dato il numero di nodi :math:`n`, ha altezza
   :math:`h = \lfloor \log n \rfloor`

Un albero heap non impone una relazione di ordinamento totale fra i
figli di un nodo.

Un albero heap è un *ordinamento parziale*:

-  Riflessivo: ogni nodo è :math:`\ge` di se stesso
-  Antisimmetrico: se :math:`n \ge m` e :math:`m \ge n`, allora
   :math:`m=n`
-  Transitivo: se :math:`n\ge m` e :math:`m \ge r`, allora
   :math:`n\ge r`

Un albero heap può essere rappresentato tramite un *vettore heap*, ossia
memorizzando i nodi dell’albero in un vettore :math:`A` tramite le
regole:

-  la radice viene salvata nel primo slot
-  il padre del nodo :math:`i`, :math:`p(i) = \lfloor i / 2 \rfloor`
-  figlio sinistra del nodo :math:`i`, :math:`l(i) = 2i`
-  il figlio destra del nodo :math:`i`, :math:`r(i) = 2i+1`

Vale:

-  max-heap: :math:`A[i] \ge A[l(i)],\ A[i] \ge A[r(i)]`
-  min-heap: :math:`A[i] \le A[l(i)],\ A[i] \le A[r(i)]`

Dopo l’inserimento di un elemento nella radice in un albero max-heap, è
necessario ripristinare lo stato dell’albero in modo che sia ancora un
max-heap valido (il nodo radice è il nodo con valore maggiore):

::

   maxHeapRestore(Item[] A, int i, int dim)
       int max = i
       if l(i) <= dim and A[l(i)] > A[max] then
           max = l(i)
       if r(i) <= dim and A[r(i)] > A[max] then
           max = r(i)
       if i != max then
           swap(A,i,max)
           maxHeapRestore(A,max,dim)

Dato che ad ogni chiamata vengono eseguiti :math:`O(1)` confronti, e
l’algoritmo viene chiamato ricorsivamente sull’altezza dell’albero pari
a :math:`\lfloor \log n \rfloor`, la complessità dell’algoritmo è:

.. math:: T(n) = O(\log n)

La dimostrazione per questo algoritmo può essere fatta per induzione
sull’altezza. Nel caso base, con :math:`h=0`, l’albero è dato da un solo
nodo che rispetta la proprietà heap, nel passo induttivo assumendo che
gli alberi con altezza :math:`h_2 < h` siano max heap, è facile
dimostrare che anche l’albero di altezza :math:`h` e’ max heap dopo
l’applicazione dell’algoritmo..

Per costruire un albero heap da un vettore :math:`A` da ordinare, si
itera su tutti nodi dell’albero da :math:`\lfloor n/2 \rfloor` fino ad 1
e si chiama :math:`maxHeapRestore(A,i,n)`. Tutti i nodi da :math:`n/2`
in poi sono foglie quindi heap contenenti 1 elemento.

::

   heapBuild(Item[] A, int n)
       for i = n/2 downto 1 do
           swap(A, 1, i)
           maxHeapRestore(A,i)

Per dimostrare la correttezza dell’algoritmo dobbiamo dimostrare
l’invariante del ciclo, ovvero che all’inizio di ogni iterazione i nodi
:math:`[i+1,..,n]` sono radice di uno heap. Per farlo, dobbiamo
dimostrare che questa è vera durante l’inizializzazione con
:math:`i=\lfloor n /2 \rfloor`, che si conserva per ogni iterazione, e
che è vera alla conclusione del ciclo quando :math:`i=0`.

-  inizializzazione: supponiamo che :math:`\lfloor n/2 \rfloor +1` non
   sia una foglia, quindi ha almeno un figlio sinistro
   :math:`2\lfloor n/ 2\rfloor + 2` che ha indice :math:`n+1` oppure
   :math:`n+2`, ma questo è assurdo perché :math:`n` è la dimensione
   massima. Allora il nodo ad indice :math:`i` è una foglia e quindi un
   albero heap.
-  conservazione: è possibile applicare :math:`maxHeapRestore` al nodo
   :math:`i` perché :math:`2i<2i+1\le n` sono entrambi radici di heap.
   Al termine dell’iterazione, tutti i nodi :math:`[i..n]` sono radici
   di heap
-  Conclusione: al termine, :math:`i=0` quindi il nodo 1 è la radice di
   uno heap.

La complessità di :math:`heapBuild()` è :math:`O(n\log n)`, notiamo che
le operazione vengono eseguite un numero decrescente di volte su heap di
altezza crescente, infatti il numero di chiamate segue la serie:

.. math:: T(n)=n/4+n/4+3n/16+...=n\sum_{h=1}^{\log n}\frac{h}{2^h}

questa serie converge a :math:`2n`, inoltre è limitata inferiormente da
:math:`n`, quindi il tempo totale è:

.. math:: T(n)=\Theta(n)

Tramite un albero heap, si può implementare la funzione heapsort che
sorta un albero

::

   HeapSort(Item[] A, int n)
       heapBuild(A,n) % Theta(n)
       for i=n downto 2 do
           % swap the first element of the array (the largest
           % element in the heap) with the final element of
           % the heap
           swap(A,1,i)
           % restore the max heap so that the root is the max
           maxHeapRestore(A,1,i-1) % Theta(log i)

La complessità totale è :math:`\Theta (n\log n)`.

Tramite min/max heap si possono implementare code con priorità. Per
esempio:

::

   PriorityItem
       int priority
       Item value
       int pos

::

   PriorityQueue
       int capacity
       int dim
       PriorityItem[] H
       
       PriorityQueue PriorityQueue(int n)
           PriorityQueue t = new PriorityQueue
           r.capacity = 0
           t.H = new PriorityItem[1..n]
           return t

::

   PriorityItem insert(Item x, int p) % O(log n)
       precondition: dim < capacity
       
       dim = dim + 1
       H[dim] = new PriorityItem()
       H[dim].value = x
       H[dim].priority = p
       H[dim].pos = dim
       int i = dim
       while i > 1 and H[i].proprity < H[p(i)].priority do
           swap(H,i,p(i))
           i = p(i)
       return H[i]

::

   minHeapRestore(PriorityItem[] A, int i, int dim)
       int min = i
       if l(i) <= dim and A[l(i)].priority < A[min].priority then
           min = l(i)
       if r(i) <= dim and A[r(i)].priority < A[min].priority then
           min = r(i)
       if i != min then
           swap(A,i,min)
           minHeapRestore(A,min,dim)

Insiemi disgiunti
^^^^^^^^^^^^^^^^^

In alcune applicazioni siamo interessati a gestire una collezione
:math:`S=\{ S_1,S_2,...,S_k \}` di *insiemi dinamici disgiunti* su cui
fare operazioni di find e merge (anche detti *merge-find set* o MFSet).

-  :math:`\forall i,j: i\ne j \Rightarrow S_i \cap S_j = \emptyset`
-  :math:`\bigcup_{i=1}^{k} S_i = S`, dove :math:`n=|S|`

Ogni insieme è identificato da un *rappresentante* univoco, che è un
qualsiasi membro dell’insieme. Le operazioni di ricerca del
rappresentante su uno stesso insieme devono restituire sempre lo stesso
oggetto.

::

   MFSet:
       MFSet Mfset(int n)  % Crea n componenti {1},..,{n}
       % Restituisce il rappresentante della componente
       % conenente x
       int find(int x)
       % Unisce le componenti che contengono x e y
       merge(int x, int y)

Un’esempio di applicazione è trovare le componenti connesse di un grafo
non orientato dinamico, in cui gli archi vengono aggiunti:

::

   MFSet cc(Graph G)
       MFSet M = Mfset(G.n)
       foreach u in G.V() do
           foreach v in G.adj(u) do
               if M.find(u) != M.find(v) then
                   M.merge(u,v)
       return M

La complessità è :math:`O(n)+m` operazioni :math:`merge`, infatti
vengono fatte al più :math:`n` operazioni merge che sono poco costose.

Vediamo ora due diverse implementazioni di :math:`MFSet`: una con liste
e una con alberi.

Insiemi disgiunti su liste
~~~~~~~~~~~~~~~~~~~~~~~~~~

Usando liste concatenate per implementare :math:`MFSet`, il primo
oggetto di una lista è il rappresentante dell’insieme ed ogni elemento
ha un puntatore all’elemento successivo ed un puntatore al
rappresentante.

-  :math:`find(x)`: semplicemente restituisce il rappresentante di
   :math:`x` ossia il primo oggetto, tempo :math:`O(1)`
-  :math:`merge(x,y)`: si appende la lista che contiene :math:`y` alla
   lista che contiene :math:`x`, modificando i puntatori ai
   rappresentanti nella lista appesa, :math:`O(n)`

Insiemi disgiunti su alberi
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Usando una foresta di alberi, ogni insieme viene rappresentato da un
albero dove ogni nodo contiene l’oggetto salvato ed un puntatore al
padre. La radice è il rappresentante dell’insieme ed ha un puntatore a
se stessa.

-  :math:`merge(x,y)`: si aggancia l’albero radicato in :math:`y` ad
   :math:`x`, modificando il puntatore al padre di :math:`y` in tempo
   :math:`O(1)`
-  :math:`find(x)`: risale la lista dei padri di :math:`x` fino a
   trovare la radice che è il rappresentante, costo :math:`O(n)`

Euristiche
~~~~~~~~~~

Si possono applicare dei metodi per rendere l’algoritmo più velocemente
o trovare una soluzione approssimata qualora i metodi classici siano
troppo lenti. Vediamo tre euristiche che si possono applicare:

-  euristica del peso (Liste): per diminuire il costo dell’operazione
   :math:`merge()`, si può salvare nella lista l’informazione sulla sua
   lunghezza cosi’ da agganciare la lista più corta a quella più lunga.
   E’ possibile dimostrare che il costo è limitato superiormente da
   :math:`O(\log n)`
-  euristica del rango (Alberi): per diminuire il costo dell’operazione
   find si può mantenere informazioni sul rango di ogni nodo ed unire la
   radice dell’albero con rango più basso a quella con il rango più
   alto, così l’altezza resta inalterata. Un albero :math:`MFSet` con
   radice :math:`r` ottenuto tramite euristica sul rango ha almeno
   :math:`2^{rank[r]}` nodi (dimostrazione per induzione sul rango).
   Allora :math:`n\ge 2^{rank[r]} \iff rank[r] \le \log n`. L’operazione
   :math:`find(x)` ha costo :math:`O(\log n)`.
-  euristica della compressione dei cammini (Alberi): per l’operazione
   :math:`find(x)`, l’albero viene appiattito in modo che ricerche
   successive di :math:`x` siano svolte in :math:`O(1)`, ossia i nodi
   hanno più figli sullo stello livello per diminuire il numero di
   livelli.

Se si unisce l’euristica del rango e la compressione dei cammini, si ha
un tempo ammortizzato di :math:`O(1)` sia per :math:`find` che per
:math:`merge`.

Divide et Impera
----------------

Vediamo ora una tecnica di soluzione di problemi chiamata
divide-et-impera. Questa tecnica consiste nel suddividere il problema in
sotto-problemi indipendenti che vengono risolti ricorsivamente
(top-down). Gli algoritmi di questo tipo seguono spesso la seguente
struttura:

-  *divide*: dividi il problema in sotto-problemi più’ piccoli e
   indipendenti
-  *impera*: risolvi i sotto-problemi ricorsivamente
-  *combina*: unisci lo soluzioni dei sottoproblemi

Torri di Hanoi
^^^^^^^^^^^^^^

Le torri di Hanoi è un gioco matematico composto da tre pioli e
:math:`n` dischi di dimensioni diverse. Inizialmente, i dischi sono
impilati in ordine decrescente nel piolo di sinistra. Lo scopo del gioco
è quello di impilare in ordine decrescente i dischi sul piolo di destra
senza mai impilare un disco più grande su uno più piccolo e muovendo al
massimo un disco alla volta.

Una soluzione potrebbe essere la seguente:

::

   hanoi(int n, int src, int dest, int middle)
       if n == 1 then
           print src->dest
       else
           % muovi n-1 dischi da src a middle
           hanoi(n-1, src, middle, dest)
           % muovi l'ultimo disco da src a dest
           print src->dest
           % muovi n-1 dischi da middle a dest
           hanoi(n-1, middle, dest, src)

L’equazione di ricorrenza è:

.. math:: T(n) = 2T(n-1)+1

Che ha costo computazionale :math:`O(2^n)`.

Quicksort
^^^^^^^^^

Quicksort è un algoritmo di ordinamento basato su divide-et-impera, con
caso medio :math:`O(n\log n)` e caso pessimo :math:`O(n^2)`. Il fattore
costante di Quicksort è migliore di Merge Sort, non utilizza memoria
addizionale e vi sono delle euristiche per evitare il caso pessimo,
quindi è spesso preferito ad altri algoritmi. L’algoritmo funziona nel
seguente modo:

-  input: Si prende in input un vettore :math:`A[1 ... n]` con indici
   :math:`start` ed :math:`end` tali che
   :math:`1\le start \le end \le n`
-  divide: Si sceglie un valore :math:`p\in A[start ... end]` detto
   *perno* (pivot). Si spostano tutti gli elementi del vettore
   :math:`A[start ... end]` in modo tale che tutti gli elementi più
   piccoli del perno siano salvati alla sua sinistra nel vettore, e
   tutti gli elementi più grandi siano alla sua destra.
-  impera: si ordinano i due sottovettori :math:`A[start...j-1]` e
   :math:`A[j+1 ... end]` richiamando ricorsivamente QuickSort

::

   int pivot(Item[] A, int start, int end) % O(n)
       Item pivot = A[start]
       int j = start
       for i = start + 1 to end do
           if A[i] < pivot then
               j = j + 1
               swap(A,i,j)
       A[start] = A[j]
       A[j] = pivot
       return j
       
   QuickSort(Item[] A, int start, int end)
       if start < end then
           int j = pivot(A, start, j-1)
           QuickSort(A, start, j-1)
           QuickSort(A, j+1, end)

Costo QuickSort nel caso pessimo, quando il vettore di dimensione
:math:`n` viene diviso in due sottovettori di dimensione :math:`0` e
:math:`n-1`:

.. math:: T(n) = T(n-1) + \Theta (n) = \Theta (n^2)

Costo QuickSort nel caso medio, dato un vettore di dimensione :math:`n`
che viene sempre diviso in due sottoproblemi di dimensione :math:`n/2`:

.. math:: T(n) = 2T(n/2) + \Theta (n) = \Theta (n\log n)

Un’euristica per scegliere un buon pivot che si avvicini al caso medio è
prendere il valore mediano fra il primo elemento, l’ultimo elemento e il
valore nella posizione centrale.

Algoritmo di Strassen
^^^^^^^^^^^^^^^^^^^^^

L’algoritmo di Strassen viene utilizzato per la moltiplicazione di
matrici. Date due matrici :math:`A` e :math:`B` si :math:`n\times n`, si
suddividono in quattro matrici :math:`n/2\times n/2`. Se :math:`n` non è
un multiplo di 2, si aggiungono degli zeri in modo che lo sia.
L’algoritmo di Strassen calcola 7 valori intermedi che permettono di
moltiplicare ricorsivamente le matrici ottenute con meno
moltiplicazioni.

L’equazione di ricorrenza è:

.. math::


   T(n) = \begin{cases}
   1 & n=1 \\
   7T(n/2) + n^2 & n>1
   \end{cases}

Si ottiene un tempo di :math:`\Theta (n^{\log_2 7}) = \Theta(n^{2.81})`
che è migliore della semplice moltiplicazione in :math:`O(n^3)`.
Esistono migliori algoritmi come quello di Coppersmith e Winograd in
:math:`O(n^{2.37})`.

Dynamic Programming
-------------------

Domino
^^^^^^

Scrivere un algoritmo efficiente che prenda in input un intero :math:`n`
e restituisca il numero di possibili disposizioni di :math:`n` tessere
di dimensione :math:`2\times 1` in un rettangolo :math:`2 \times n`.

Definiamo una formula ricorsiva :math:`DP[n]` che permetta di calcolare
il numero di disposizioni possibili quando si hanno :math:`n` tessere.

.. math::

   DP[n] =
   \begin{cases}
   1 & n \le 1 \\
   DP[n-2]+DP[n-1] & n > 1
   \end{cases}

L’equazione di ricorrenza associata è:

.. math::

   T(n) =
   \begin{cases}
   1 & n \le 1 \\
   T(n-1) + T(n-2) + 1 & n > 1
   \end{cases}

La complessità sarebbe :math:`\Theta (2^n)`, ma dato che utilizziamo la
tabella :math:`DP` per memorizzare i risultati possiamo ottenere una
complessità sul tempo di :math:`O(n)` e su spazio di :math:`O(n)`.

::

   int domino(int n)
       DP = new int[0..n]
       DP[0] = DP[1] = 1
       for i=2 to n do
           DP[i] = DP[i-1]+DP[i-2]
       return DP[n]

Posso migliorare ancora lo spazio salvandomi soltanto i due risultati
precedenti durante il ciclo for cosi da avere uno spazio costante su
:math:`n` per ottenere uno spazio che cresce come :math:`O(1)`.

::

   int domino(int n)
       int DP0 = 1
       int DP1 = 1
       int DP2 = 1
       for i=2 to n do
           DP0 = DP1
           DP1 = DP2
           DP2 = DP0 + DP1
       return DP2

Da notare che posso adottare un modello di costo logaritmico per contare
anche il numero di bit necessari per memorizzare i dati di input, che fa
crescere la complessità di tempo e di spazio di un fattore :math:`n`.

Hateville
^^^^^^^^^

Ogni abitante di Hateville :math:`i` ha intenzione di donare una
quantità :math:`D[i]`. ma non intende partecipare ad una raccolta fondi
a cui partecipano uno o entrambi i propri vicini.

Scrivere un algoritmo che dato il vettore di case :math:`D`, restituisca
la quantità massima di fondi che può essere raccolta.

.. math::

   DP[i] =
   \begin{cases}
   0 & i=0 \\
   DP[i] & i=1 \\
   max(DP[i-1], DP[i-2] + D[i])
   \end{cases}

::

   int hateville(int[] D, int n)
       int[] DP = new int[0..n]
       DP[0]=0
       DP[1]=D[1]
       for i=2 to n do
           DP[i]=max(DP[i-1],DP[i-2]+D[i])
       return DP[n]

-  Tempo computazionale: :math:`\Theta(n)`
-  Spazio computazionale: :math:`\Theta(n)`

Zaino
^^^^^

Dato un insieme di oggetti, ognuno caratterizzato da un peso e un
profitto, e uno zaino con un limite di capacita’, individuate un
sottoinsieme di oggetti:

-  il cui peso sia inferiore alla capacita’ dello zaino
-  il valore totale degli oggetti sia massimale

Siano :math:`w[i]` il vettore di pesi, e :math:`p[i]` il vettore di
profitti. Definisco :math:`DP[i]` come il valore massimo di uno zaino
con capienza :math:`i` e i primi :math:`j` oggetti.

.. math::

   DP[i][j] =
   \begin{cases}
   0 & i=0\ ||\ j=0 \\
   - \inf\ & i < 0 \\
   max(DP[i - w[i]][j-1] + p[i], DP[i][j-1]) & altrimenti
   \end{cases}

::

   int knapsack(int[] w, int[] p, int n, int c)
       int[] DP = new int[0..c][0..n]
       for i=0 to c do
           for j=0 to n do
               if w[i] <= c then
                   DP[i][j] = max(DP[i-w[i]][j-1] + [i], DP[i][j-1])
               else
                   DP[i][j] = DP[i][j-1]
       return DP[c][n]

Complessità computazionale: :math:`O(nc)`

Zaino senza limiti
^^^^^^^^^^^^^^^^^^

Dato uno zaino con capacita’ :math:`C` e :math:`n` oggetti
caratterizzati da un peso :math:`w` e un profitto :math:`p`, definiamo
:math:`DP[c]` come il massimo profitto che può essere ottenuto in uno
zaino di capacita’ :math:`c \le C`, senza porre limiti al numero di
volte che un oggetto può essere selezionato.

.. math::

   DP[i] = 
   \begin{cases}
   0 & i=0\ ||\ j=0 \\
   -\inf & j < 0 \\
   argmax_{j \in [0,n)\ and\ w[j] < i }(DP[i-w[j]]+p[j])
   \end{cases}

::

   int knapsack(int[] w, int[] p, int n, int C)
       int[] DP = new int[0..C] = {-1}
       return knapsackRec(w, p, n, C, DP)
       
   int knapsackRec(int[] w, int[] p, int n, int c, int[] DP)
       if c==0 then
           return 0
       if DP[c] < 0 then
           int maxSoFar = 0
           for i =1 to n do
               if w[i] <= c then
                   int val = knapsackRec(w, p, n, c-w[i], DP) + p[i]
                   maxSoFar = max(maxSoFar, val)
           DP[c] = maxSoFar
       return DP[c]

Complessità temporale :math:`O(nC)` e spaziale :math:`\Theta (C)`.

Sottosequenza comune massimale
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Una sequenza :math:`P` è una sottosequenza di :math:`T` se :math:`P` è
ottenuto da :math:`T` rimuovendo uno o più dei suoi elementi. La
sequenza vuota è sottosequenza di ogni altra sequenza. Un sequenza
:math:`X` è una sottosequenza comune di due sequenze :math:`T`,
:math:`U` se è sottosequenza sia di :math:`T` che di :math:`U`. Una
sequenza comune a :math:`T` e :math:`U` è detta sottosequenza comune
massimale se non esiste altra sottosequenza comune :math:`Y` tale che
:math:`Y` sia più lunga di :math:`X`.

Problema: Date due sequenze :math:`T` e :math:`U`, trovare la più lunga
sottosequenza comune tra :math:`T` e :math:`U`.

Definisco :math:`DP[i][j]` come la sottosequenza comune massimale tra le
prime :math:`i` lettere di :math:`T` e le prime :math:`j` lettere di
:math:`U`.

.. math::


   DP[i][j] =
   \begin{cases}
   0 & i=0\ ||\ j=0 \\
   concat(DP[i-1][j-1], T[i]) & T[i] = U[j] \\
   maxlen(DP[i-1][j], DP[i][j-1])  & altrimenti
   \end{cases}

Dimostrazione per assurdo. Date due sequenze :math:`T` e :math:`U` e una
loro sottosequenza comune massimale :math:`X`, sono dati i tre casi:

1. si assuma che i caratteri finali sono uguali. Se :math:`X` non
   comprende il carattere finale, io posso concatenare :math:`X` con il
   carattere finale ed ottenere una sottosequenza comune massimale di
   più grande di quella massima, che è assurdo.
2. si assuma ora che i caratteri finali siano diversi. Per assurdo,
   assumiamo che il massimo tra :math:`T(n-1)` e :math:`U(n-1)` non
   appartenga alla soluzione :math:`X`, allora posso trovare una
   sottostringa che appartiene alla soluzione ed è più grande di X che è
   assurdo.

Versione che restituisce la lunghezza:

::

   int lcs(Item[] T, Item[] U, int n, int m)
       int[][] DP = new int[0..n][0..m]
       for i=1 to n do
           DP[i][0]=0
       for j=0 to m do
           DP[0][j]=0
       for i=1 to n do
           for j=1 to m do
               if T[i]==U[j] then
                   DP[i][j] = DP[i-1][j-1]+1
               else
                   DP[i][j] = max(DP[i-1][j], DP[i][j-1])
       return DP[n][m]

La soluzione può essere ricostruita riguardando la tabella :math:`DP`.

Complessità :math:`O(nm)`.

String matching approssimato
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Siano :math:`P` e :math:`T` due stringhe. Un’occorrenza k-approssimata
di :math:`P` in :math:`T` è una copia di :math:`P` in :math:`T` in cui
sono ammessi k “errori” tra :math:`P` e :math:`T`, del seguente tipo:

-  i corrispondenti caratteri in :math:`P`,\ :math:`T` sono diversi
   (sostituzione di entrambi)
-  un carattere in :math:`P` non è incluso in :math:`T` (inserimento)
-  un carattere in :math:`T` non è incluso in :math:`P` (cancellazione)

Trovare un’occorrenza k-approssimata di :math:`P` in :math:`T` con k
minimo.

Definisco :math:`DP[i][j]` come il numero minimo di errori della
sottostringa di :math:`i` caratteri di :math:`P` sulla sottostringa di
:math:`j` caratteri di :math:`T`.

.. math::


   DP[i][j] =
   \begin{cases}
   0 & i=0 \\
   i & j=0 \\
   DP[i-1][j-1] & P[i]=T[j] \\
   min(DP[i-1][j-1], DP[i][j-1], DP[i-1][j-1]) + 1 & altrimenti
   \end{cases}

Si potrebbe dimostrare per assurdo come nell’algoritmo precedente.
Intuitivamente, se i caratteri sono uguali non abbiamo un errore,
altrimenti l’errore può essere di sostituzione (sostituiamo entrambi
dunque aggiungiamo un errore alle sottostringhe più piccole di 1),
inserimento su T o su P, cancellazione che è simile all’inserimento.

Prodotto di catena di matrici
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Data una sequenza di :math:`n` matrici :math:`A_n` compatibili due a due
al prodotto, vogliamo calcolare il loro prodotto impiegando il più basso
numero possibile di moltiplicazioni scalari.

Osservo che questo problema si riduce ad un problema di
parantesizzazione dove devo trovare il modo migliore di aprire e
chiudere parentesi, ad esempio :math:`((A*(B*C))*D)`. Posso trovare la
parantesizzazione ottima ricorsivamente, dividendo il problema in
sottoproblemi più piccoli per l’intero input. Infatti posso dividere una
parantesizzazione :math:`P` di :math:`A` all’indice :math:`k` tale che:

.. math:: P[i..j]=P[i..k] * P[k+1..j]

posso iterare su tutti i k per trovare la parantesizzazione ottima.

Definisco :math:`DP[i][j]` come il minimo numero di moltiplicazioni
scalari necessarie per calcolare il prodotto :math:`P[i..j]`:

.. math::


   DP[i][j] =
   \begin{cases}
   0 & i=j \\
   min_{i\le k < j}(DP[i][k] + DP[k+1][j] + c_{i-1}*c_k*c_j) & i < j
   \end{cases}

Costo computazionale :math:`O(n^3)`. Possiamo ricostruire la soluzione
salvandoci :math:`last[i][j]` che contiene la parantizzazione ottima
dopo aver iterato su :math:`k`.

Insieme indipendente di intervalli pesati
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Siano dati :math:`n` intervalli distinti della retta reale, aperti a
destra, dove all’intervallo :math:`i` è associato un profitto
:math:`w_i`. Trovare un insieme indipendente di peso massimo, ovvero un
sottoinsieme di intervalli disgiunti tra loro tale che la somma dei loro
profitti sia la più grande possibile.

Osservo che posso ordinare gli intervalli per valore massimo poi
applicare dynamic programming:

.. math::


   DP[i] = \begin{cases}
   0 & i=0 \\
   max(DP[pred[i]] + w[i], DP[i-1])
   \end{cases}

Dove :math:`pred(i)` è un vettore pre-calcolato utilizzando binary
search sui primi :math:`i` intervalli e contiene l’intervallo che si
avvicina di più all’intervallo :math:`i`. Dato che devo ordinare,
calcolare i precedenti e iterare su :math:`DP` la complessità sarà
:math:`O(nlogn + nlogn + n) = O(nlogn)`.

Per concludere, un approccio generale per decidere che tecnica
utilizzare è il seguente:

-  Se non contiene sotto-problemi ripetuti: divide et impera
-  Se invece bisogna risolverli tutti: programmazione dinamica
-  Se bisogna risolverne solo alcuni: memoization

Shortest Path
-------------

Dato un grafo orientato :math:`G=(V, E)`, un nodo sorgente s e una
funzione di peso :math:`w: E \rightarrow R`, trovare un cammino
:math:`p=<v_1, v_2, ..., v_k>` con :math:`k>1` con costo minimo. Il
costo è dato da :math:`w(p)=\sum_{i=2}^k w(v_{i-1}, v_i)`.

Sorgente singola
^^^^^^^^^^^^^^^^

Albero di copertura
~~~~~~~~~~~~~~~~~~~

Dato un grafo :math:`G=(V,E)`, definiamo l’albero di copertura :math:`T`
come un albero con :math:`V` vertici e :math:`E'\subseteq E` lati.

Albero dei cammini minimi
~~~~~~~~~~~~~~~~~~~~~~~~~

Definiamo l’albero dei cammini minimi l’albero di copertura radicato in
:math:`s` avente un cammino da :math:`s` a tutti i nodi raggiungibili da
:math:`s`. Una soluzione e’ *ammissibile* se può essere descritta da un
albero di copertura :math:`T` radicato in :math:`s` e da un vettore di
distanza :math:`d`, i cui valori :math:`d[u]` rappresentano il costo del
cammino da :math:`s` a :math:`u` in :math:`T`.

Teorema di Bellman
^^^^^^^^^^^^^^^^^^

Una soluzione ammissibile :math:`T` è ottima se e solo se:

-  :math:`d[v]=d[u]+w(u, v)` per ogni arco :math:`(u, v)\in T`
-  :math:`d[v]\le d[u]+w(u, v)` per ogni arco :math:`(u, v)\in E`

Dimostriamo per assurdo. Nel primo caso, se l’arco non si trovasse in
:math:`T` allora esisterebbe un grafo :math:`G` con un cammino da
:math:`s` a :math:`v` più corto di :math:`T` che è assurdo. Nel secondo
caso, assumendo che non valga posso trovare un arco che mi rende il
percorso più corto di quello minimo che è assurdo.

Algoritmo Generico
^^^^^^^^^^^^^^^^^^

::

   shortestPath(Graph G, Node s)
       DataStructure S = DataStructure(); S.add(s)
       while not S.isEmpty() do
           int u = S.extract()
           b[u] = false
           foreach v in G.adj(u) do
               if  d[u]+G.w(u, v) < d[v] then
                   if not b[v] then
                       S.add(v)
                       b[v] = true
                   else
                       % Azione da svolgere nel caso v sia gia presente in S
                   T[v] = u
                   d[v] = d[u]+G.w(u, v)
       return (T, d)

Implementazione con Priority Queue
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

::

   shortestPath(Graph G, Node s)
       DataStructure Q = PriorityQueue(); Q.insert(s, 0)
       while not Q.isEmpty() do
           int u = Q.deleteMin()
           b[u] = false
           foreach v in G.adj(u) do
               if  d[u]+G.w(u, v) < d[v] then
                   if not b[v] then
                       Q.insert(v, d[u]+G.w(u, v))
                       b[v] = true
                   else
                       Q.decrease(v, d[u]+G.w(u, v))
                   T[v] = u
                   d[v] = d[u]+G.w(u, v)
       return (T, d)

Costo computazionale con priority queue basata su:

-  vettore (**Dijkstra**): :math:`O(n^2)`.
-  heap binario (**Johnson**): :math:`O(mlong)`
-  Heap di Fibonacci (**Fredman-Tarjan**): :math:`O(m+nlogn)`

Coda - Bellam-Ford-Moore
~~~~~~~~~~~~~~~~~~~~~~~~

Computazionalmente più pesante di Dijkstra ma funziona anche con archi
di peso negativo.

::

   shortestPath(Graph G, Mode s)
       Queue Q = Queue(); Q.enqueue(s)
       while not Q.isEmpty() do
           u = Q.dequeue()
           b[u]=false
           foreach v in G.adj(u) do
               if d[u]+G.w(u, v) < d[v] then
                   if not b[v] then
                       Q.enqueue(v)
                       b[v]=true
                   T[v]=u
                   d[v]=d[u]+G.w(u, v)
       return (T, d)

Costo: :math:`O(nm)`.

Casi speciali - DAG
~~~~~~~~~~~~~~~~~~~

I cammini minimi di un DAG sono sempre ben definiti; anche in presenza
di pesi negativi, non esistono cicli negativi. E’ possibile rilassare
gli archi in ordine topologico, una volta sola.

::

   (int[], int[]) shortestPath(Graph G, Node s)
       int[] d = new int[1...G.n]
       int[] T = new int[1...G.n]
       foreach u in G.V()-{s} do
           T[u]=nil
           d[i]=+inf
       T[s]=nil
       d[s]=0
       Stack S = topsort(G)
       while not S.isEmpty() do
           u = S.pop()
           foreach v in G.adj(u) do
               if d[u]+G.w(u, v) < d[u] then
                   T[v]=u
                   d[v]=d[u]+G.w(u, v)
       return (T, d)

Riassunto:

-  BFS: :math:`O(m+n)` senza pesi
-  Dijkstra: :math:`O(n^2)` pesi positivi, grafi densi
-  Johnson: :math:`O(mlogn)` pesi positivi, grafi sparsi
-  Fredman-Tarjan: :math:`O(m+nlogn)` pesi positivi, grafi densi,
   dimensioni molto grandi
-  Bellman-Ford: :math:`O(mn)` Pesi negativi
-  DAG: :math:`O(m+n)`
-  Bernstein, Nanongkai Willf-Nilsen: :math:`O(mlog^8nlogW)` pesi
   negativi, interi

Sorgente multipla
^^^^^^^^^^^^^^^^^

Posso ripetere gli algoritmi precedenti più volte.

-  Dijkstra: :math:`O(n * n^2)` pesi positivi, grafi densi
-  Johnson: :math:`O(n * mlogn)` pesi positivi, grafi sparsi
-  Bellman-Ford: :math:`O(n * mn)` Pesi negativi

Floyd-Warshall
^^^^^^^^^^^^^^

Sia :math:`k` un valore in :math:`\{ 0,...,n \}`. Diciamo che un cammino
:math:`p_{xy}^k` è un cammino minimo k-vincolato fra :math:`x` e
:math:`y` se esso ha il costo minimo fra tutti i cammini fra :math:`x` e
:math:`y` che non passano per nessun vertice in
:math:`v_{k+1}, ..., v_n`. Assumiamo che esista un ordinamento fra i
nodi del grafo. Denotiamo con :math:`d^k[x][y]` il costo totale del
cammino minimo k-vincolato fra :math:`x` e :math:`y` se esiste.

.. math::


   d^k[x][y] =
   \begin{cases}
   w(x, y) & k=0 \\
   min(d^{k-1}[x][y], d^{k-1}[x][k] + d^{k-1}[k][y]) & k > 0
   \end{cases}

Chiusura transitiva
~~~~~~~~~~~~~~~~~~~

La chiusura transitiva :math:`G*=(V, E*)` di un grafo :math:`G=(V, E)` è
il grafo orientato tale che :math:`(u, v)\in E*` se e solo se esiste un
cammino da :math:`u` a :math:`v` in :math:`G`.

.. math::


   M^k[x][y] =
   \begin{cases}
   M[x][y] & k=0 \\
   M^{k-1}[x][y]\ or\ (M^{k-1}[x][k]\ and\ M^{k-1}[k][y]) & k > 0
   \end{cases}

Greedy
------

La tecnica greedy può essere utilizzata se fra le molte scelte
possibili, ne può essere facilmente individuata una che porta
sicuramente alla soluzione ottima. Inoltre il problema deve avere
sottostruttura ottima: fatta tale scelta, resta un sottoproblema con la
stessa struttura del problema principale.

L’approccio greedy si riassume in:

-  Evidenziare i “passi di decisione” trasformando il problema di
   ottimizzazione in un problema di scelte successive.
-  Evidenziare una possibile scelta ingorda dimostrandola rispetto al
   “principio della scelta ingorda”.
-  Evidenziare la sottostruttura ottima dimostrando che la soluzione
   ottima del problema “residuo” dopo la scelta ingorda può essere unito
   a tale scelta.
-  Scrittura codice: top-down, anche in maniera iterativa e con
   possibile pre-processing dell’input.

Insieme indipendente di intervalli
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Sia :math:`S=\{ 1, 2, .., n \}` un insieme di intervalli della retta
reale. Ogni intervallo :math:`[a_i, b_i)`, con :math:`i\in S`, è chiuso
a sinistra e aperto a destra con :math:`a_i` tempo di inizio e
:math:`b_i` tempo di fine. Un insieme indipendente massimale è un
**sottoinsieme di massima cardinalità** formato da intervalli tutti
disgiunti tra loro.

Possiamo risolvere questo problema con la programmazione dinamica,
oppure possiamo dimostrare che esiste una scelta ingorda che porta alla
soluzione ottima. Vediamo entrambi gli approcci

Soluzione con Programmazione Dinamica
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Si assuma che gli intervalli siano ordinati per tempo di fine. Definiamo
il sottoproblema :math:`S[i..j]` come l’insieme di intervalli che
iniziano dopo la fine di :math:`i` e finiscono prima dell’inizio di
:math:`j`:

.. math:: S[i..j] = \{ k | b_i \le a_k < b_k \le a_j \}

Aggiungiamo due intervalli fittizi:

-  intervallo :math:`0: b_i = -\inf`:
-  intervallo :math:`n+1: a_{n+1}=+\inf`

Allora il problema iniziale corrisponde al problema :math:`S[0,n+1]`.
Supponiamo che :math:`A[i..j]` sia una soluzione ottimale di
:math:`S[i..j]` e sia :math:`k` un intervallo che appartiene a
:math:`A[i..j]`; allora:

-  Il problema :math:`S[i..j]` viene suddiviso in due sottoproblemi
   :math:`S[i..k]` e :math:`S[k..j]`.
-  :math:`A[i..j]` contiene le soluzioni ottimali di :math:`S[i..k]` e
   :math:`S[k..j]`. Inoltre
   :math:`A[i..j] = A[i..k] \cup \{ k \} \cup A[k..j]`

Ne segue che possiamo calcolare :math:`A` ricorsivamente nel seguente
modo:

.. math::


   DP[i][j] =
   \begin{cases}
   0 & S[i..j]=\emptyset \\
   max_{k\in S[i..j]}(DP[i][k]+DP[k][j]+1) & altrimenti
   \end{cases}

Complessità :math:`O(n^3)`. Un’alternativa potrebbe essere utilizzare la
soluzione :math:`O(nlogn)` già vista nel caso di intervalli pesati,
ponendo il peso a 1.

Soluzione Greedy
~~~~~~~~~~~~~~~~

Teorema: Sia :math:`S[i..j]` un sottoproblema non vuoto, e :math:`m`
l’intervallo di :math:`S[i..j]` con **minor tempo di fine**, allora:

-  il sottoproblema :math:`S[i..m]` è vuoto
-  :math:`m` è compreso in qualche soluzione ottima di :math:`S[i..j]`

*Dimostrazione cut-and-paste*:

Vale:

-  per definizione di intervallo: :math:`a_m < b_m`
-  dato che :math:`m` ha minor tempo di fine:
   :math:`\forall k\in S[i..j]: b_m \le b_k`
-  dalle precedenti, per transitività’ vale anche:
   :math:`\forall k\in S[i..j]: a_m < b_k`

Se nessun intervallo in :math:`S[i..j]` termina prima di :math:`a_m`,
che ma minor tempo di fine, allora :math:`S[i..m] = \emptyset`. Sia
:math:`A'[i..j]` una soluzione ottima di :math:`S[i..j]`. Sia :math:`m'`
l’intervallo con minor tempo di fine in :math:`A'[i..j]`. Sia
:math:`A[i..j]=(A'[i..j]-\{ m' \})\cup \{ m \}` una nuova soluzione
ottenuta togliendo :math:`m'` e aggiungendo :math:`m` ad
:math:`A'[i..j]`, infatti dato che :math:`m` e’ l’intervallo con minor
tempo di fine si :math:`S` significa che lo e’ anche per :math:`A'`.
Allora :math:`A[i..j]` è una soluzione ottima che contiene :math:`m`, in
quanto ha la stessa dimensione di :math:`A'[i..j]` e gli intervalli sono
indipendenti. Dunque :math:`m` e’ nella soluzione ottima.

Posso fare una scelta ingorda selezionando l’attivita’ :math:`m` con il
minor tempo di fine.

::

   Set independentSet(int[] a, int[] b)
       {ordina a e b in modo che b[1] <= b[2] <= .. <= b[n]}
       Set S = Set()
       S.insert(1)
       int last = 1
       for i=2 to n do
           if a[i]>=b[last] then
               S.insert(i)
               last = i
       return S

Costo :math:`O(nlogn)` se l’input non è ordinato, altrimenti
:math:`O(n)`.

Resto
^^^^^

Dato un’insieme di “tagli” di monete memorizzati in un vettore di interi
positivi :math:`t[1..n]` e un intero :math:`R` rappresentante il resto
che dobbiamo restituire. Trovare il più piccolo numero intero di pezzi
necessari per dare un resto di :math:`R` centesimi utilizzando i tagli
disponibili, assumendo di avere un numero illimitato di monete per ogni
taglio. Formalmente, trovare un vettore :math:`x` di interi non negativi
tale che :math:`R=\sum_{i=1}^n x[i]t[i]` e :math:`m=\sum_{i=1}^nx[i]` ha
valore minimo.

Soluzione programmazione dinamica
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Risolviamo prima il problema con la programmazione dinamica.
Sottostruttura ottima: Sia :math:`S(i)` il problema di dare un resto
pari ad :math:`i`. Sia :math:`A(i)` una soluzione ottima del problema
:math:`S(i)`, rappresentata da un multi-insieme; sia :math:`j\in A(i)`.
Allora, :math:`S(i-t[j])` è un sottoproblema di :math:`S(i)`, la cui
soluzione ottima è data da :math:`A(i)-\{ j \}`.

.. math::


   DP[i]=
   \begin{cases}
   0 & i=0 \\
   min_{j\in R\ and\ t[j]<i}(DP[i-t[j]])+1 & altrimenti
   \end{cases}

Complessità :math:`O(nR)`.

.. _soluzione-greedy-1:

Soluzione greedy
~~~~~~~~~~~~~~~~

Scelta ingorda: Selezionare la moneta :math:`j` più grande tale per cui
:math:`t[j]\le R`, e poi risolvere il problema :math:`S(R-t[j])`.

Proviamo ora a dimostrare una soluzione ingorda. Deve essere dimostrata
per ogni scelta di monete, prendiamo come esempio
:math:`t=[50, 10, 5, 1]`.

Sia :math:`x` una qualunque soluzione ottima, quindi
:math:`R=\sum_{i=1}^n x[i]t[i]` e :math:`m=\sum_{i=1}^nx[i]` ha valore
minimo. Vale che :math:`t[k]x[k] < t[k-1]`, altrimenti basterebbe
sostituire un certo numero di monete di taglia :math:`t[k]` con quelle
del taglio :math:`t[k-1]`. Questo significa che per ogni moneta
:math:`k`, vi e’ una quantita’ di monete :math:`x[k]` massima per cui ha
senso prendere :math:`k` invece che :math:`k-1`. Possiamo calcolarla nel
seguente modo:

-  :math:`t[2]x[2] = 10x[2] < t[1]=50 \rightarrow x[2] < 5`
-  :math:`t[3]x[3]=5x[3]<t[2]=10\rightarrow x[3]<2`
-  :math:`t[4]x[4]=1x[4]<t[3]=5\rightarrow x[4]<5`

Per dimostrare che scegliere :math:`k` e’ la possibilità migliore,
dobbiamo mostrare che :math:`t[k]` e’ migliore di scegliere il massimo
valore sensato :math:`x[i]` per ogni moneta con valore più piccolo di
:math:`k`, :math:`i > k`. In modo più formale: sia :math:`m_k` la somma
delle monete di taglio inferiore a :math:`t[k]`,
:math:`m_k = \sum_{i=k+1}^4x[i]t[i]`. Se dimostriamo che
:math:`\forall k: m_k < t[k]`, allora la soluzione (ottima) è proprio
quella calcolata dall’algoritmo.

-  :math:`m_4 = 0 < 1 = t[4]`
-  :math:`m_3 = x[4]*1 + m_4 \le 4*1+m_4 < 4+1 = 5 = t[3]`
-  :math:`m_2 = x[3]*5+m_3 \le 1*5+m_3 < 5+5 = 10 = t[2]`
-  :math:`m_1 = x[2]*10+m_2 \le 4*10+m_2 < 40+10 = 50 = t[1]`

Scheduling
^^^^^^^^^^

Supponiamo di avere un processore e :math:`n` job da eseguire su di
esso, ognuno caratterizzato da un tempo di esecuzione :math:`t[i]` noto
a priori. Trovare una sequenza di esecuzione che minimizzi il tempo di
completamento medio definito come
:math:`\frac{1}{n}\sum_{j=0}^n \sum_{i=1}^jt[A[i]]` dove il vettore
:math:`A[1..n]` contiene una permutazione di :math:`\{ 1, ..., n \}`.

Teorema: Scelta greedy: esiste una soluzione ottima :math:`A` in cui il
job con minor tempo di fine :math:`m` si trova in prima posizione
(:math:`A[1]=m`). Teorema: sottostruttura ottima: Sia :math:`A` una
soluzione ottima di un problema con :math:`n` job, in cui il job con
minor tempo di fine :math:`m` si trova in prima posizione. La
permutazione dei seguenti :math:`n-1` job in :math:`A` è una soluzione
ottima al sottoproblema in cui il job :math:`m` non viene considerato.

Dimostrazione: Si consideri una permutazione ottima :math:`A`, sia
:math:`m` la posizione in :math:`A` in cui si trova il job con minor
tempo di fine. Si consideri una permutazione :math:`A'` in cui il job in
posizione 1, :math:`m` vengono scambiati. Osserviamo che il tempo di
completamento medio di :math:`A'` è minore o uguale al tempo di
completamento medio di :math:`A`, questo e’ facile da mostrare con un
esempio, infatti se :math:`A[m]` ha un tempo di completamento :math:`x`
e :math:`A[1]` ha un tempo di completamento :math:`y`, allora il tempo
di completamento dei jobs prima di :math:`m` :math:`t[1..m]` saranno
accorciati di :math:`y-x` e la media sara’ minore. Poiché :math:`A` è
ottima, :math:`A'` non può avere tempo di completamento minore e quindi
anche :math:`A'` è ottima.

Zaino frazionario
^^^^^^^^^^^^^^^^^

Dati un’intero positivo :math:`C` che rappresenta la capacita’ dello
zaino, e :math:`n` oggetti ognuno con un profitto :math:`p` e un peso
:math:`w` in :math:`\mathbb{Z^+}`.

Zaino 0/1: Trovare un sottoinsieme :math:`S` di :math:`\{ 1, ..., n \}`
di oggetti tale che il loro peso totale non superi la capacita’ massima
e il loro profitto totale sia massimo.

Zaino reale (o frazionario): è possibile prendere frazioni di oggetti.

Scelta ingorda: Si possono ordinare gli oggetti per il rapporto profitto
su peso e prenderli in questo ordine, se vi è abbastanza capacita’.

Compressione di Huffman
^^^^^^^^^^^^^^^^^^^^^^^

In un codice a prefisso, **nessun codice è prefisso di un altro
codice**. Ad esempio con
:math:`a\rightarrow 0,\ b\rightarrow 10,\ c\rightarrow 11` possiamo
codificare :math:`ababca` con :math:`100100110`.

L’algoritmo di Huffman è ottimo per costruire codici prefissi.

L’algoritmo di decodifica può essere visto come l’attraversamento di un
albero binario, ed è il seguente:

::

   parti dalla radice
   while file non è finito do
       leggi un bit
       if bit è zero then
           vai a sinistra
       else
           vai a destra
       if nodo foglia then
           stampa il carattere
           torna alla radice

Numero di bit richiesti
~~~~~~~~~~~~~~~~~~~~~~~

Sia :math:`T` un albero che rappresenta la codifica. Per ogni
:math:`c\in \Sigma`, sia :math:`d_T(c)` la profondità della foglia che
rappresenta :math:`c`. Il codice per :math:`c` richiedera’ allora
:math:`d_T(c)` bit. Se :math:`f[c]` e’ il numero di occorrenze di
:math:`c` in :math:`F`, allora la dimensione della codifica e’:

.. math:: C(F,T)=\sum_{c\in \Sigma} f[c]\cdot d_T(c)

Algoritmo di Huffman
~~~~~~~~~~~~~~~~~~~~

Dato un file :math:`F` composto da caratteri nell’alfabeto :math:`\sum`.
Vogliamo minimizzare la lunghezza dei caratteri che compaiono più
frequentemente.

Possiamo procedere nel seguente modo:

-  costruiamo un nodo foglia per ogni carattere, etichettato con la
   propria frequenza
-  rimuoviamo i due nodi con frequenza minore :math:`f_x, f_y`
-  creiamo un nodo con etichetta “-” e frequenza :math:`f_x+f_y`
-  colleghiamo i due nodi rimossi con il nuovo nodo
-  aggiungiamo il nodo cosi’ creato all’insieme
-  si termina quanto resta un solo nodo sul primo livello
-  al termine, si etichettano gli archi dell’albero con un bit
   :math:`0,1`.

Algoritmo:

::

   Tree huffman(int[] c, int[] f, int n)
       PriorityQueue Q = MinPriorityQueue()
       for i=1 to n do
           Q.insert(Tree(c[i], f[i]), f[i])
       for i=1 to n-1 do
           z1 = Q.deleteMin()
           z2 = Q.deleteMin()
           z = Tree(nil, z1.freq + z2.freq)
           z.left = z1
           z.right = z2
           Q.insert(z, z.freq)
       return Q.deleteMin()    

*Scelta greedy*: scegliere due elementi :math:`x` e :math:`y` con la
frequenza più bassa conduce sempre ad una soluzione ottimale.

*Sottostruttura ottima*: dato un problema sull’alfabeto :math:`\Sigma`,
e’ possibile costruire un sottoproblema su un alfabeto più piccolo.

*Dimostrazione*: come per le dimostrazioni precedenti, procediamo
trasformando una soluzione ottima. Si assume di avere una codifica
ottima :math:`T` con i due caratteri di frequenza più bassa :math:`a` e
:math:`b` diversi da :math:`x` e :math:`y`. Senza perdita di generalità,
assumiamo che :math:`f[x]<f[y]` e :math:`f[a]<f[b]`. Dato che :math:`x`
e :math:`y` hanno frequenza più bassa, vale :math:`f[x] < f[a]`,
:math:`f[y] < f[b]`. Scambiando :math:`x` con :math:`a` ottenendo una
nuova codifica :math:`T'`, e :math:`y` con :math:`b` ottenendo
:math:`T''`. Possiamo dimostrare che
:math:`C(f,T'') \le C(f,T')\le C(f,T)`, infatti espandendo l’equazione
:math:`C(f,T)-C(f,T')` con la definizione abbiamo che come risultato
viene maggiore o uguale di :math:`0` (i passaggi non vengono riportati
qui). Allora :math:`C(f,T)\le C(f,T')` allo stesso modo per :math:`T''`,
dunque :math:`T''` e’ ottimo.

Alberi di copertura di peso minimo
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Dato un grafo pesato, determinare come interconnettere tutti i suoi nodi
minimizzando il costo del peso associato ai suoi archi.

.. _algoritmo-generico-1:

Algoritmo Generico
~~~~~~~~~~~~~~~~~~

Definizioni:

-  Un arco :math:`(u, v)` è detto *sicuro* per A se
   :math:`A \cup {(u, v)}` è ancora un sottoinsieme di qualche albero di
   connessione minimo
-  Un *taglio* di un grafo non orientato è una partizione dei suoi nodi
   in due sottoinsiemi disgiunti.
-  Un arco che attraversa un taglio è detto *leggero* se il suo peso è
   minimo fra i pesi degli archi che attraversano il taglio.

Teorema: Sia :math:`G=(V,E)` un grafo non orientato e connesso. Sia
:math:`w: V\times V\rightarrow \mathbb{R}`. Sia :math:`A\subseteq E` un
sottoinsieme contenuto in un qualche albero di copertura minimo per
:math:`G`, sia :math:`(S, V-S)` un qualunque taglio che rispetta
:math:`A`. Sia :math:`(u, v)` un arco leggero che attraversa il taglio.
Allora l’arco :math:`(u, v)` è sicuro per :math:`A`.

Dimostrazione: Sia T un albero di copertura minimo che contiene
:math:`A`. Esistono due casi

-  :math:`(u, v) \in T`, allora :math:`(u, v)` è sicuro per :math:`A`
-  :math:`(u, v)\notin T`: trasformiamo :math:`T` in un albero
   :math:`T'` contenente :math:`(u, v)` e dimostriamo che :math:`T'` è
   un albero di copertura minimo.

Se :math:`(u, v)` non appartengono a :math:`T`, allora ci deve essere un
arco :math:`(x, y)` che appartiene e chiude il taglio. Allora rimuovo
:math:`(x, y)` e aggiungo :math:`(u, v)` e lo chiamo :math:`T'`. Per
definizione, :math:`(u, v)` è un arco leggero (è il minimo tra tutti gli
archi tra i due tagli), allora :math:`T'` è minimo.

Algoritmo di Kruskal
~~~~~~~~~~~~~~~~~~~~

Ordiniamo gli archi in modo crescente. Ogni volta, aggiungo alla foresta
l’arco di peso minimo fino ad avere n-1 archi, evitando cicli. NOTA: Uso
MFSET.

::

   Set kruskal(Edge[] A, int n, int m)
       Set T = Set()
       Mfset M = Mfset(n)
       % ordina A per peso
       int count = 0
       int i=1
       % Termina quando l'albero ha n-1 archi
       % o non ci sono piu' archi
       while count < n-1 and i <= m do
           if M.find(A[i].i) != M.find(A[i].v) then
               M.merge(A[i].w, A[i].v)
               T.insert(A[i])
               count = count + 1
           i = i + 1
       return T

gist: itero su n-1 archi in ordine. Li aggiungo alla soluzione se
connettono due componenti sconnesse tra di loro.

Tempo computazionale: :math:`O(mlogn)`

Algoritmo di Primm
~~~~~~~~~~~~~~~~~~

L’algoritmo di Prim procede mantenendo in :math:`A` un singolo albero la
cui frontiera cresce fino a quando non ricopre tutti i vertici.

-  parto da un nodo a caso e prendo il minimo tra tutti gli edges nella
   frontiera senza fare cicli (sono tutti gli archi che posso
   attraversare da qualsiasi nodo nella mia componente). Continuo avanti
   finché non ho collegato tutti i nodi.

Uno una coda di priorità. Tempo :math:`O(mlogn)`

Disjoint sets
-------------

API:

::

   % Crea n componenti {1},...,{n}
   MFSET Mfset(int n)

   % Restituisce il rappresentante della componente contentente x
   int find(int x)

   % Unisce le componenti che contengono x e y
   merge(int x, int y)

Un’esempio di applicazione è risolvere il problema di trovare le
componenti connesse di un grafo non orientato dinamico, ossia che cambia
nel tempo. Osserviamo che possiamo iterare su tutti i nodi, e chiamare
merge su tutti i suoi nodi adiacenti qualora non avessero lo stesso
rappresentante. Questo ha una complessità di :math:`O(n)+m` volte
:math:`merge()`.

Implementazione su liste
^^^^^^^^^^^^^^^^^^^^^^^^

Possiamo implementare disjoint sets in modo tale che ogni insieme viene
rappresentato da una lista concatenata, dove il primo elemento è il
rappresentante dell’insieme e ogni nodo ha un puntatore al
rappresentante, un puntatore all’oggetto successivo e l’oggetto stesso.

-  :math:`find(x)` richiede :math:`O(1)`
-  :math:`merge(x)` richiede :math:`O(n)`

Implementazione su alberi
^^^^^^^^^^^^^^^^^^^^^^^^^

Possiamo implementare disjoint sets in modo tale che ogni insieme viene
rappresentato da un albero, dove la radice è il rappresentante
dell’insieme e ogni cono contiene un oggetto ed un puntatore al padre.
Senza ribilanciare l’albero al merge, vale:

-  :math:`find(x)` richiede :math:`O(n)`
-  :math:`merge(x)` richiede :math:`O(1)`

.. _euristiche-1:

Euristiche
^^^^^^^^^^

Le tecniche euristiche vengono utilizzate per trovare una soluzione
approssimata, qualora i metodi classici falliscano nel trovare una
soluzione esatta.

Possiamo applicare tre euristiche nel caso degli insiemi disgiunti:

-  Euristica sul peso (Liste)
-  Euristica del rango (Alberi)
-  Euristica della compressione dei cammini (Alberi)
-  Rango + Compressione dei Cammini

Euristica sul peso (Liste)
~~~~~~~~~~~~~~~~~~~~~~~~~~

Durante la :math:`merge()` si aggancia la lista più’ corta a quella più
lunga, salvandosi la lunghezza della lista. E’ possibile dimostrare che
il costo di :math:`merge()` è limitato superiormente da :math:`O(logn)`.

Euristica del rango (Alberi)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Ogni nodo :math:`x` mantiene informazioni sul proprio rango ossia
l’altezza tra :math:`x` e la foglia più bassa discendente da :math:`x`.
Quando facciamo :math:`merge()` si aggancia l’albero con rango più basso
all’albero con rango più alto. Vale che un albero con radice :math:`r`
ottenuto tramite euristica sul rango ha almeno :math:`2_{rank[r]}` nodi.
Dimostriamo questo in modo induttivo, partendo dal caso base dove tutti
gli alberi hanno un nodo singolo con rank 0, infatti :math:`2^0=1`, e
per induzione assumendo la tesi e mergando due alberi :math:`x` e
:math:`y` (sia con i loro rank uguali che diversi) il cui numero di nodi
è :math:`\ge 2^{rank[x]}+2^{rank[y]}` è sicuramente maggiore di
:math:`2^{rank[x]}`. Ne consegue che il rank è più piccolo di
:math:`log(n)` dunque l’operazione :math:`find(x)` ha costo
:math:`O(logn)`.

Euristica della compressione dei cammini (Alberi)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

L’albero viene “appiattito” in modo che ricerche successive di :math:`x`
siano svolte in :math:`O(1)`.

Rango + compressione dei cammini
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Se applichiamo entrambe le ultime due euristiche, vale che il rango non
è più l’altezza del nodo, ma il limite superiore all’altezza del nodo
(non c’è più bisogno di calcolare il rango corretto). Questo ha una
complessita’ di :math:`O(m*\alpha (n))` dove :math:`\alpha (n)` è la
funzione inversa di Ackermann e cresce lentamente.

Backtracking
------------

In alcuni problemi è richiesto o necessario esplorare l’intero spazio
delle soluzioni ammissibili:

-  **Enumerazione**: elencare tutte le soluzioni ammissibili
-  **Ricerca**: Trovare una soluzione ammissibile in uno spazio delle
   soluzioni molto grande
-  **Conteggio**: Contare tutte le soluzioni ammissibili
-  **Ottimizzazione**: trovare una delle soluzioni ammissibili migliori
   rispetto ad un certo criterio di valutazione

L’idea dietro a Backtracking è “prova a fare qualcosa; se non va bene,
disfalo e prova qualcos’altro”.

Enumerazione
^^^^^^^^^^^^

Schema generale dell’algoritmo:

::

   enumeration(<Dati>, Item[] S, int i, <dati_parziali>)
       % Verifica se S[1..i-1] contiene una soluzione ammissibile
       if accept(<Dati>, S, i, <dati_parziali>) then
           processSolution(<Dati>, S, i, <dati_parziali>)
       else
           % Calcola l'insieme delle scelte
           Set C = choices(<Dati>, S, i, <dati_parziali>)
           for c in C do
               S[i] = c
               enumeration(<Dati>, S, i+1, <dati_parziali>)

Sottoinsiemi e permutazioni
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Elencare tutti i sottoinsiemi dell’insieme :math:`\{ 1, ..., n \}`.

::

   subsets(int n)
       int[] S = new int[1...n]
       subsetRec(n, S, 1)

   subsetRec(int n, int[] S, int i)
       if i > n then
           print(S, n)
       else
           Set C = {0, 1}
           foreach c in C do
               S[i] = c
               subsetRec(n, S, i+1)

Tempo computazionale :math:`\Theta (n2^n)`. Stampa tutte le permutazioni
di un insieme A

::

   permutations(Set A)
       int n = size(A)
       int[] S = new int[1..n]
       permRec(A, S, 1)

   permRec(Set A,  Item[] S, int i)
       if A.isEmpty() then
           print S
       else
           Set C = copy(A)
           foreach c in C do
               S[i] = c
               A.remove(c)
               permRec(A, S, i+1)
               A.insert(c)

Con costo di stampa :math:`\Theta (n)`, Costo delle copie lungo un
cammino radice-foglia :math:`O(n^2)` e numero di foglie :math:`n!`
otteniamo una complessità :math:`O(n^2n!)`.

Una soluzione alternativa allo stesso problema sarebbe la seguente:

::

   permRec(Item[] S, int i)
       if i == 1 then
           println S
       else
           for j=1 to i do
               swap(S, i, j)
               permRec(S, i-1)
               swap(S, i, j)

Costo totale: :math:`\Theta (n n!)`.

Se invece volessi elencare tutti i sottoinsiemi di :math:`k` elementi in
un insieme :math:`\{ 1, ..., n \}` potrei tagliare tutti i sotto alberi
che superano :math:`k` elementi. Mi salvo una variabile “missing” che mi
conta quanti ancora posso inserire e viene decrementata se la mia scelta
è di prendere l’elemento. Quanto missing è pari a 0 non ha più senso
continuare e posso stampare la soluzione.

Subset sum
~~~~~~~~~~

Dati un vettore :math:`A` contenente :math:`n` interi positivi ed un
intero positivo :math:`k`, esiste un sottoinsieme
:math:`S \subseteq \{ 1...n \}` tale che :math:`\sum_{i\in S} a[i]=k`?

Possiamo risolvere questo problema tramite backtracking in tempo
:math:`O(2^n)`, anche se invece di esplorare tutte le possibilità ci
possiamo fermare alla prima. Questo potrebbe essere risolto dalla
programmazione dinamica in tempo :math:`O(kn)`.

Problema delle otto regine
~~~~~~~~~~~~~~~~~~~~~~~~~~

Posizionare :math:`n` regine in una scacchiera :math:`n \times n`, in
modo tale che nessuna regina ne “minacci” un’altra. Delle ottimizzazioni
che possiamo fare sono:

-  non mettere regine in caselle precedenti a quelle gia’ scelte
-  ogni riga della scacchiera deve contenere esattamente una regina
-  anche ogni colonna deve contenere esattamente una regine

Un’altro approccio euristico sarebbe considerare che partendo da una
soluzione “ragionevolmente buona” si possano muovere le regine con il
più grande numero di conflitti nella casella che genera il numero più’
piccolo di conflitti, finché questi non vi sono più.

Altri problemi menzionati:

-  sudoku
-  copertura di una scacchiera con una forma
-  knight tour
-  generazione labirinti

Teoria dell’NP-completezza
--------------------------

Un *problema astratto* è una relazione binaria
:math:`R \subseteq I \times S` tra un insieme :math:`I` di istanze del
programma e un insieme :math:`S` di soluzioni. Esistono varie tipologie
di programmi, degli esempi sono:

-  *ottimizzazione*: data un’istanza bisogna trovare la “migliore”
   soluzione secondo criteri specifici
-  *ricerca*: data un’istanza bisogna trovare una possibile soluzione
   fra quelle esistenti
-  *decisione*: data un’istanza bisogna verificare se soddisfa o meno
   una data proprietà

In generale, la versione decisionale è più semplice da trattare
matematicamente, inoltre se posso risolvere efficientemente la versione
di ottimizzazione allora posso risolvere efficientemente la versione di
decisione. Negando la frase precedente, se non posso risolvere
efficientemente la versione di decisione, allora non posso risolvere
efficientemente la versione di ottimizzazione.

Riduzioni
---------

Dati due problemi decisionali :math:`R_1 \subseteq I_1 \times \{ 0,1 \}`
e :math:`R_2 \subseteq I_2 \times \{ 0,1 \}`, :math:`R_1` è *riducibile
polinomialmente* a :math:`R_2` (:math:`R_1 \le_p R_2`) se esiste una
funzione :math:`f: I_1 \rightarrow I_2` con le seguenti proprietà:

-  :math:`f` è calcolabile in tempo polinomiale
-  per ogni istanza :math:`x` del problema :math:`R_1` e ogni soluzione
   :math:`s\in \{ 0,1 \}`, :math:`(x,s)\in R_1 \iff (f(x),s)\in R_2`

Vediamo ora alcuni esempi di problemi.

Colorazione di grafi
~~~~~~~~~~~~~~~~~~~~

Dati un grafo non orientato :math:`G=(V,E)` e un insieme di colori
:math:`C`, una *colorazione* dei vertici è un’assegnamento
:math:`f: V\rightarrow C` che “colora” ogni nodo con uno dei valori in
:math:`C` tale per cui nessuna coppia di nodi adiacenti abbia lo stesso
colore.

-  ottimizzazione: dato un grado non orientato :math:`G=(V,E)`,
   restituire la colorazione che richiede il minimo numero di colori
-  decisionale: dato un grafo non orientato :math:`G = (V,E)` e un
   valore :math:`k`, determinare se esiste una colorazione di :math:`G`
   con :math:`k` colori

Sudoku
~~~~~~

Il problema generale del Sudoku richiede di inserire dei numeri fra
:math:`1` e :math:`n^2` in una matrice :math:`n^2 \times n^2` elementi
suddivisa in :math:`n \times n` sottomatrici di dimensione
:math:`n \times n`, in modo tale che nessun numero compaia più di una
volta in ogni riga, colonna o sottomatrice.

-  decisionale: data una matrice :math:`n^2 \times n^2` elementi,
   determinare se esiste un modo per assegnare i numero in modo da
   rispettare le regole del Sudoku
-  decisionale: data una matrice :math:`n^2 \times n^2` elementi con
   alcuni numero già presenti nella matrice, determinare se esiste un
   modo per assegnare i numero in modo da rispettare le regole del
   Sudoku.

E’ possibile ridurre il problema del Sudoku in un problema di
colorazione dei grafi, infatti si può creare un nodo del grafo per ogni
cella del Sudoku, poi collegare i nodi nello stesso riquadro, nella
stessa colonna e nella stessa riga. Dunque, se abbiamo una soluzione per
la colorazione, allora abbiamo una soluzione algoritmica per il Sudoku,
e scriviamo:

.. math:: Sudoku \le_p GraphColoring

Riduzioni simili possono essere fatte in tanti problemi diversi come
l’assegnamento di radio frequenze in un insieme di torri cellulari, o
l’allocazione di esami universitari per esempio.

Insieme indipendente
~~~~~~~~~~~~~~~~~~~~

Sia dato un grafo non orientato :math:`G=(V,E)`. Un insieme
:math:`S\subseteq V` è un *insieme indipendente* se e solo se nessun
arco unisce due nodi in :math:`S`.

.. math:: \forall (x,y)\in E: x \notin S\ \lor \ y \notin S 

-  ottimizzazione: dato un grafo non orientato :math:`G = (V,E)`,
   restituire il più grande insieme indipendente presente nel grafo
-  decisionale: dato un grafo non orientato :math:`G=(V,E)` e un valore
   :math:`k`, determinare se esiste un insieme indipendente di
   dimensione almeno :math:`k`

Questo è un’esempio di *packing problem*, un problema in cui si cerca di
selezionare il maggior numero di oggetti, la cui scelta è pero’ soggetta
a vincoli di esclusione.

Copertura di vertici
~~~~~~~~~~~~~~~~~~~~

Dato un grafo non orientato :math:`G=(V,E)`, un insieme
:math:`S \subseteq V` è una *copertura di vertici* se e solo se ogni
arco ha almeno un estremo in :math:`S`

.. math:: \forall (x,y) \in E: x \in S\ \lor \ y \in S

-  ottimizzazione: dato un grafo non orientato :math:`G=(V,E)`,
   restituire la copertura dei vertici di dimensione minima
-  decisionale: dato un grafo non orientato :math:`G=(V,E)` e un valore
   :math:`k`, determinare se esiste una copertura di vertici di
   dimensione al massimo :math:`k`

Questo è un esempio di *covering problem*, un problema in cui si cerca
di ottenere il più piccolo insieme in grado di coprire un insieme
arbitrario di oggetti con il più piccolo sottoinsieme di questi oggetti.

Vale che se :math:`S\subseteq V` è un independent set allora
:math:`V - S` è un vertex cover. Infatti se :math:`S` è un insieme
indipendente, allora ogni arco :math:`(x,y)` non può avere entrambi gli
estremi in :math:`S`, quindi almeno uno dei due deve essere in
:math:`V-S`.

.. math:: VertexCover \le_p IndependentSet

Inoltre se :math:`V-S` è un vertex cover, allora :math:`S\subseteq V` è
un independent set. Infatti supponendo per assurdo che :math:`S` non sia
un independent set, allora se esiste un arco :math:`(x,y)` che unisce
due nodi in :math:`S` e nessuno dei due estremi sta in :math:`V-S`,
questo implica che :math:`V-S` non è un vertex cover, che è assurdo.

.. math:: IndependentSet\le_p VertexCover

Dunque i due problemi sono equivalenti.

SAT
~~~

Dato un insieme :math:`V` contenente :math:`n` *variabili*, definiamo i
seguenti termini:

-  un *letterale* è una variabile :math:`v` oppure la sua negazione
   :math:`\bar{v}`
-  una *clausola* è una disgiunzione di letterali (separati da
   :math:`or`)
-  una formula in forma *normale congiuntiva* è una congiunzione di
   clausole (clausole separate da :math:`and`)

Per esempio:

.. math:: (x \lor \bar{y} \lor z) \land (\bar{x} \lor w) \land y

Data un’espressione in forma normale congiuntiva, il problema della
*soddisfacibilità* consiste nel decidere se esiste una assegnazione di
valori di verità alle variabili che rende l’espressione vera.

Nell’ esempio precedente, :math:`x = true, y=true, w=true, z=true` rende
l’intera espressione :math:`true`.

.. _sat-1:

3-SAT
~~~~~

Data una espressione in forma normale congiuntiva in cui le clausole
*hanno esattamente 3 letterali*, il problema della soddisfacibilità
consiste nel decidere se esiste una assegnazione di valori di verità
alle variabili che rende l’espressione vera.

Vogliamo ora dimostrare che:

.. math:: 3SAT \le_p IndependentSet

Data una formula :math:`3SAT`, costruiamo un grafo nel modo seguente:

-  per ogni clausola, aggiungiamo un terzetto di nodi, collegati fra di
   loro da archi
-  per ogni letterale che compare in modo normale e in modo negato,
   aggiungere un arco fra essi (arco di conflitto)

La formula :math:`3SAT` è soddisfacibile se e solo se è possibile
trovare un independent set di dimensione esattamente :math:`k` numero di
congiunzioni.

Ovviamente :math:`3SAT \le_p SAT`, vale anche che :math:`SAT \le_p 3SAT`
infatti è possibile trasformare una formula :math:`SAT` in una formula
:math:`3SAT` usando due semplici regole:

-  se la clausole è più lunga di tre elementi, si introduce una nuova
   variabile e si divide la clausola in due

.. math:: (a \lor b \lor c \lor d) \equiv (a\lor b\lor z) \land (\bar{z} \lor c \lor d)

-  se la clausole è più corta di tre elementi, si fa “padding”

.. math:: (a\lor b) \equiv (a\lor a \lor b)

Abbiamo dunque dimostrato che:

.. math:: SAT \le_p 3SAT \le_p IndependentSet \le_p VertexCover

Classi P, PSPACE
^^^^^^^^^^^^^^^^

Dati un problema di decisione :math:`R` e un algoritmo :math:`A`
(scritto in un modello di calcolo Turing-equivalente) che lavora in
tempo :math:`f_t (n)` e spazio :math:`f_s(n)`, diciamo che :math:`A`
risolve :math:`R` se :math:`A` restituisce :math:`s` su un’istanza
:math:`x` se e solo se :math:`(x,s)\in R`.

Data una qualunque funzione :math:`f(n)`, chiamiamo:

-  :math:`\mathbb{TIME}(f(n))` l’insieme dei problemi decisionali
   risolvibili da un algoritmo che lavora in tempo :math:`O(f(n))`
-  :math:`\mathbb{SPACE}(f(n))` gli insiemi dei problemi decisionali
   risolvibili da un algoritmo che lavora in spazio :math:`O(f(n))`

La *classe* :math:`\mathbb{P}` è la classe dei problemi decisionali
risolvibili in tempo polinomiale nella dimensione :math:`n` dell’istanze
di ingresso.

.. math:: \mathbb{P} = \bigcup_{c=0}^{\infty} \mathbb{TIME} (n^c)

La *classe* :math:`\mathbb{PSPACE}` è la classe dei problemi decisionali
risolvibili in spazio polinomiale nella dimensione :math:`n`
dell’istanza di ingresso.

.. math:: \mathbb{PSPACE} = \bigcup_{c=0}^{\infty} \mathbb{SPACE} (n^c)

Da notare che

.. math:: \mathbb{P} \subseteq \mathbb{PSPACE}

Classi NP
^^^^^^^^^

Dato un problema decisionale :math:`R` e un’istanza di input :math:`x`
tale che :math:`(x,true)\in R`, un *certificato* è un insieme di
informazioni che permette di provare che :math:`(x,true)\in R`.

Definiamo la *classe* :math:`\mathbb{NP}` come l’insieme di tutti i
problemi che ammettono un certificato verificabile in tempo polinomiale.

Ecco alcuni esempi:

-  :math:`SAT`: si calcola il valore di verità della formula a partire
   dall’assegnamento di verità delle variabili in tempo :math:`O(n)`
-  :math:`GraphColoring`: si verifica che nodi adiacenti non abbiano lo
   stesso colore in tempo :math:`O(m+n)`
-  :math:`IndependentSet`: si verifica che nodi in :math:`S` non abbiano
   nodi adiacenti in :math:`S` in tempo :math:`O(m+n)`.

Per alcuni problemi invece si ritiene che un certificato in tempo
polinomiale non esista, per esempio per la Quantified Boolean Formula
(QBF), ossia una generalizzazione del problema :math:`SAT` nel quale ad
ogni variabile possono essere applicati quantificatori universali e
esistenziali (:math:`\forall, \exists`).

Problemi NP-Completi
^^^^^^^^^^^^^^^^^^^^

Lemma: Se :math:`R_1 \le_p R_2` e :math:`R_2 \in \mathbb{P}`, allora
anche :math:`R_1` è contenuto in :math:`\mathbb{P}`.

-  Dimostrazione: Sia :math:`T_f(n) = O(n^{k_f})` il tempo necessario
   per trasformare un input di :math:`R_1` in input di :math:`R_2`
   tramite una funzione :math:`f`. Sia :math:`T_2(n) = O(n^{k_2})` il
   tempo necessario per risolvere :math:`R_2`. La funzione :math:`f` può
   prendere un input di dimensione :math:`n` e trasformarlo in un input
   di dimensione :math:`O(n^{k_f})` per :math:`R_2`. Il tempo per
   risolvere :math:`R_1` sara’ quindi :math:`T_1(n) = O(n^{k_fk_2})`,
   che è polinomiale.

Un problema decisionale :math:`R` si dice :math:`\mathbb{NP}`-hard se
ogni problema :math:`Q\in \mathbb{NP}` è riducibile polinomialmente a
:math:`R` :math:`(Q \le_p R)`.

Un problema decisionale :math:`R` si sice :math:`\mathbb{NP}`-completo
se appartiene alla class :math:`\mathbb{NP}` ed è
:math:`\mathbb{NP}`-hard.

Nota: Se qualunque problema decisionale :math:`\mathbb{NP}`-completo
appartenesse a :math:`\mathbb{P}`, allora risulterebbe
:math:`\mathbb{P} = \mathbb{NP}`.

Teorema di Cook-Levin
~~~~~~~~~~~~~~~~~~~~~

Dimostrare che un problema è contenuto in :math:`\mathbb{NP}` è
semplice, mentre dimostrare che un problema è
:math:`\mathbb{NP}`-completo richiede una dimostrazione difficile.
Inoltre, tutti i problemi in :math:`\mathbb{NP}` sono riducibili
polinomialmente a tale problema (anche i problemi che non conosciamo).

*Cook-Levin*: :math:`SAT` è :math:`\mathbb{NP}`-completo.

*Dimostrazione tramite “tableau”* (impostazione, non formale): vogliamo
dimostrare che :math:`SAT \in \mathbb{NP}` e :math:`SAT` è
:math:`\mathbb{NP}`-hard. Abbiamo già dimostrato che
:math:`SAT\in \mathbb{NP}`, infatti un certificato in tempo polinomiale
consiste nell’inserire la soluzione nell’espressione e controllare che
venga soddisfatta. Vogliamo allora dimostrare che :math:`SAT` è
:math:`\mathbb{NP}`-hard, ovvero che
:math:`\forall B\in \mathbb{NP},\ B \le_P SAT`. Intuitivamente, si può
notare che il numero di problemi in :math:`\mathbb{NP}` è infinito e non
è possibile elencare ogni possibile problema e dimostrare che è
riducibile a :math:`SAT` in tempo polinomiale. Dire che
:math:`B\le_p SAT` significa che esiste una funzione :math:`f(w)` tale
per cui :math:`w\in B \iff f(w) \in SAT`. Possiamo osservare pero’ che
se :math:`B\in \mathbb{NP}`, allora :math:`B` ha una Macchina di Turing
non deterministica e polinomiale (una macchina ti Turing non
deterministica è un modello teorico di computazione che può avere più
azioni da un dato stato e simbolo di input). Allora possiamo codificare
la macchina di Turing di :math:`f` come una formula booleana che prende
:math:`w\in B` tale per cui la formula è soddisfacibile se e solo se la
Turing machine può accettare l’input. Sappiamo che la macchina di Turing
ha tempo polinomiale, quindi ha un numero di stati :math:`O(n^k)`.
Costruiamo una tabella che ha per colonne almeno :math:`O(n)` caselle
che rappresentano il nastro della macchina di Turing, e per righe
:math:`O(n^k)` stati o configurazioni della macchina di Turing. Il
numero di colonne è minore di :math:`O(n^k)` dato che vengono fatte
:math:`O(n^k)` trasformazioni su un input di :math:`O(n)` (trascurando
fattori moltiplicativi per semplicità). Vogliamo allora creare una
formula che rappresenta questa tabella, in particolare:

-  :math:`\phi_1`: Ogni entrata ha esattamente un valore
-  :math:`\phi_2`: La prima riga è la configurazione iniziale
-  :math:`\phi_3`: L’ultima riga è l’accepting state (lo stato di
   completamento)
-  :math:`\phi_4`: Ogni riga genera la riga successiva
-  La formula completa è
   :math:`\phi = \phi_1 \land \phi_2 \land \phi_3 \land \phi4`

Problemi NP-Completi Classici
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

-  *cricca (clique)*: dati un grafo non orientato ed un intero
   :math:`k`, esiste un sottoinsieme di almeno :math:`k` nodi tutti
   mutualmente adiacenti?
-  *commesso viaggiatore (TSP)*: date :math:`n` città, le distanze tra
   esse, ed un intero :math:`k`, è possibile partire da una città,
   attraversare ogni città esattamente una volta tornando alla città di
   partenza, percorrendo una distanza non superiore a :math:`k`?
-  *programmazione lineare 0/1*: data una matrice :math:`A` di elementi
   interi e di dimensione :math:`m\times n`, ed un vettore :math:`b` di
   :math:`m` elementi interi, esiste un vettore :math:`x` di :math:`n`
   elementi :math:`0/1` tale che :math:`Ax \le B`?
-  *copertura esatta di insiemi (exact cover)*: dato un insieme
   :math:`X` e una collezione :math:`Y=\{ Y_1,...,Y_n \}` di
   sottoinsiemi di :math:`X`, esiste una sottocollezione
   :math:`Z \subseteq Y` che partizioni :math:`X`?
-  *partizione*: dato un vettore :math:`A` contenente :math:`n` interi
   positivi, esiste un sottoinsieme :math:`S \subseteq \{1,..n\}` tale
   che :math:`\sum_{i\in S} A[i] = \sum_{i\notin S} A[i]`?
-  *somma di sottoinsieme*: dati un vettore :math:`A` contenente
   :math:`n` interi positivi ed un intero positivo :math:`k`, *esiste*
   un sottoinsieme :math:`S\subseteq \{ 1,...,n \}` tale che
   :math:`\sum_{i\in S} a[i] = k`?
-  *zaino*: dati un intero positivo :math:`C` (la capacita’ dello zaino)
   e un insieme di :math:`n` oggetti, tali che l’oggetto :math:`i` è
   caratterizzato da un profitto :math:`p[i]\in \mathbb{Z}^+` e da un
   peso :math:`w[i]\in \mathbb{Z}+`, esiste un sottoinsieme
   :math:`S\subseteq \{1,...,n\}` tale che il peso totale
   :math:`w(S) = \sum_{i\in S} w[i] \le C` e il profitto totale
   :math:`p(S) = \sum_{i\in S} p[i]` è maggiore o uguale a :math:`k`?
-  *circuito hamiltoniano*: dato un grafo non orientato :math:`G`,
   esiste un circuito che attraversi ogni nodo una e una sola volta?

Tecniche risolutive per problemi intrattabili
---------------------------------------------

In questo capitolo vedremo delle tecniche che aiutano a risolvere
problemi per i quali non esistono soluzioni efficienti. L’applicazione
di questi metodi può ridurre il tempo di esecuzione dell’algoritmo, a
discapito di alcune caratteristiche. In particolare:

-  *generalità*: algoritmo *pseudo-polinomiali* che sono efficienti solo
   per alcuni casi particolari dell’input
-  *ottimalità*: algoritmi di *approssimazione*, che garantiscono di
   ottenere soluzioni “vicine” alla soluzioneottimale
-  *formalità*: algoritmi *euristici*, di solito basati su tecniche
   greedy o di ricerca locale, che forniscono sperimentalmente risultati
   buoni
-  *efficienza*: algoritmo esponenziali *branch&bound*, che limitano lo
   spazio di ricerca con un’accurata potatura

Algoritmi pseudo-polinomiali
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. _subset-sum-1:

Subset-Sum
~~~~~~~~~~

Dati un vettore :math:`A` contenente :math:`n` interi positivi ed un
intero positivo :math:`k`, *esiste* un sottoinsieme
:math:`S\subseteq \{ 1,...,n \}` tale che :math:`\sum_{i\in S}a[i]=k`?

Utilizzando backtracking abbiamo risolto la versione di ricerca di
questo problema, mentre quella enunciata è quella decisionale che è più
semplice.

Definiamo una tabella booleana :math:`DP[0...n][0...k]` dove
:math:`DP[i][r]` è uguale a *true* se esiste un sottoinsieme dei primi
:math:`i` valori memorizzati in :math:`A` la cui somma è pari a
:math:`r`, *false* altrimenti.

.. math::


   DP[i][r]=
   \begin{cases}
   true & r=0\\
   false & r > 0 \land i=0 \\
   DP[i-1][r] & r > 0 \land i>0 \land A[i]>r\\
   DP[i-1][r]\ or\ DP[i-1][r-A[i]] & r > 0\land i>0 \land A[i]\le r
   \end{cases}

Tempo :math:`O(nk)`

::

   boolean subsetSum(int[] A, int n, int k)
       boolean[][] DP = new boolean[0...n][0...k] = {false}
       for i=0 to n do
           DP[i][0] = true
       for i=1 to k do
           DP[0][r] = false
       for i=1 to n do
           for r=1 to A[i]-1 do
               DP[i][r] = DP[i-1][r]
           for r=A[i] to k do
               DP[i][r] = DP[i-1][r] or DP[i-1][r-A[i]]
       return DP[n][k]

Implementazione con backtracking, :math:`O(2^n)`:

::

   boolean ssRec(int[] A, int i, int r)
       if r==0 then
           return true
       else if i==0 then
           return false
       else if A[i] > r then
           return ssRec(A,i-1,r)
       else
           return ssRec(A,i-1,r) or ssRec(A,i-1,r-A[i])

Implementazione con memoization, :math:`O(nk),O(2^n)`

::

   boolean ssRec(int[] A, int i, int r, Dictionary DP)
       if r==0 then
           return true
       else if i==0 then
           return false
       else
           boolean res = DP.lookup(<i,r>)
           if res==nil then
               res = ssRec(A,i-1,r,DP)
               if A[i]<r then
                   res = res or ssRec(A,i-1,r-A[i],DP)
               DP.insert((i,r), res)
           return res

Ci chiediamo se :math:`O(nk)` è una complessità polinomiale. Infatti
parrebbe di no perché :math:`k` è parte dell’input e non una dimensione
dell’input, tuttavia :math:`k` viene rappresentato da
:math:`t=\lceil \log k \rceil` cifre binarie. Quindi la complessità è
:math:`O(nk)=O(n\cdot 2^t)` esponenziale. Per questo tipo di analisi
conviene fare una distinzione ulteriore.

Problemi fortemente e debolmente NP-completi
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Dato un problema decisionale :math:`R` e una sua istanza :math:`I`, la
*dimensione d* di :math:`I` è la lunghezza della stringa che codifica
:math:`I`, mentre il *valore :math:`\#`* è il più grande numero intero
che appare in :math:`I`.

Per esempio:

-  :math:`SubsetSum`: :math:`I=\{ n,k,A \}`,
   :math:`\# = \max \{ n,k,\max(A) \},d=O(n\log \#)`
-  :math:`Clique`:
   :math:`I =\{ n,m,k,G \},\# = \max \{ n,m,k \}, d=O(n+m+\log \#)`
-  :math:`TSP`:
   :math:`I=\{ n,k,d \}, \# = \max \{ n,k,\max (d) \}, d= O(n^2\log \#)`

Sia :math:`R_{pol}` il problema :math:`R` ristretto ai dati d’ingresso
per i quali :math:`\#` è limitato superiormente da :math:`T_p (d)`, con
:math:`T_p` funzione polinomiale in :math:`d`. :math:`R` è *fortemente*
:math:`\mathbb{NP}`-completo se e solo se :math:`R_{pol}` è
:math:`\mathbb{NP}`-completo.

Se un problema :math:`\mathbb{NP}`-completo non è fortemente
:math:`\mathbb{NP}`-completo, allora è debolmente
:math:`\mathbb{NP}`-completo.

Ad esempio, :math:`SubsetSum` è debolmente :math:`\mathbb{NP}`-completo,
infatti :math:`\forall A[i] \le k` (i valori più grandi di :math:`k`
vanno esclusi), se :math:`k=O(n^c)`, allora
:math:`\# = \max \{ n,k,a_1,...,a_n \} = O(n^c)`. La soluzione basata su
programmazione dinamica ha complessità :math:`O(nk) = O(n^{c+1})`,
quindi in :math:`\mathbb{P}`.

Definizione algoritmo pseudo-polinomiali
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Un algoritmo ha complessità *pseudo-polinomiale* se risolve un certo
problema :math:`R`, per qualsiasi dato :math:`I` d’ingresso, in tempo
:math:`T_p (\#, d)`, funzione con tempo polinomiale (non costante) in
:math:`\#`.

Teorema: Nessun problema fortemente :math:`\mathbb{NP}`-completo può
essere risolto da un algoritmo pseudo-polinomiale, a meno che non sia
:math:`\mathbb{P}=\mathbb{NP}` (dimostrazione non vista a lezione).

Nell’esempio di :math:`Clique` (dati un grafo non orientato ed un intero
:math:`k`, esiste un sottoinsieme di almeno :math:`k` nodi tutti
mutualmente adiacenti?), con :math:`k \le n` (altrimenti la risposta è
*false*), :math:`\# = \max \{ n,m,k \} = \max \{ n,m \}`,
:math:`d=O(n+m+\log \#) = O(n+m)`. Quindi :math:`\#=\max \{ n,m \}` è
*già* limitato superiormente da :math:`O(n+m)`. Allora il problema
ristretto è identico a :math:`Clique`, che è
:math:`\mathbb{NP}`-completo.

Invece per :math:`TSP`, per assurdo assumiamo che sia debolmente
:math:`\mathbb{NP}`-completo, allora esiste una soluzione
pseudo-polinomiale che possiamo usare per risolvere il problema
:math:`\mathbb{NP}`-completo in tempo polinomiale, ma è assurdo a meno
che :math:`\mathbb{P} = \mathbb{NP}`. Allo stesso modo possiamo dire di
altri algoritmi :math:`\mathbb{NP}`-completi.

:math:`Parition` (dato un vettore :math:`A` contenente :math:`n` interi
positivi, esiste un sottoinsieme :math:`S\subseteq \{ 1...n \}` tale che
:math:`\sum_{i\in S} A[i]=\sum_{i\in S}A[i]`?) è debolmente
:math:`\mathbb{NP}`-completo dato che è possibile risolverlo tramite un
algoritmo pseudo-polinomiale.

Algoritmi di approssimazione
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Consideriamo ora problemi di ottimizzazione. Se il problema decisionale
è :math:`\mathbb{NP}`-completo, non sono noti algoritmi polinomiali per
il problema di ottimizzazione, ma potrebbero esistere algoritmi
polinomiali che che trovano soluzione ammissibili più o meno vicine a
quella ottima.

Se è possibile dimostrare un limite superiore / inferiore al rapporto
fra la soluzione trovata e la soluzione ottima, allora tali algoritmi
vengono detti *algoritmi di approssimazione*.

Dato un problema di ottimizzazione con funzione costo non negativa
:math:`c`, un algoritmo si dice di :math:`\alpha (n)`-*approssimazione*
se fornisce una soluzione ammissibile :math:`x` il cui costo
:math:`c(x)` non si discosta dal costo :math:`c(x^*)` della soluzione
ottima :math:`x^*` per più di un fattore :math:`\alpha (n)`, per
qualunque input di dimensione :math:`n`:

.. math::


   \begin{aligned}
   c(x^*) &\le c(x) \le \alpha(n)c(x^*) && \alpha(n) > 1 \; (\text{Minimizzazione}) \\
   \alpha(n)c(x^*) &\le c(x) \le c(x^*) && \alpha(n) < 1 \; (\text{Massimizzazione}) \\
   \end{aligned}

Se è possibile dimostrare che la soluzione ammissibile dall’algoritmo di
discosta, nel caso pessimo o in quello medio, dalla soluzione ottima di
un fattore :math:`\alpha (n)`, allora si ha un algoritmo di
“approssimazione”.

Vediamo ora alcuni esempi.

Bin-packing approssimato
~~~~~~~~~~~~~~~~~~~~~~~~

Dati un vettore :math:`A` contenente :math:`n` interi positivi (i
*volumi* degli *oggetti*) e un intero positivo :math:`k` (la *capacita’*
di una *scatola*, tale che :math:`\forall i: A[i] \le k)`, si vuole
trovare una partizione di :math:`\{ 1,...,n \}` nel minimo numero di
sottoinsiemi disgiunti (“scatole”) tali che
:math:`\sum_{i\in S}A[i]\le k` per ogni insieme :math:`S` nella
partizione.

Un possibile approccio potrebbe essere first-fit (greedy) ossia ciascun
oggetto viene assegnato alla prima scatola che lo può contenere, tenuto
conto di quanto spazio è stato occupato della stessa. Cerchiamo ora di
calcolare :math:`\alpha(n)`.

Sia :math:`N>1` il numero di scatole usate da first-fit (se :math:`N=1`,
first-fit è ottimale). Vale che il numero minimo di scatole :math:`N^*`
è limitato da:

.. math:: N^* \ge \frac{\sum_{i=1}^n A[i]}{k}

Inoltre non possono esserci due scatole riempite meno della metà,
altrimenti verrebbero unite nella stessa scatola:

.. math:: N < \frac{\sum_{i=1}^n A[i]}{k/2}

Abbiamo quindi:

.. math:: N < \frac{\sum_{i=1}^n A[i]}{k/2} = 2 \frac{\sum_{i=1}^n A[i]}{k} \le 2N^* = \alpha(n)N^*

che implica :math:`\alpha(n) = 2` è un fattore per il limite superiore
di first-fit. E’ possibile dimostrare un risultato migliore per
first-fit:

.. math:: N < \frac{17}{10}N^* +2

TSP con disuguaglianze triangolari
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Siano date :math:`n` città e le distanze (positive) di :math:`d[i][j]`
tra esse, tali per cui vale la regola delle disuguaglianze triangolari:

.. math:: d[i][j] \le d[i][k] + d[k][j]\ \forall i,j,k:1\le i,j,k\le n

Trovare un percorso che, partendo da una qualsiasi città, attraversi
ogni città esattamente una volta e ritorni alla città di partenza, in
modo che la distanza complessiva percorsa sia minima.

Lemma: :math:`HamiltonianCircuit \le_p \Delta-TSP`

Dimostrazione: Sia :math:`G=(V,E)` un grafo non orientato. Definiamo una
matrice di distanza a partire da :math:`G`:

.. math::

   d[i][j] =
   \begin{cases}
   1 & (i,j)\in E \\
   2 & (i,j)\notin E\\
   \end{cases}

Per costruzione, valgono le disuguaglianze triangolari:
:math:`d[i][j] \le 2 \le d[i][k] + d[k][j]`

Vale che :math:`G` ha un circuito hamiltoniano se e solo se esiste un
percorso :math:`\Delta -TSP` in :math:`d` di lunghezza :math:`n`, allora
:math:`HamiltonianCircuit \le_p \Delta -TSP`. Poiché
:math:`HamiltonianCircuit` è riducibile a :math:`\Delta -TSP` ed è un
problema :math:`\mathbb{NP}`-completo, ne segue che :math:`\Delta -TSP`
è :math:`\mathbb{NP}`-completo.

Vediamo ora un possibile algoritmo di approssimazione per
:math:`\Delta-TSP`. Per prima cosa interpretiamo :math:`\Delta-TSP` come
il problema di trovare un circuito hamiltinoano di peso minimo su un
grafo completo. Si consideri un circuito hamiltoniano qualsiasi e si
cancelli un suo arco, cosi’ da ottenere un albero di copertura.

Teorema: qualunque circuito hamiltoniano :math:`\pi` ha costo
:math:`c(\pi)` superiore al costo :math:`mst` di un albero di copertura
di peso minimo, ovvero :math:`mst < c(\pi)`

Dimistrazione: Per assurdo, supponiamo che esista un circuito
hamiltoniano :math:`\pi` di costo :math:`c(\pi) \le mst`. Togliendo
un’arco, otteniamo un albero di copertura con peso inferiore
:math:`mst' < c(\pi) \le mst`, ma questa è una contraddizione visto che
:math:`mst` è il costo minimo fra tutti gli alberi di copertura.

L’algoritmo può essere strutturato come segue: si individua un minimo
albero di copertura di peso :math:`mst` e se ne percorrono gli archi due
volte. In questo modo, si rivisita ogni città almeno una volta cosi’ che
la distanza complessiva di tale circuito è uguale a :math:`2\cdot mst`.
Tuttavia questo non è un circuito hamiltoniano, per renderlo
hamiltoniano possiamo evitare di passare per città già visitate. Per la
disuguaglianza triangolare, il costo :math:`c(\pi)` del circuito cosi’
ottenuto è inferiore o uguale a :math:`2\cdot mst`. Quindi

.. math:: c(\pi)\le 2 \cdot mst < 2\cdot c(\pi^*) \Rightarrow \alpha (n)=2

dove :math:`c(\pi^*)` è il costo del circuito hamiltoniano ottimo.

La complessità di questo algoritmo è pari a :math:`O(n^2 \log n)` dove:

-  :math:`O(n^2\log n)` per algoritmo di Kruskal
-  :math:`O(n)` per visita in profondità del :math:`MST` raddoppiato con
   :math:`2n` archi

Curiosità: non esiste alcun algoritmo di
:math:`\alpha (n)`-approssimazione per :math:`TSP` tale che
:math:`c(x')\le sc(x^*)`, con :math:`s` intero positivo, a meno che non
sia :math:`\mathbb{P} = \mathbb{NP}` (dimostrazione sul libro).

Algoritmi euristici
^^^^^^^^^^^^^^^^^^^

Quando si è presi dalla disperazione a causa della enorme difficoltà di
un problema di ottimizzazione NP-hard, si può ricorrere ad algoritmi
“euristici” che forniscono una soluzione ammissibile, ossia non
necessariamente ottima o approssimata. La parola deriva dal greco antico
“eurisko” ovvero “trovare, scoprire”.

Vediamo ora due approcci euristici, uno greedy ed uno di ricerca locale.

TSP: Shortest edges first
~~~~~~~~~~~~~~~~~~~~~~~~~

Un’ algoritmo che porta ad una soluzione ammissibile per :math:`TSP` può
essere il seguente:

-  ordiniamo gli archi per pesi crescenti
-  aggiungiamo archi alla soluzione seguendo questo ordine finché non
   sono stati aggiunti :math:`n-1` archi, dove :math:`n` è il numero di
   nodi.
-  Per poter aggiungere un arco, occorre verificare che:

   -  Per ciascuno dei suoi nodi non siano stati già scelti due archi
   -  che non si formino circuiti (:math:`MFSet`)

-  a questo punto, si è trovata una catena Hamiltoniana
-  si chiude il circuito aggiungendo l’arco tra i due nodi estremi della
   catena.

::

   Set greedyTsp(Graph G)
       Set result = Set()
       MFSet M = Mfset(G.n)
       int[] edges = new int[1..n] = {0}
       A = { orina gli archi per peso crescente }
       foreach (u,v) in A do
           if edges[u] < 2 and edges[v] < 2
               and M.find(u) != M.find(v) then
               
               result.insert((u,v))
               edges[u] = edges[u] + 1
               edges[v] = edges[v] + 1
               M.merge(u,v)
       int u = 1; while edges[u] != 1 do u = u + 1
       int v = u + 1; while edges[v] != 1 do v = v + 1
       result.insert((u,v))
       return result

Costo computazionale: :math:`O(n^2\log n)` per l’ordinamento nel caso
peggiore dove tutti i nodi sono connessi tra di loro.

TSP - Nearest neighbor
~~~~~~~~~~~~~~~~~~~~~~

Un possibile algoritmo alternativo è il seguente:

-  si parte da una città
-  si selezione come prossima città quella più vicina
-  si va avanti cosi’, evitando città già visitate
-  quando si sono visitate tutte le città, si torna alla città di
   partenza
-  si può lavorare direttamente sulla matrice

Tempo computazionale: :math:`O(n^2)`

TSP - Ricerca locale
~~~~~~~~~~~~~~~~~~~~

Sia :math:`\pi` un circuito Hamiltoniano del grafo completo derivante
dal problema :math:`TSP`. Si consideri il seguente intorno:

-  :math:`I_2(\pi) = \{\ \pi ': \pi'` è ottenuto da :math:`\pi`
   cancellando due archi non consecutivi del circuito e sostituendoli
   con due archi non compresi del circuito :math:`\}`
-  Vale che :math:`|I_2 (\pi)| = n(n-1)/2-n`, infatti :math:`n(n-1)/2`
   sono le coppie di archi del circuito, dove :math:`n` di esse sono
   consecutive.

Algoritmi branch & bound
^^^^^^^^^^^^^^^^^^^^^^^^

Per risolvere un problema di ottimizzazione NP-hard, si può modificare
la procedura :math:`enumeration()`, vista nella sezione su Backtrack, in
modo da “potare” certe sequenze di scelte che si rivelino incapaci di
generare la soluzione ottima.

Assumiamo ora di avere un problema di minimizzazione, dove ogni sequenza
di scelte abbia costo non negativo, ed ogni scelta, aggiunta alla scelte
effettuate, non faccia diminuire il costo della soluzione parziale cosi’
costruita.

Un algoritmo di backtrack è strutturato come segue:

::

   enumeration(<dati problema>, Item[] S, int i, <dati parziali>)
       if isAdmissible(args) then
           processSolution(args)
           return true  % trovata soluzione
       else if reject(args) then
           return false % impossibile trovare soluzioni
       else
           Set C = choices(args)
           forach c in C do
               S[i] = c
               if enumeration(args) then
                   return true
           return false

-  Upper bound: durante l’enumerazione, si mantengono informazioni sulla
   miglior soluzione ammissibile :math:`minSol` (magari decisa in base a
   certi requirements dell’implementatore) e il suo costo
   :math:`minCost`, ossia il *limite superiore* per il costo della
   soluzione minima
-  Lower bound: si supponga di avere una funzione *lower bound* che
   dipenda dalla sequenza di scelte fatte :math:`S[1...i]` e che
   garantisca che tutte le soluzioni ammissibili generabili facendo
   nuove scelte abbiamo costo :math:`\ge lb()`
-  se :math:`lb()` è maggiore o uguale a :math:`minCost`, allora si può
   evitare di generare ed esplorare il sottoalbero delle scelte radicato
   in tal nodo.

Questo metodo non migliora la complessità della procedura
:math:`enumeration()`, ma ne abbassa drasticamente il tempo di
esecuzione in pratica.

::

   branch&bound(<dati problema>, Item[] S, int i, <dati parziali>)
       Set C = choices(args)
       forach c in C do
           S[i] = c
           int lb = lb(args)
           if lb < minCost then
               if i < n then
                   branch&bound(<dati problema>, S, i+1, <dati parziali>)
               else
                   if cost(S,i) < minCost then
                       minSol = S          % variabile globale
                       minCost = cost(S,i) % variabile globale

TSP - Branch&Bound
~~~~~~~~~~~~~~~~~~

Sia :math:`n` il numero di città, sia :math:`d[h][k]` la distanza intera
positiva fra le città :math:`h` e :math:`k`. Al passi :math:`i`-esimo
sono state fatte le scelte :math:`S[1...i]` prese dall’insieme
:math:`\{ 1,...,n \}`. La somma totale degli archi percorsi nel cammino
percorso finora:

.. math:: cost[i] = \sum_{h=2}^i d[S[h-1]][S[h]]

Possibili lower bounds sono i seguenti:

-  :math:`lb(d,S,i) = cost[i]`
-  :math:`lb(d,S,i) = cost[i] + out[S[i]]`
-  Lower bound per “uscire” dai nodi non ancora scelti: per ogni nodo
   :math:`h` non scelto, il valore minimo fra gli archi che escono da
   esso e vanno in un nodo non ancora scelto oppure in :math:`S[1]`,
   :math:`\forall h \notin S[1...h]: out[h] = min_{k\notin S[2...i]}d[h][k]`.
   Allora
   :math:`lb(d,S,i) = cost[i] + out[S[i]] + \sum_{h\notin S[1...i]} out[h]`
-  lower bound per “attraversare” i nodi non ancora scelti: per ogni
   nodo :math:`h` non scelto, il costo minimo dato dalla somma di due
   archi :math:`(p,h)` e :math:`(h,q)` distinti che entrano e escono da
   :math:`h`, proveniendo da :math:`S[i]` o da un nodo non ancora
   scelto; andando in un nodo non ancora scelto oppure in :math:`S[i]`

.. math:: transfer[h] = \min_{p\notin S[1,...,i-1],q\notin S[2...i],p,q,h\ distinti} \{ d[p][h] + d[h][q] \}

il valore minimo fra tutti gli archi che vanno da uno dei nodi non
ancora scelti a :math:`S[1]`:
:math:`last = \min_{h\notin S[1...i]} d[h][S[1]]`. Si divide per un
fattore 2 perché tutti gli archi vengono contati due volte, in uscita
per un nodo e in entrata per un altro:

.. math:: lb(d,S,i)=cost[i]+ \Biggl \lceil \frac{out + \sum_{h\notin S} transfer[h]+last}{2} \Biggl \rceil

::

   bbTSP(Item[] S, int cost, Set R, int n, int i)
       Set choices = copy(R)
       foreach c in choices do
           S[i] = c
           R.remove(c)
           if i < n then
               { calcola out, last e transfer[h] per ogni h in R }
               int lb = lb(cost, out, last, transfer);
               if lb < minCost then
                   bbTSP(S, cost + d[S[i-1]][S[i]],R,n,i+1)
           else
               cost = cost + d[S[i]][S[1]]
               if cost < minCost then
                   minSol = S
                   minCost = cost
           R.insert(c)

Local search
------------

.. _definizioni-1:

Definizioni
^^^^^^^^^^^

Rete di flusso
~~~~~~~~~~~~~~

Una **rete di flusso** :math:`G=(V, E, s, t, c)` è data da:

-  un grafo orientato :math:`G=(V, E)`
-  un nodo :math:`s\in V` detto sorgente
-  un nodo :math:`t\in V` detto pozzo
-  una funzione di capacita’
   :math:`c:V\times V \rightarrow \mathbb{R}^{\ge 0}` tale che
   :math:`(x, y)\notin E \Rightarrow c(x, y)=0`.

Assumiamo che per ogni nodo :math:`x\in V`, esiste un cammino dalla
sorgente al pozzo attraversando il nodo :math:`x`. Altrimenti questo
nodo ci è “inutile”.

Flusso
~~~~~~

Un **flusso** in :math:`G` è una funzione
:math:`f:V\times V \rightarrow \mathbb{R}` che soddisfa le seguenti
proprietà:

-  **Vincolo sulla capacita’**:
   :math:`\forall x, y\in V, f(x, y)\le c(x, y)`
-  **Anti-simmetria**: :math:`\forall x, y \in V, f(x, y)=-f(y, x)`
-  **Conservazione del flusso**:
   :math:`\forall x\in V - \{ s, t \},\sum_{y\in V}f(x, y)=0`

Valore di un flusso
~~~~~~~~~~~~~~~~~~~

Sia :math:`s` la sorgente del flusso. Il **valore di un flusso**
:math:`f` è definito come:

.. math:: |f|=\sum_{(s, x)\in E}f(s, x)

ovvero come la quantità di flusso uscente da :math:`s`.

Problema
^^^^^^^^

Data una rete :math:`G=(V, E, s, t, c)`, trovare un flusso che abbia
valore massimo fra tutti i flussi associabili alla rete.

.. math:: |f*|=max\{ |f| \}

Intuitivamente: possiamo tagliare il grafo in due. Il taglio con flusso
minimo è uguale al flusso massimo dell’intero grafo, infatti ogni flusso
deve passare per questo taglio, che agisce come “collo di bottiglia”.

Algoritmo
~~~~~~~~~

Si memorizza un flusso corrente :math:`f`, inizialmente nullo. Si
ripetono le operazioni seguenti:

-  Si “sottrae” il flusso attuale dalla rete iniziale, ottenendo una
   rete residua
-  Si cerca un flusso :math:`g` all’interno della rete residua
-  Si somma :math:`g` as :math:`f`

fino a quando non è più possibile trovare un flusso positivo :math:`g`.

Flusso Nullo
~~~~~~~~~~~~

Definiamo **flusso nullo** la funzione
:math:`f_0:V\times V \rightarrow \mathbb{R}^{\ge 0}` tale che:

.. math:: \forall x, y\in V: f(x, y)=0

Flusso Somma
~~~~~~~~~~~~

Per ogni coppia di flussi :math:`f_1` e :math:`f_2` in :math:`G`,
definiamo il **flusso somma** :math:`g=f_1+f_2` come il flusso tale che:

.. math:: \forall x, y\in V: g(x, y)=f_1(x, y)+f_2(x, y)

Capacita’ residua
~~~~~~~~~~~~~~~~~

Definiamo **capacita’ residua** di un flusso :math:`f` in una rete
:math:`G=(V, E, s, t, c)` una funzione
:math:`c_f:V\times V \rightarrow \mathbb{R}^{\ge 0}` tale che:

.. math:: \forall x, y\in V:c_f(x, y)=x(x, y)-f(x, y)

Rete residua
~~~~~~~~~~~~

Data una rete di flusso :math:`G=(V, E, s, t, c)` e un flusso :math:`f`
su :math:`G`, possiamo costruire una **rete residua**
:math:`G_f=(V, E_f, s, t, c_f)` tale per cui:

.. math:: \forall x, y\in V:(x, y)\in E_f \iff c_f(x, y) > 0

Lemma
~~~~~

Lemma: Se :math:`f` è un flusso in :math:`G` e :math:`g` è un flusso in
:math:`G_f`, allora :math:`f+g` è un flusso in :math:`G`.

Per dimostrare questo devo dimostrare che questo flusso rispetta le tre
proprietà di un flusso.

Conservazione:

.. math:: \sum_{y\in V}(f+g)(x, y)=\sum_{y\in V}(f(x, y)+f(x, y))=

.. math:: =\sum_{y\in V}f(x, y)+\sum_{y\in V}g(x, y)=0+0

Anti-simmetria:

.. math:: f(x, y)+g(x, y)=-f(x, y)-g(x, y)

.. math:: f(x, y)+g(x, y)=-(f(x, y)+f(x, y))

.. math:: (f+g)(x, y)=-(f+g)(x, y)

Vincolo sulla capacita’:

.. math:: g(x, y)\le c_f(x, y)

.. math:: f(x, y)+g(x, y)\le c_f(x, y) + f(x,y)

.. math:: (f+g)(x, y)\le c(x, y)-f(x,y)+f(x, y)

.. math:: (f+g)(x, y)\le c(x, y)

Flusso Aggiuntivo - Ford Fulkerson
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Come trovare un flusso aggiuntivo? Una soluzione potrebbe essere (1)
prendere un cammino qualsiasi nella rete residua. (2) Si considera la
minore capacita’ degli archi incontrati come la capacita’ del cammino e
si imposta questa su tutto il cammino. (3) Aggiungo questo cammino alla
soluzione. (4) Calcolo la capacita’ residua della rete di flusso. (5)
Ripeto il punti (1) finché il minimo non è 0. Da notare che posso
passare anche sugli archi all’\ *indietro*, in ogni caso il flusso
finale non supererà mai il flusso massimo (correttezza).

Ford-Fulkerson:

::

   int[][] maxFlow(Graph G, Node s, Node t, int[][] c)
       f=f_0 % Flusso nullo
       c_f = c % Capacita' redisua
       repeat
           g=trova un flusso (qualsiasi) in c_f tale
              che |g|>0, altrimenti f_0
           f=f+g
           c_f=Capacita' residua del flusso f in G
       until g=f_0 % Il flusso ha come minimo 0
       return f

Dimostrazione formale
^^^^^^^^^^^^^^^^^^^^^

Taglio
~~~~~~

Un **taglio** :math:`(S, T)` della rete di flusso
:math:`G=(V, E< s, t, c)` è una partizione di :math:`V` in due
sottoinsiemi disgiunti :math:`S, T` tali che:

.. math:: S=V-T

.. math:: s\in S \land t\in T

Capacita’
~~~~~~~~~

La **capacita**\ ’ :math:`C(S, T)` attraverso il taglio :math:`S, T` è
pari a:

.. math:: C(S, T)=\sum_{x\in S, y\in T} c(x, y)

Flusso netto
~~~~~~~~~~~~

Se :math:`f` è un flusso in :math:`G`, il **flusso netto**
:math:`F_f(S, T)` attraverso :math:`(S, T)` è:

.. math:: F_f(S, T)=\sum_{s\in S, y\in T}f(x, y)

.. _lemma-1:

Lemma
~~~~~

Dato un flusso :math:`f` e un taglio :math:`(S, T)`, la quantità’ di
flusso :math:`F_f(S, T)` che attraversa il taglio è uguale a
:math:`|f|`.

Dim:

.. math:: F_f(S, T)=\sum_{x\in S, y\in V}f(x, y)= \sum_{x\in S-\{ s \}, y\in V}f(x, y)+\sum_{y\in V}f(s, y)=

.. math:: = \sum_{x\in S-\{ s \}}\sum_{y\in V}f(x, y)+\sum_{y\in V}f(s, y)=^{(a)} \sum_{x\in S-\{ s \}}0+\sum_{y\in V}f(s, y)=

.. math:: =^{(b)} \sum_{y\in V}f(s, y)=|f|

-  :math:`(a)`: Conservazione flusso
-  :math:`(b)`: Definizione valore flusso

.. _lemma-2:

Lemma
~~~~~

Il **flusso massimo** è limitato superiormente dalla capacita’ del
taglio **minimo**, ovvero il taglio la cui capacita’ è minore fra tutti
i tagli.

.. math:: \forall f: F_f(S, T)\le C(S, T),\ \forall (S, T)\ taglio\ di\ V

Dimostrazione:

.. math:: \forall f: F_f(S, T)=\sum_{x\in S, y\in T} f(x, y)\le \sum_{x\in s, y\in T}x(x, y)=C(S, T)

Il flusso che attraversa un taglio è uguale al valore del flusso

.. math:: \forall f: |f|=F_f(S, T),\ \forall (S, T)\ taglio\ di\ V

.. _lemma-3:

Lemma
~~~~~

Le seguenti tre affermazioni sono equivalenti:

-  :math:`f` è un **flusso massimo**
-  non esiste alcun cammino aumentante nella rete residua :math:`G_f`
-  esiste un **taglio minimo** :math:`(S, T)` tale che
   :math:`C(S, T)=|f|`

Dimostreremo circolarmente: :math:`(1)\Rightarrow (2)`,
:math:`(2)\Rightarrow (3)`, :math:`(3)\Rightarrow (1)`.

-  :math:`(1)\Rightarrow (2)`: Se esistesse un cammino aumentante, il
   flusso potrebbe essere aumentato e quindi non sarebbe massimo
   (assurdo) .
-  :math:`(2)\Rightarrow (3)`: Poiché non esiste nessun cammino
   aumentante nella rete residua :math:`G_f`, non esiste nessun cammino
   da :math:`s` a :math:`t`. Sia fatto un taglio tra gli elementi
   raggiungibili da :math:`s` e quelli non raggiungibili. Osserviamo
   che, dato che non è possibile attraversare il taglio, tutti gli archi
   del taglio sono saturi. Per il lemma del valore del flusso di un
   taglio vale che :math:`|f|=\sum_{x\in S, y\in T}f(x, y)` e dato che i
   tagli sono saturi, :math:`f(x, y)=c(x, y)\ \forall x\in S, y\in T` e
   la somma di questi è :math:`C(S, T)`.
-  :math:`(3)\Rightarrow (1)`: Poiché per un qualsiasi flusso :math:`f`
   e un qualsiasi taglio :math:`(S, T)` vale la relazione
   :math:`|f|\le C(S, T)`, il flusso che soddisfa :math:`|f|=C(S, T)`
   deve essere massimo.

Limite superiore Complessità
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Ford-Fulkerson
~~~~~~~~~~~~~~

Se le capacità sono intere, l’algoritmo di Ford-Fulkerson ha complessità
:math:`O((V+E)|f*|)` (liste) o :math:`O(V^2|f*|)` (matrice).

Infatti l’algoritmo parte dal flusso nullo e termina quando il valore
totale del flusso raggiunge :math:`|f*|`. Ogni incremento del flusso
aumenta il flusso di almeno un’unità. Ogni ricerca di un cammino
richiede una visita del grafo, con costo :math:`O(V+E)` o
:math:`O(V^2)`. La somma dei flussi e il calcolo della rete residua può
essere effettuato in tempo :math:`O(V+E)` o :math:`O(V^2)`.

Edmonds e Karp
~~~~~~~~~~~~~~

Se le capacita’ della rete sono intere, l’algoritmo di Edmonds e Karp ha
complessità :math:`O(VE^2)`.

Entrambi i limiti superiori visti sono validi, dunque bisogna prendere
il più piccolo dei due (“Se sono più basso di 2 metri e di 5 metri,
prendo il 2”).

Dimostrazione: Vengono eseguiti :math:`O(VE)`\ \* aumenti di flusso,
ognuno dei quali richiede una visita in ampiezza :math:`O(V+E)`. La
complessità’ è quindi :math:`O(VE(V+E))`. Poiché’ :math:`E=\Omega (V)`
possiamo semplificare scrivendo che la complessità è :math:`O(VE^2)`.

-  :math:`*` lemma: il numero totale di aumenti di flusso eseguiti
   dall’algoritmo di Edmonds e Karp è :math:`O(VE)`. Dimostrazione nelle
   slides.

Problema - Job Assignment
^^^^^^^^^^^^^^^^^^^^^^^^^

Un insieme :math:`J` contiene :math:`n` job. Un insieme :math:`W`
contiene :math:`m` worker. Una relazione :math:`R\subseteq J \times W`,
tale che :math:`(j, w)\in R` se e solo se il job :math:`j` può essere
eseguito dal worker :math:`w`. Trovare il più grande sottoinsieme
:math:`O\subseteq R` tale che:

-  ogni job venga assegnato al più ad un worker
-  ad ogni worker venga assegnato al più un job

Algoritmi Probabilistici
------------------------

Negli algoritmi probabilistici, il calcolo delle probabilità è applicato
non ai dati di input, ma ai dati di output.

In questo capitolo discuteremo algoritmi la cui correttezza è
probabilistica (Montecarlo) e algoritmi corretti il cui tempo di
funzionamento è probabilistico (Las Vegas).

Algoritmi Montecarlo
^^^^^^^^^^^^^^^^^^^^

Test di primalità
~~~~~~~~~~~~~~~~~

Vogliamo trovare un algoritmo per determinare se un numero in input
:math:`n` è primo. Una soluzione inefficiente testa tutti gli interi fra
:math:`2` e :math:`\sqrt{n}`.

::

   boolean isPrimeNaif(int n)
       for i=1 to sqrt(n) do
           if n/i == floor(n/i) then
               return false
       return true

Per migliorare l’algoritmo possiamo ricordare il piccolo teorema di
Fermat che dimostra che se :math:`n` è primo, allora:

.. math:: \forall b,2\le b < n:\ b^{n-1} \mod n=1

Allora:

::

   boolean isPrime1(int n)
       b = random(2, n-1)
       if b^{n-1} mod n != 1 then
           return false
       return true

Tuttavia esistono dei numeri composti che non sono primi ma rispettano
la condizione. Infatti il piccolo teorema di Fermat non è un se e solo
se: se il numero è primo allora la condizione vale, ma non il contrario.
Dobbiamo sfruttare un altro risultato teorico per migliorare
l’algoritmo.

Miller-Rabin: Se :math:`n` è **primo**, allora per ogni intero
:math:`b`, con :math:`2\le b < n` valgono entrambe le seguenti
condizioni:

-  :math:`mcd(n, b)=1`
-  :math:`b^m\ mod\ n = 1\lor \exists i, 0\le i < v:b^{m2^i}mod\ = n-1`

con :math:`n-1=m2^v`, :math:`m` dispari.

Contrapposizione: Se esiste un intero :math:`b` con :math:`w\le b < n`
tale che almeno una delle seguenti condizione è vera:

-  :math:`mcd(n, b)\neq 1`
-  :math:`b^m\ mod\ n\ne 1 \land \forall i, 0\le i<v:b^{m2^i}mod\ n\neq n-1`

allora :math:`n` è **composto**.

::

   boolean isPrime(int n)
       for i =1 to k do
           b=random(2, n-1)
           if isComposize(n, b) then
               return false
       return true

Complessità: :math:`O(klog^2(n)log(log(n))log(log(log(n))))`. Rabin ha
dimostrato che se :math:`n` è composto allora ci sono almeno
:math:`(n-1)^{3/4}` testimoni in :math:`[2, ..., n-1]`. Il test di
compostezza ha una probabilità inferiore a :math:`1/4` di rispondere
erroneamente.

Espressione polinomiale nulla
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Data un’espressione algebrica polinomiale :math:`p(x_1, ..., x_n)` in
:math:`n` variabili, determinare se :math:`p` è identicamente nulla
oppure no. Una funzione polinomiale è identicamente nulla se è uguale a
zero per ogni valore della variabile indipendente,
:math:`p(x)=0\ \forall x\in D`.

Algoritmo:

-  Si genera una :math:`n`-pila di valori :math:`v_1, ..., v_n`
-  Si calcola :math:`x=p(v1, ..., v_n)`

   -  Se :math:`x\neq 0`, :math:`p` non è identicamente nulla
   -  Se :math:`x=0`, :math:`p` potrebbe essere identicamente nulla

-  Se ogni :math:`v_i` è un valore intero casuale compreso fra :math:`1`
   e :math:`2d` dove :math:`d` è il grado del polinomio, allora la
   probabilita’ di errore non supera :math:`\frac{1}{2}`.
-  Si ripete :math:`k` volte, riducente la probabilita’ di errore a
   :math:`(\frac{1}{2})^k`.

Strutture dati probabilistiche
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Alcune strutture dati utili viste in precedenza sono:

-  Bit set: si usa un solo bit per oggetto ma bisogna avere una elenco
   prefissato di oggetti
-  Tabelle hash: struttura dinamica ma alta occupazione di memoria

Introduciamo ora i **Bloom filters**, struttura dinamica con bassa
occupazione di memoria, ma elementi non possono essere cancellati e non
si ha memorizzazione con una risposta probabilistica.

Le funzioni che possiamo chiamare sono:

-  :math:`insert(key)`: Inserisce l’elemento :math:`key` nel bloom
   filter
-  :math:`boolean contains(key)`: se restituisce **false** allora
   l’elemento :math:`key` è sicuramente non presente nell’insieme. Se
   restituisce **true** l’elemento :math:`key` può essere presente
   oppure no (falsi positivi).

Sia :math:`\epsilon` la probabilità di falso positivo. I bloom filter
richiedono :math:`1.44log_2(\frac{1}{\epsilon})` bit per elemento
inserito.

Implementazione: si ha un vettore booleano :math:`A` si :math:`m` bit,
inizializzato a **false** e :math:`k` funzioni hash
:math:`h_1, h_2, ..., h_k:U\rightarrow [0, m-1]`.

::

   insert(key)
       for i=1 to k do
           A[h_i(key)]=true

   boolean contains(key)
       for i=1 to k do
           if A[h_i(key)]==false then
               return false
       return true

Qualche formula ora senza dimostrazione:

-  Dati :math:`n` oggetti, :math:`m` bit, :math:`k` funzioni hash, la
   probabilità di un falso positivo è pari a
   :math:`\epsilon (1-e^{\frac{-kn}{m}})^k`
-  Dati :math:`n` oggetti e :math:`m` bit, il valore ottimale per
   :math:`k` è pari a :math:`k=\frac{m}{n}ln2`
-  Dati :math:`n` oggetti e una probabilità di falsi positivi
   :math:`\epsilon`, il numero di bit :math:`m` richiesti è pari a
   :math:`m=-\frac{nln\epsilon}{(ln2)^2}`

Algoritmi Las Vegas
^^^^^^^^^^^^^^^^^^^

Agli algoritmi statistici sui vettore estraggono alcune caratteristiche
statisticamente rilevanti da un vettore numerico, come la media, la
varianza o la moda.

Problema della selezione
~~~~~~~~~~~~~~~~~~~~~~~~

Dato un array :math:`A` contenente :math:`n` valori e un valore
:math:`1\le k \le n`, trovare l’elemento che occuperebbe la posizione
:math:`k` se il vettore fosse ordinato.

Da notare che il problema di trovare la mediana è equivalente al
problema della selezione con :math:`k=\frac{n}{2}`

Ovviamente possiamo ordinare il vettore e prendere il valore in
posizione :math:`k`, con costo :math:`O(nlogn)`. Per piccoli valori di
:math:`k` si potrebbe invece create un heap e poppare il min finché non
arriviamo al :math:`k`-appesimo min.

Un’approccio potrebbe essere utilizzare il quick sort assumendo che la
probabilità di scegliere un numero come pivot sia la stessa tra tutti i
numeri del vettore. A questo punto si può dimostrare che il tempo medio
è :math:`O(n)`.

::

   Item selection(Item[] A, int start, int end, int k)
       if start==end then
           return A[start]
       else
           int j = pivot(A, start, end)
           int q = j-start+1
           if k==q then
               return A[j]
           else if k < q then
               return selection(A, start, j-1, k)
           else
               return selection(A, j+1, end, k-q)

Ordinamento II
--------------

Algoritmi noti:

-  SelectionSort: :math:`\Theta (n^2)`
-  InsertionSort: :math:`\Omega (n), O(n^2)`, iterativo. Adatto per
   piccoli valori, sequenza quasi ordinate.
-  ShellSort: :math:`\Omega (n), O(n^{\frac{3}{2}})`, adatto per piccoli
   valori, sequenze quasi ordinate.
-  MergeSort: :math:`\Theta (nlogn)`, richiede :math:`O(n)` spazio
   aggiuntivo, ricorsivo. Buona performance in cache, buona
   parallelizzazione.
-  HeapSort: :math:`\Theta (nlogn)`, sul posto, iterativo. Cattiva
   performance in cache, cattiva parallelizzazione. Preferito in sistemi
   embedded.
-  QuickSort: :math:`\Omega (nlogn), O(n^2)` ricorsivo. Buona
   performance in cache, buona parallelizzazione, buoni fattori
   moltiplicativi.

E’ possibile dimostrare che qualunque algoritmo di ordinamento basato su
confronti ha una complessità :math:`\Omega (nlogn)`. Infatti si può
immaginare un qualunque algoritmo basato sui confronti come un albero di
decisione. L’altezza dell’albero rappresenta il numero di confronti
eseguiti nel caso pessimo, questa è almeno :math:`logk` con :math:`k`
numero di foglie.

Counting Sort
^^^^^^^^^^^^^

Assumiamo che i numeri da ordinare sono compresi in un intervallo
:math:`[1..k]`. Costruiamo un array :math:`B[1..k]` che conta il numero
di volte che un valore compreso in :math:`[1..k]` compare in :math:`A`.
Ricolloca i valori cosi ottenuti nel vettore da ordinare :math:`A`.

::

   countingSort(int[] A, int n, int k)
       int[] B = new int[1..k]
       for i=1 to k do
           B[i]=0
       for j=1 to n do
           B[A[j]]++;
       j=1
       for i=1 to k do
           while B[i]>0 do
               A[j]=i
               j=j+1
               B[i]=B[i]-1

Complessità :math:`O(n+k)`, se :math:`k=O(n)` allora la complessità è
:math:`O(n)`. Richiede :math:`O(k)` memoria aggiuntiva.

Pigeonhole Sort
^^^^^^^^^^^^^^^

Se i valori non sono numeri interi, ma record associati ad una chiave da
ordinare, possiamo usare una lista concatenata per chiave e poi ordinare
soltanto la chiave.

Complessità :math:`\Theta (n+k)`, richiede :math:`O(n+k)` memoria
aggiuntiva. iterativo. Molto veloce quando :math:`k=O(n)`.

Bucket Sort
^^^^^^^^^^^

Assumiamo che i valori siano reali ed uniformemente distribuiti
nell’intervallo :math:`[0,1)` o che qualunque insieme di valori
distribuiti uniformemente può essere normalizzato nell’intervallo
:math:`[0,1)` in tempo lineare.

Allora possiamo dividere l’intervallo in :math:`n` sotto-intervalli di
dimensione :math:`\frac{1}{n}` detti bucket e poi distribuire gli
:math:`n` numeri nei bucket. Per l’ipotesi di uniformità, il numero
atteso di valori nei bucket è 1 dunque bucket può essere ordinato con
Insertion Sort in :math:`O(n)` ammortizzato.

Proprietà degli algoritmi di ordinamento
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Un algoritmo di ordinamento è detto **stabile** se preserva l’ordine
iniziale tra due elementi con la stessa chiave.

-  Gli algoritmi stabili già visti sono: Insertion Sort, Merge Sort e
   Pigeonhole Sort.

Possiamo rendere qualunque algoritmo stabile usando come chiave di
ordinamento la coppia :math:`(chiave,\ posizione\ iniziale)`.
