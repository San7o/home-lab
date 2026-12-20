Algorithms and Data Structures
==============================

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
