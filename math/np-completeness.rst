NP-completeness theory
======================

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
^^^^^^^^^^^^^^^^^^^^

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
^^^^^^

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
^^^^^^^^^^^^^^^^^^^^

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
^^^^^^^^^^^^^^^^^^^^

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
^^^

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
^^^^^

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
----------------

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
---------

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
--------------------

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
---------------------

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
-----------------------------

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

