Termodinamica
=============

“La termodinamica e’ quella branca della fisica che tratta sistemi con
molti componenti.”

Quantità note
-------------

-  numero di Avogadro :math:`N_A = 6,022 * 10^{23}\ \frac{1}{mol}`,
   definito come il numero di atomi di carbonio-12 presenti in 12 grammi
   di tale sostanza (questa definizione e’ stata rimpiazzata, ora
   :math:`N_A` e’ definito come un valore assoluto dalla definizione di
   mole)
-  mole :math:`n = \frac{N}{N_A}\ mol` , ossia il numero di molecole
   (protoni e neutroni) diviso il numero di Avogardo. Rappresenta la
   quantità di sostanza che contiene esattamente :math:`N_A` entità
   elementari.
-  l’unita’ di massa atomica :math:`uma` e’ un’unita’ di misura della
   massa ed e’ definita come la dodicesima parte della massa dell’atomo
   di carbonio-12. :math:`1\ uma=1,66\cdot 10^{-24}`. In pratica questa
   rappresenta la massa di un singolo protone o neutrone (circa uguali).
-  densità di massa
   :math:`\delta = \frac{m}{V}\ [\frac{M}{L^3}] \frac{Kg}{m^3}`
-  densità molare
   :math:`\mu = \frac{n}{V} [\frac{mol}{L^3}] \frac{mol}{m^3}`

Pressione
---------

Definiamo la **pressione** come:

.. math:: p =^{def} \frac{|\vec{F_{\bot s}}|}{S}\ [F/L^2] \frac{N}{m^2} = 1Pa

Inoltre:

-  :math:`1\ bar = 10^5\ Pa`
-  :math:`1\ atm = 1,013\ bar`

Il fatto che c’e’ una forza implica che c’e’ una pressione.

Teoria cinetica dei gas
-----------------------

Supponiamo di avere un parallelepipedo di dimensioni :math:`L_x`,
:math:`L_y` e :math:`L_z` con una certa quantità di materia :math:`N` e
:math:`m` particelle :math:`m_i`. Assumiamo che:

-  le particelle non interagiscono tra di loro, ossia la forza percepita
   di una particella da tutte le altre e’ nulla.
-  gli urti nelle parete sono elastici con la massa delle pareti
   infinitamente più grande di quella delle particelle.
-  il raggio delle particelle sia trascurabile

Applichiamo ora una velocità ad una particella. Dato che gli urti con le
pareti sono elastici, l’angolo :math:`\theta` che formerà la particella
con la parete si conserverà e la pallina continuerà a rimbalzare sulle
pareti. Le varie palline spingono sulle pareti, allora calcolando la
pressione su una certa dimensione:

.. math:: P_x = \frac{F_x}{L_yL_z}

.. math:: F_{ix}= -\frac{J}{\Delta t} = -\frac{(\vec{p_f} - \vec{p_i})\hat x}{\Delta t} = \frac{mv_{ix} - mv_{fy}}{\Delta t}= \frac{2mv_{ix}}{\Delta t}

Ora, consideriamo il tragitto di una particella che percorre :math:`L_x`
avanti e indietro, percorrendo esattamente una lunghezza pari a
:math:`2L_x`. Usando :math:`\frac{d2Lx}{dt}=v_x`,
:math:`dt=\frac{2L_x}{v_x}`:

.. math:: F_{ix}=\frac{2mv_x}{\frac{2L_x}{v_x}} = \frac{mv_x^2}{L_x} = \sum_{i=1}^N \frac{m_iv_{xi}^2}{L_x} = \frac{m}{L_x}N\frac{\sum_{i=1}^N v_{xi}^2}{N} = \frac{Nm<v_x^2>}{L_x}

“Un’impulso, moltiplicato per la frequenza dell’urto, mi da una forza.”
“<>” significa media.

.. math:: P_x = \frac{Nm<v_x^2>}{L_xL_yL_z} = \frac{Nm<v_x^2>}{V}

Allo stesso modo vale la pressione lungo le altre dimensioni. Allora:

.. math:: pV = Nm<v_{x, y, z}^2>

Osserviamo che la media tra queste quantità non dipende da dove sono
messi gli assi :math:`x`, :math:`y`, :math:`z`, Questo si può vedere
graficamente, dove metto gli assi e’ una scelta arbitraria (non lo
impone la natura). Allora la media e’ uguale su ogni dimensione, infatti
**non posso distinguere tra una direzione dall’altra**:
:math:`<v^2> = <v_x^2> + <v_y^2> + <v_z^2>` e
:math:`<v_x^2> = <v_y^2> = <v_z^2>` allora :math:`<v^2> = 3 <v_x^2>`.
Questo perché, dato che non esiste una direzione preferenziale, posso
“swappare” le direzioni e ottenere lo stesso risultato, ne consegue
quanto detto sopra. Dunque:

.. math:: pV = Nm \frac{1}{3}<v^2>

.. math:: pV = \frac{2}{3}N<E_k>

Aumentare la pressione significa aumentare l’energia cinetica media
delle particelle. Da questa formula, sapendo pressione, volume, moli e N
possiamo calcolare l’energia cinetica media e la velocità quadratica
media. Da notare che la velocità media sara’ la radice quadrata di
quest’ultima.

Allora, chiamando l’energia cinetica media come **energia interna**
vale:

.. math:: U=N <E_k>\  = \frac{3}{2}pV

Utilizzando l’equazione di stato dei gas perfetti (che vedremo più
avanti):

.. math:: U = \frac{3}{2}nRT

Il termometro
-------------

Un termometro è uno strumento che ad una variazione della temperatura
corrisponde una variazione valutabile T(x). E’ importante che questa
variazione sia lineare. La calibrazione dello strumento può essere
trovata sperimentalmente, infatti

.. math::  T_0 = \beta X_0 

.. math::  \beta = \frac{T_0}{X_0} 

dove :math:`T_0` e :math:`X_0` sono noti. Esistono diverse unità di
misura per la temperatura:

.. math::  t(°C) = T(K) - 273,16 °C 

.. math::  t(°F) = \frac{9}{5}t(°C) + 32 °F 

Esperimenti di Joule
--------------------

1. Si prenda un recipiente di pareti Adiabatiche, pieno d’acqua, con
   dentro un mulinello. Il mulinello è attaccato ad un filo collegato ad
   un peso fuori. Si mette un termometro per misurare l’acqua. Si fa
   cadere il peso così da avere un lavoro. Si misura che la temperatura
   dell’acqua è aumentata. Il lavoro della forza peso si trasferisce sul
   mulinello e causa una differenza di temperatura.

   .. math::  W=mgh \rightarrow \Delta T 
2. Stesso contenitore ma con una resistenza. Quando viene fatta passare
   una corrente elettrica, l’acqua si scalda.

   .. math::  W=\frac{\Delta V^2}{R} \rightarrow \Delta T 
3. Stesso contenitore, con due placche che fanno attrito.

   .. math::  W_{attrito} = \mu N L n \rightarrow \Delta T 
4. Si consideri un palloncino che viene gonfiato

   .. math::  W = p\Delta V \rightarrow \Delta T 

Osserviamo che in ogni caso un lavoro produce una differenza di
temperatura. Dato che vi e’ lavoro vi e’ anche un’energia cinetica,
questa energia va all’interno del sistema e la chiameremo energia
interna :math:`U`.

.. math::  W = -\Delta U 

Una differenza di energia interna porta ad una differenza di
temperatura.

Il calore
---------

Osservo che a volume costante la variazione di temperatura e’
proporzionale al combustibile utilizzato e dalla massa da scaldare:

.. math:: \Delta T \propto m_{comb}

.. math:: m_{H_2O} \propto m_{comb}

Definisco il calore :math:`Q` come una quantità proporzionale alla massa
del combustibile che utilizzo. In questo modo posso astrarre il concetto
di combustibile con il concetto di calore. Ottengo che
:math:`Q \propto m\Delta T` , definisco il **calore specifico** come il
coefficiente di proporzionalità:

.. math:: Q = mc\Delta T

Definisco la capacita’ termica come la differenza di calore sulla
differenza di temperatura.

.. math::  C_\gamma = [\frac{dQ}{dT}]_\gamma 

Dato che :math:`Q` e’ proporzionale alla differenza di temperatura,
:math:`Q` comporterà’ anche una variazione di energia interna, in
particolare:

.. math::  Q = \Delta U_{int} = -W 

Il calore e’ dunque energia.

-  da notare che solo durante i cambi di fase, ad una differenza di
   calore non corrisponde una differenza di temperatura

Principio 0 della termodinamica
-------------------------------

Due corpi :math:`A` e :math:`B` si dicono in equilibrio termico quando
hanno la medesima temperatura, misurata con l’aiuto di un terzo corpo,
il termometro :math:`C`. Quando :math:`T_A = T_C` e :math:`T_C=T_B` per
transitività si afferma che :math:`T_A = T_B` e quindi :math:`A` e
:math:`B` sono in equilibrio termico.

Primo principio della termodinamica
-----------------------------------

L’energia interna di un sistema termodinamico isolato e’ costante.

Più in generale, in un sistema chiuso (non vi e’ scambio di sostanza),
vale:

.. math::  \Delta U_{int} = Q - W 

Notiamo che, se vi è una **trasformazione ciclica**, ossia la
temperatura iniziale è uguale a quella finale, e sapendo che la
differenza di energia interna e’ una funzione di stato ossia dipende
solo dallo stato iniziale e finale (questo verrà’ mostrato
nell’esperimento dell’espansione libera dei gas più avanti), allora la
differenza di energia interna e’ uguale a 0, dunque :math:`Q = W`. Da
qui, “nulla si crea, nulla di distrugge, tutto si trasforma”.

Analizziamo il differenziale:

.. math::  dU_{int} = \delta Q - \delta W 

**Nota**: :math:`dU_{int}` è un differenziale esatto, mentre i due
:math:`\delta` sono differenziali inesatti. Infatti, osserviamo che
:math:`d U_{int}` non dipende dal percorso (essendo una funzione di
stato, lo vedremo più avanti), mentre :math:`\delta Q` e
:math:`\delta W` si. La differenza di questi non dipende dal percorso,
si potrebbe dire che la dipendenza dal percorso di :math:`Q` e :math:`W`
si annulla a vicenda per trovare qualcosa che non dipende dal percorso.
Dire “variazione di calore” o “di lavoro” non e’ esatto proprio perché
e’ una variazione che dipende dalla trasformazione termodinamica
eseguita.

Convenzione dei segni
---------------------

-  Chiamo un lavoro negativo il lavoro che il sistema riceve, e un
   lavoro positivo quello che esce.
-  Chiamo calore positivo quello entrante e negativo quello uscente.

Alcune Definizioni
------------------

Sistema termodinamico
~~~~~~~~~~~~~~~~~~~~~

Definiamo un **sistema termodinamico**, un sistema esteso di materia che
si può trasformare ossia è soggetto a *trasformazioni termodinamiche*.
Il sistema è immerso in un **ambiente**. Il sistema più l’ambiente è
detto **universo**. L’unico sistema senza un’ambiente esterno è
universo.

Stato termodinamico e variabili termodinamiche
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il sistema termodinamico si trova in un certo **stato termodinamico**
che e’ dato da una serie di variabili, che nei gas perfetti sono
:math:`p`, :math:`V`, :math:`n`, :math:`R`, :math:`T`. Queste solo ne
variabili che definiscono lo stato, ovvero sono usate nell’\ **equazione
di stato**:

.. math:: f(p, V, n, R, T) = 0

Equilibrio termodinamico
~~~~~~~~~~~~~~~~~~~~~~~~

Un sistema si dice in **equilibrio termodinamico** quando soddisfa 3
equilibri:

-  **Equilibrio meccanico**: non ci devono essere forze tra i corpi, i
   corpi sono indipendenti. La pressione e’ la stessa.
-  **Equilibrio ionico**: prese due parti :math:`A` e :math:`B`
   **qualsiasi**, non ci devono essere reazioni chimiche tra di loro.
-  **Equilibrio termico**: presi :math:`A` e :math:`B` qualsiasi, la
   temperatura in a deve essere uguale alla temperatura in B in media,

Trasformazione termodinamica
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il passaggio da uno stato termodinamico all’altro e’ detta
**trasformazione termodinamica**.

Tipologie di ambienti
---------------------

-  un sistema si dice **aperto** se consente un flusso con l’ambiente
   esterno, sia di massa sia di energia.
-  un sistema si dice **chiuso** se consente un flusso di energia con
   l’ambiente esterno ma non di massa.
-  un sistema si dice **adiabatico** quando non scambia calore con
   l’ambiente; altrimenti il sistema e’ **diatermico** ossia il calore
   si scambia fino a raggiungere una situazione di equilibrio.
-  inoltre, un sistema si dice isolato se non permette un flusso né di
   energia né di massa con l’ambiente esterno.

Modi di trasmissione del calore
-------------------------------

Conduzione
~~~~~~~~~~

Ho un corpo (sorgente) e una barra di metallo. Il corpo è a contatto con
l’estremità della barra ed ha capacità di fornire calore (potenzialmente
infinita).

-  non c’è spostamento, eppure il calore si trasferisce da un’atomo
   all’altro

Convezione
~~~~~~~~~~

La convezione si attua quando si spostano delle masse di materia
all’interno del sistema (caratteristico di un fluido). Abbiamo una
sorgente ideale a contatto con una scatola. Dentro la scatola c’è
dell’acqua (un fluido). Osservando il sistema notiamo che la pressione
tende a muoversi, muovendosi torna allo stato iniziale. Il processo
continua finchè tutto il fluido avrà una temperatura finale.

Irraggiamento e legge di Stefan-Boltzmann
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Il potere emissivo di un corpo (un’energia) è uguale alla **costante di
Stefan Boltzmann** per **emissività** (un corpo con emissività 0 non
dissipa mai, 1 dissipa sempre) per :math:`T^4`:

.. math::  \epsilon = \sigma eT^4

-  La costante di proporzionalità detta costante di Stefan-Boltzmann
   vale:

   .. math::  \sigma = 5,67 \cdot 10^{-8} \frac{J}{m^2sK^4} 
-  :math:`e` rappresenta una sorta di efficienza

Il contenitore perfetto dovrebbe essere con le pareti interne ed esterne
riflettenti e un livello di aria per non permettere la conduzione (come
le doppie finestre). Questo contenitore e’ detto **vaso di Dewar** o
thermos.

Cambiamenti di stato
--------------------

Una fase è uno stato di aggregazione della materia.

Possiamo classificare 3 stati della materia in base al loro **volume** e
**forma**:

-  **solido**: il corpo ha un volume e forma propria
-  **liquido**: il corpo ha un suo volume ed assume la forma del
   contenitore
-  **gassoso**: il corpo non ha un volume proprio e prende la forma del
   contenitore

Disegnando la temperatura sulla pressione otteniamo il grafico dei cambi
di fase. Osserviamo che, per l’acqua, a 273.5K e 1 atm si trova un punto
triplo dove convivono 3 stati della materia diversi. Osserviamo che vi
e’ un’ulteriore punto interessante, detto punto critico, dove non vi e’
più distinzione tra liquido o gas e chiamiamo questa fase fluido.

-  Il passaggio da solido a liquido e’ detto **fusione**, l’opposto
   **solidificazione**.
-  Il passaggio da liquido a gas e’ detto **evaporazione**, l’opposto
   **condensazione**.
-  il passaggio da solido a gas e’ detto **sublimazione**, il contrario
   e’ **brinamento**.

Il processo di cambio di fase avviene a temperatura costante. La
quantità di calore per effettuare un cambio di fase e’ proporzionale
alla massa del corpo e la costante di proporzionalità e’ detta **calore
latente** di cambiamento di fase, che e’ diverso per ogni fase.

.. math:: Q=\lambda m

Gas Ideali
----------

Nel 1700 i fisici hanno trovato 4 leggi sperimentali che definiscono dei
gas detti “ideali”, questi sono gas rarefatti ossia poco densi o a bassa
pressione. I loro costituenti sono poco interagenti fra loro, hanno
volume trascurabile rispetto ai volumi in gioco del problema.

Prima Legge di Gay Lussac (isocore)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Per le trasformazioni **isocore** dove il volume rimane costante, vale:

.. math::  p = p_0(1+\beta t) 

Seconda Legge di Gay Lussac (isobare)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Per le trasformazioni **isobare**, ossia a pressione costante, vale:

.. math::  V = V_0(1+\alpha t) 

Osserviamo che questa formula rappresenta l’equazione di una retta in un
grafico temperatura-volume o temperatura-pressione in base a quale legge
di Gay Lussac si studia. Sperimentalmente, si scopre che tutte le rette
ruotano intorno allo stesso punto, sia per le isocore sia per le
isobare. Inoltre, questo punto di convergenza tocca la pressione 0 ed il
volume 0. Questo punto e’ interessante dato che non ha senso avere un
volume o una pressione negativa, dunque questo punto rappresenta la
temperatura minima assoluta, che è -273,16 gradi centigradi, dove non e’
possibile scendere sotto. lo chiamo 0 assoluto e da qui inizia la scala
kelvin.

Legge di Boyle
~~~~~~~~~~~~~~

Se la temperatura non varia, allora il prodotto tra pressione e volume
e’ costante:

.. math::  p_i V_i = p_fV_f 

Legge di Avogadro
~~~~~~~~~~~~~~~~~

Volumi uguali di gas diversi, aventi la stessa temperatura e la stessa
pressione, contengono lo stesso numero di molecole.

In altre parole, una mole di un gas, ad un certo valore di pressione e
temperatura, occupa sempre lo stesso volume.

Equazione di stato dei gas perfetti
-----------------------------------

Unendo le 4 leggi viste sopra, ottengo che:

-  dalla legge di Gay Lussac, a volume costante vale :math:`p\propto T`
-  dalla legge di Boyle a temperatura costante vale
   :math:`p\propto \frac{1}{V}`
-  dalla legge di Avogadro che a temperatura e pressione costante vale
   :math:`V\propto N`

allora :math:`pV\propto NT`. Chiamiamo la costante di proporzionalità
**costante di Boysman** :math:`K_b`. Dunque:

.. math:: pV = NK_b T

Utilizzando :math:`n = \frac{N}{N_a}` e :math:`nR = N_aK_b` possiamo
anche scrivere:

.. math:: pV = nN_AK_bT = nRT

-  costante di Boysman :math:`K_B = 1,38 * 10^{-23}`
-  numero di moli :math:`n`
-  numero di Avogadro :math:`N_A = 6,022 * 10^{23}\ \frac{1}{mol}`
-  :math:`R = \frac{pV}{nT} = 8,314 \frac{J}{K mol}`

Con una mole, ad una pressione e a 0 gradi:

.. math::  V = 22,4 

Da questi risultati, possiamo per esempio calcolare la densità di un
gas:

.. math:: d = \frac{m}{V}=\frac{m_{N_2}N}{V} = \frac{m_{N_2}P}{K_b T}

Lavoro dei Gas (ideali)
-----------------------

Nei gas, vale:

.. math:: dW = pdV

Dimostrazione: Supponiamo di avere un sistema composto da un cilindro ed
un pistone posto al di sopra che mantiene la tenuta. Assumiamo le pareti
completamente adiabatiche, assumiamo che il pistone sia in grado di
muoversi verso l’alto o verso il basso mantenendo la tenuta e senza
attrito.

Osserviamo che l’unico agente sul gas e’ il pistone, e che se non vi
fosse nessun agente che lo opponga, lui arriverebbe fino in fondo.
Tuttavia, questo non accade: esiste una forza del gas che respinge il
pistone verso l’alto. Possiamo vedere la forza del gas come la somma
delle molteplici molecole che compongono il gas (come abbiamo visto
nella teoria cinetica dei gas).

Dato che il gas fa contatto con la superficie del pistone :math:`S`, Il
lavoro e’ :math:`dW = \vec{F}_{gas} \cdot dl`. Assumiamo che :math:`dl`
sia verso l’alto, ossia e’ parallelo alla normale della superficie e
perpendicolare alla superficie :math:`S`.

Osserviamo che anche :math:`\vec{F}_{gas}` e’ perpendicolare a
:math:`S`. Come abbiamo fatto per per calcolare il lavoro della forza
peso, notiamo che l’unica componente che contribuisce al lavoro e’
quella verticale dunque :math:`dW = \vec{F}_{gas\ \bot} dl`. Vale che
:math:`p = \frac{\vec{F}_{gas\ \bot}}{S}` , allora
:math:`\vec{F}_{gas\ \bot}= pS` e possiamo scrivere:

.. math:: dW = pSdl

inoltre osserviamo che la differenza di volume e’ la superficie per la
differenza di altezza :math:`\Delta V = S\Delta l`, dunque:

.. math:: dW = pdV

vale anche:

.. math:: W_{A\rightarrow B} \int_A^B p(V)dV

abbiamo dimostrato una formula interessante. Possiamo osservare che
:math:`p=\frac{nRT}{B}` e sostituirla nella formula di integrale,
tuttavia questo non e’ corretto. Infatti l’equazione di stato descrive
lo stato di un sistema termodinamico in un certo momento di statica,
**non** il suo cambiamento nel tempo, dunque non e’ applicabile come
differenziale.

Per utilizzarla dobbiamo assumere che l’allontanamento dall’equilibrio
e’ trascurabile e chiamiamo queste trasformazioni **quasistatiche**. Nel
dettaglio, ogni punto della trasformazione può essere visto come in
stato di equilibrio.

.. math:: W=\int nRT\frac{dV}{V}

Esperimento dell’espansione libera di un gas
--------------------------------------------

Supponiamo di avere un contenitore con pareti rigide ed adiabatiche.
Divido a meta’ il contenitore, con gas in una meta’ e il vuoto
dall’altra, e inserisco un termometro nella parte con il gas. Ora
togliamo il divisore e aspettiamo, il sistema e’ **lasciato a se
stesso**, libero di evolvere.

**Osserviamo che la temperatura finale e’ identica alla temperatura
iniziale**, il volume del gas raddoppia e la pressione dimezza. Possiamo
vedere questo esperimento anche, per esempio, aprendo un contenitore
nello spazio. Il gas si espanderebbe all’infinito, diminuendo la
pressione e mantenendo la temperatura costante.

Osserviamo che il volume del contenitore non cambia, dunque il lavoro
:math:`pdV` e’ pari a :math:`0`. Inoltre non vi e’ scambio di calore con
l’esterno dato che il contenitore e’ adiabatico, :math:`Q=0`. Allora
dalla prima legge della termodinamica:

.. math:: \Delta U_{int} = 0

Nel nostro modello dei gas perfetti, vale che lo stato del gas dipende
dalle variabili di stato ossia :math:`p, V, n, T`. Tenendo costante
:math:`n`, osserviamo che qualsiasi cambiamento di :math:`p` e :math:`V`
avremo sempre la stessa temperatura :math:`T`. Se :math:`U_{int}`
dipendesse da :math:`p` o :math:`V`, cambiamenti di :math:`p` o
:math:`V` dovrebbero cambiare :math:`U_{int}`, quindi :math:`U_{int}`
non può dipendere da :math:`p` o :math:`V`.

Allora :math:`U_{int}` e’ solo funzione di :math:`T`:

.. math:: U_{int} = U_{int}(T)

Questo e’ un risultato teorico importante. L’energia interna e la
temperatura sono profondamente collegate.

Trasformazioni notevoli
-----------------------

Discutiamo ora su alcune trasformazioni degne di nota, ognuna delle
quali tiene un parametro costante. In particolare, abbiamo le seguenti
trasformazioni:

-  **isoterma**: :math:`T=cost`
-  **isobara**: :math:`p=cost`
-  **isocora**: :math:`V=cost`
-  **adiabatica**: :math:`\delta Q=0`

Isobara
~~~~~~~

Nelle trasformazioni isobare, vale:

.. math:: p=cost

Allora:

.. math:: dU = \delta Q_p - \delta W_p

.. math:: \delta W_p = pdV

.. math:: \delta Q_p=mc_pdT

Dove :math:`c_p` e’ il coefficiente a pressione costante. Passando al
caso continuo. In questo caso possiamo propriamente scrivere :math:`dQ`
in quanto il percorso e’ stato scelto.

.. math:: W=\int_i^f pdV=p(V_f - V_i)

.. math:: Q=\int_{(p)i}^f dQ = mc_p(T_f-T_i)

Isocora
~~~~~~~

Nelle trasformazioni isocore vale:

.. math:: V=cost

.. math:: dU=\delta Q_V - \delta W_V

.. math:: \delta Q_V = mc_VdT

.. math:: dU=\delta Q_V

Osserviamo che il calore e’ uguale alla differenza di energia interna
che non dipende dal percorso, e vale:

.. math:: dU=mc_VdT

Possiamo usare sempre questa formula, notando che stiamo usando il
calore specifico a volume costante. Questa e’ proprio l\ **a legge che
collega la differenza di energia interna e la differenza di
temperatura**.

Isoterma
~~~~~~~~

Nelle trasformazioni isoterme, vale:

.. math:: T=cost

.. math:: dU=\delta Q_T - \delta W_T

Dalla formula della differenza di energia trovata precedentemente, vale:

.. math:: dU=0

.. math:: W_T=\int_i^f pdV=\int_i^f nRT\frac{dV}{V}=nRTln[\frac{V_f}{V_i}]

Allo stesso modo :math:`Q_T` dato che :math:`Q_T=W_T`. A livello
grafico, e’ interessante sapere che per ogni punto passa una ed una sola
isoterma.

Adiabatica
~~~~~~~~~~

Vale:

.. math:: Q=0,\ \delta Q=0,\ \delta W=pdV,\ dU=mc_VdT

.. math:: dU=-\delta W

Relazione di Mayer
------------------

Vale:

.. math:: pV=nRT

differenziando a sinistra e a destra otteniamo:

.. math:: d[pV]=nRd[T]

Dato che :math:`d(pV)=pdV+Vdp`:

.. math:: pdV+Vdp = nRdT

Dato che :math:`pdV=\delta W=\delta Q-dU=\delta Q-nc_VdT`, con
:math:`c_V` calore specifico molare, vale:

.. math:: \delta Q-nc_VdT+Vdp=nRdT

Nel caso delle **isobare**, dove :math:`dp=0`:

.. math:: \delta Q-nc_VdT=nRdT

.. math:: nc_PdT-nc_VdT=nRdT

Allora (relazione di Mayer):

.. math:: c_p-c_V=R

Espressioni Analitiche
----------------------

Le espressioni analitiche sono:

-  isocora: :math:`V-cost=0`
-  isobara: :math:`p-cost=0`
-  isoterma: :math:`pV-cost=0`
-  adiabatica: :math:`f(pV)=?0`

Siamo interessati a studiare l’espressione analitica delle
trasformazioni adiabatiche. Vale:

.. math:: dU=-\delta W

.. math:: nc_VdT=-pdV

Dato che un’adiabatica e’ anche un’isoterma:

.. math:: nc_VdT=-nRT\frac{dV}{V}

.. math:: nc_V\frac{dT}{T}=-nR\frac{dV}{V}

.. math:: c_V\frac{dT}{T}=-(c_p-c_V)\frac{dV}{V}

.. math:: \frac{dT}{T}=-(\frac{c_p}{c_V}-1)\frac{dV}{V}

.. math:: d[lnT]=(1-\gamma)d[lnV]

Con :math:`\frac{c_p}{c_V}=\gamma > 1`. Ora integro, ottenendo:

.. math:: ln[\frac{T_f}{T_i}]=(1-\gamma)ln[\frac{V_f}{V_i}]

.. math:: ln[\frac{T_f}{T_i}]=ln[\frac{V_f}{V_i}^{1-\gamma}]

.. math:: \frac{T_f}{T_i}=(\frac{V_f}{V_i}^{1-\gamma})

.. math:: T_fV_f^{\gamma -1}=T_iV_i^{\gamma -1}

.. math:: TV^{\gamma -1}=cost'

.. math:: \frac{pV}{nRT}V^{\gamma-1}=cost'

.. math:: pV^{\gamma}=nRcost'

.. math:: pV^{\gamma}=cost

Dato che, dalla teoria cinetica dei gas:

.. math:: dU=\frac{3}{2}nRdT

.. math:: dU=nc_VdT

vale:

.. math:: c_V=\frac{3}{2}R

dove :math:`3` sono i gradi di libertà del gas. Più in generale:
:math:`c_V=\frac{l}{2}R`. Usando la legge di Mayer possiamo computare
:math:`c_P` da :math:`c_V`:

-  gas monoatomici:
   :math:`l=3,\ c_V=\frac{3}{2}R,\ c_p=\frac{5}{2}R, \gamma = \frac{5}{3}`
-  gas biatomici:
   :math:`l=5,\ c_V=\frac{5}{2}R,\ c_p=\frac{7}{2}R,\ \gamma = \frac{7}{5}`

Ad esempio l’ossigeno e’ un gas biatomico perché ha una molecola formata
da due atomi di idrogeno.

Macchina Termica
----------------

Una macchina termica lavora tra due sorgenti di calore a due diverse
temperature :math:`T_1` e :math:`T_2`. Assumiamo che il sistema sia
costituito da un gas ideale. La macchina termica sottrae calore dalla
sorgente più calda, usa parte di quell’energia per produrre lavoro e
cede alla sorgente fredda una parte del calore.

Vale:

.. math:: W=Q_A - |Q_C|

-  :math:`Q_A`: calore assorbito
-  :math:`Q_C`: calore ceduto
-  :math:`W`: lavoro prodotto dalla macchina

Cicli termodinamici
-------------------

In un percorso termodinamico chiuso, la differenza di energia interna
sara’ 0: :math:`\Delta U = U_f - U_i = U(T_f)-U(T_i)=0` . Disegnando il
piano :math:`pV` si osserva che i cicli percorsi in senso orario hanno
lavoro positivo (detti cicli termici o macchine termiche) e quelli
percorsi in senso antiorario hanno lavoro negativo (detti cicli
frigoriferi o macchine frigorifere).

Per le macchine termiche, definiamo il **rendimento** come:

.. math:: \eta =^{def} \frac{W}{Q_A}

dove :math:`Q_A` e’ il calore assorbito dalla macchina e :math:`W` e’ il
lavoro totale. Allora:

.. math:: \eta = \frac{W}{Q_A}=\frac{Q_A-|Q_C|}{Q_A}=1-\frac{|Q_C|}{Q_A}

dove :math:`Q_C` e’ il calore ceduto dalla macchina. Nelle macchine
frigorifere chiamiamo il **coefficiente di prestazione** come:

.. math:: C.P. = \frac{Q_A}{|W_{entrante}|}

Ciclo di Carnot
---------------

Notiamo anzitutto che un ciclo e’ reversibile se tutte le sue parti sono
reversibili. Il ciclo di Carnot e’ formato da due isoterme
:math:`A\rightarrow B,\ C\rightarrow D` e due adiabatiche
:math:`B\rightarrow C,\ D\rightarrow A`.

.. math:: \Delta U_{TOT}=\Delta U_{AB}+\Delta U_{BC}=0

.. math:: Q_{TOT}=nrT_2\ln[\frac{V_B}{V_A}]+nRT_1\ln [\frac{V_D}{V_C}]

.. math:: W_{TOT}=W_{AB}+W_{CD}

Possiamo calcolare il rendimento:

.. math:: \eta = 1 -\frac{|Q_C|}{Q_A}=1-\frac{nrT_1\ln [\frac{V_D}{V_C}]}{nrT_2\ln [\frac{V_B}{V_A}]}

Osserviamo che sapendo che :math:`p_DV_D^\gamma = p_AV_A^\gamma`,
:math:`p_BV_V^\gamma`, :math:`p_AV_A=p_BV_B` e :math:`p_CV_C=p_DV_D`
allora :math:`\frac{V_D}{V_C}=\frac{V_B}{V_A}`. Allora i logaritmi si
semplificano ed otteniamo:

.. math:: \eta = 1-\frac{T_1}{T_2}

Ciclo di Otto
-------------

Il ciclo di otto e’ caratterizzato da una isobara, una adiabatica, una
isocora, una adiabatica e un’altra isocora.

.. math:: \eta = 1-\frac{|T_A-T_B|}{T_C-T_B}

Sistema Reversibile Definizione
-------------------------------

Una trasformazione si dice **reversibile** quando e’ possibile riportare
allo stato iniziale **sia il sistema, sia il sistema esterno**.

Seconda legge della termodinamica
---------------------------------

Enunciato di Kelvin-Plank
~~~~~~~~~~~~~~~~~~~~~~~~~

Non e’ possibile costruire una macchina il cui **unico** risultato sia
prendere del calore da una sorgente e trasformarlo interamente in
lavoro.

Enunciato di Clausius
---------------------

Non esiste nessuna trasformazione termodinamica il cui **unico** effetto
sia trasferire calore da una sorgente ad un’altra sorgente a temperatura
più calda.

Questi sono dei principi, dunque sono indimostrabili. Proviamo quindi a
dimostrare l’equivalenza dei due enunciati.

Assumiamo che esista una macchina che nega l’enunciato di Clausius,
dunque la macchina e’ in grado di trasferire calore :math:`Q_1` da una
sorgente :math:`T_1` and un’altra :math:`Q_2` più calda
:math:`T_2 > T_1` come unico effetto. Costruisco ora una seconda
macchina :math:`DISI` che prende del calore :math:`Q_2` da :math:`T_2` e
trasferisce :math:`-|Q_{1_{DISI}}|` calore a :math:`T_1` producendo
lavoro. Osserviamo che questa macchina e’ equivalente alla macchina che
dalla sorgente :math:`T_1` trasferisce :math:`Q_1 - |Q_{1_{DISI}}|`
calore producendo lavoro. Il calore che scambia a :math:`T_2` e’ pari a
:math:`Q_2 - Q_2 = 0`. Dunque il suo unico risultato e’ produrre lavoro,
che nega l’enunciato di Kelvin-Plank. Allora i due enunciati sono
equivalenti.

Dimostriamo ora l’inverso. Assumiamo di avere una macchina negante
l’enunciato di Kelvin-Plank che da una temperatura :math:`T_2` trasforma
:math:`Q_2>0` in lavoro :math:`W` come unico effetto. Costruisco ora una
seconda macchina :math:`DISI` che prende :math:`Q_{1_{DISI}}` da una
sorgente :math:`T_1 < T_2` e dal lavoro :math:`W` della prima macchina,
producendo :math:`-|Q_{2_{DISI}}|=Q_2`. Queste due equivalgono ad una
macchina che prende :math:`Q_{1_{DISI}}` calore da :math:`T_1` e
trasferisce :math:`-|Q_{2_{DISI}}|+Q_2` a :math:`T_2>T_1` . Infatti
:math:`(1)\ |W|+|Q_{1_{DISI}}|=-|Q_{2_{DISI}}|` dove il segno del lavoro
e’ negativo in quanto entrante alla macchina :math:`DISI`. Dato che
nella prima macchina, :math:`Q_2` si trasforma completamente in lavoro
:math:`W`, vale :math:`(2)\ Q_2=W`. Allora:

.. math:: -|Q_{2_{DISI}}|+Q_2=^{(2)}-|Q_{2_{DISI}}| + W =^{(1)} -|Q_{2_{DISI}}|-|Q_{1_{DISI}}|+|Q_{2_{DISI}}|

.. math:: =-|Q_{1_{DISI}}|

Questa macchina nega l’enunciato di Clausius.

Teorema di Carnot
-----------------

Presa una macchina qualsiasi :math:`X` che lavora tra due temperature
:math:`T_1` e :math:`T_2` e un’altra macchina **reversibile** :math:`R`
che lavora sulle stesse temperature, allora vale che per le loro
efficienze:

.. math:: \eta_{X(T_1, T_2)}\le \eta_{R(T_1, T_2)}

Dove:

-  :math:`<` vale se :math:`X` e’ irreversibile
-  :math:`=` vale se :math:`X` e’ reversibile

Da notare che tramite passaggi algebrici possiamo ottenere la seguente
formula:

.. math:: 1-\frac{|Q_1|}{Q_2}\le 1-\frac{T_1}{T_2} \rightarrow \frac{|Q_1|}{Q_2}\ge \frac{T_1}{T_2}\rightarrow -\frac{Q_1}{Q_2} \ge \frac{T_1}{T_2} \rightarrow \frac{Q_1}{T_1} +\frac{Q_2}{T_2} \le 0 

Dimostrazione: Procediamo per assurdo. Assumiamo di avere una macchina
:math:`x` che trasferisce :math:`Q_1^x` calore a :math:`T_1` prendendo
:math:`Q_2^x` calore da :math:`T_2 > T_1` e producendo lavoro :math:`W`.
Costruisco una seconda macchina :math:`R` simile alla prima ma
reversibile, dove prendo :math:`Q_2^R` da :math:`T_2 > T_1` e do
:math:`Q_1^R` a :math:`T_1` producendo lo stesso lavoro :math:`W`. Vale:

.. math:: Q_2^x - |Q_1^x| = W

.. math:: Q_2^R - |Q_1^R|= W

Uniamo ora la macchina :math:`x` alla versione reversa di :math:`R` in
una nuova macchina :math:`ABS` tale che il lavoro :math:`|W|` di
:math:`x` entra in :math:`R` come :math:`-|W|`. Questa macchina prenderà
:math:`|Q^{ABS}|=|Q_1^R|-|Q_1^x|` da :math:`T_1` e cederà
:math:`-|Q^{ABS}| = |Q_2^x| - |Q_2^R|` a :math:`T_2>T_1`, infatti vale:

.. math:: |Q_2^x|-|Q_1^x|=|Q_2^R|-|Q_1^R|

.. math:: |Q_2^x|-|Q_2^R|=|Q_1^x|-|Q_1^R|\ (1)

Per assurdo, supponiamo che :math:`\eta_x > \eta_R`, allora:

.. math:: \frac{W}{Q_2^x}>\frac{W}{Q_2^R}\rightarrow Q_2^x < Q_2^R \rightarrow Q_2^x - Q_2^R < 0\ (2)

Tuttavia :math:`(2)` viola :math:`(1)`.

Se assumiamo :math:`x` come reversibile, e per assurdo
:math:`\eta_{x^R} < \eta_{R}` dimostriamo che questo e’ impossibile, ed
e’ impossibile anche l’assurdo precedente. Dunque
:math:`\eta_{x^R}=\eta_R`.

Corollario
~~~~~~~~~~

-  Osserviamo che in natura esiste un’efficienza massima che e’ data
   dalla temperatura iniziale e quella finale:

.. math:: \eta_{X(T_1, T_2)}\le \eta_{MAX(T_1, T_2)}=1-\frac{T_1}{T_2}

Teorema di Clausius
-------------------

Il **teorema di Clausius** estende il teorema di Carnot ad :math:`n`
sorgenti:

.. math:: \frac{Q_1}{T_1}+\frac{Q_2}{T_2}\le 0\rightarrow \sum_{i=1}^N \frac{Q_i}{T_i}\le 0 \rightarrow \oint \frac{dQ}{T}\le 0

Si osserva che per le **reversibili** vale:

.. math:: \oint \frac{dQ}{T}=0

Questa e’ una primitiva importante, simile all’energia potenziale
discussa in precedenza in riferimento al lavoro delle forze
conservative. Infatti nel lavoro delle forze conservative vale che
l’integrale in una linea chiusa vale zero, e che esiste una primitiva
detta energia potenziale. Il teorema di Clausius per le **reversibili**
riprende questo concetto. Infatti, presi due percorsi diversi, ossia
trasformazioni differenti, vale che:

.. math:: \oint \frac{dQ}{T}=\int_{(1)A}^B{\frac{dQ}{T}}+\int_{(2)B}^A{\frac{dQ}{T}}=0

.. math:: \int_{(1)A}^B \frac{dQ}{T}=-\int_{(2)B}^A{\frac{dQ}{T}}

.. math:: \int_{(1)A}^B\frac{dQ}{T}=\int_{(2)A}^B\frac{dQ}{T}

Posso definire una primitiva :math:`F` tale che:

.. math:: \int_A^B \frac{dQ}{T}=F(A)-F(B)

osserviamo che questa e’ una funzione di stato, ossia dipende solo dai
punti :math:`A` e :math:`B`.

Entropia
--------

Da qui possiamo definire l’entropia delle **trasformazioni reversibili**
come:

.. math:: S\ |\ \Delta S_{A\rightarrow B}=S_B-S_A =^{def}\int_A^B \frac{dQ}{T}

o usando il differenziale:

.. math:: dS=^{def}\frac{dQ}{T}

.. math:: udm\{ S \}=\frac{1J}{1K}

Da notare che :math:`dQ` non e’ un differenziale esatto (dipende dal
percorso), mentre :math:`dS` lo e’. Notiamo inoltre che l’entropia e’
una grandezza *estensiva*, infatti aumentando la massa, l’entropia
aumenta in proporzione.

.. _corollario-1:

Corollario
~~~~~~~~~~

Assumiamo di avere un sistema isolato ed una trasformazione ciclica
irreversibile. Più precisamente, questa trasformazione e’ formata da una
parte reversibile :math:`A\rightarrow B` ed una parte irreversibile
:math:`B\rightarrow A`. Infatti vale :math:`\oint \frac{dQ}{T}<0`. Vale:

.. math:: \int_{(rev)B}^A \frac{dQ}{T}+\int_{(irrev)A}^B \frac{dQ}{T}<0

.. math:: \int_{(rev)B}^A \frac{dQ}{T}<-\int_{(irrev)A}^B \frac{dQ}{T}<0

.. math:: \int_{(rev)A}^B \frac{dQ}{T}>\int_{(irrev)A}^B \frac{dQ}{T}

.. math:: \Delta S_{A\rightarrow B}>\int_{(irrev)A}^B\frac{dQ}{T}

Osserviamo che qualora il ciclo non fosse reversibile, siamo in grado di
calcolare solo il limite superiore, che e’ sicuramente più piccolo
dell’entropia della trasformazione reversibile.

Teorema dell’Entropia
---------------------

Si assume che ci si trovi in un sistema isolato (ad esempio,
l’universo), dunque non vi e’ scambio di materia ed energia. Allora, per
quanto visto precedentemente
:math:`\Delta S_{A\rightarrow B}\ge \int_A^B \frac{dQ}{T}`, vale:

.. math:: \Delta S_{A\rightarrow B}\ge 0

Dunque, in un sistema isolato, l’entropia non può diminuire. Nel sistema
isolato per eccellenza, l’universo, vale:

.. math:: \frac{dS_{universo}}{dt}\ge0

Processi Irreversibili
----------------------

-  espansione libera di un gas: trasformazione isoterma non reversibile,
   :math:`W=0,\ Q=0,\ \Delta U=0, \Delta S_u=nRln[\frac{V_f}{V_i}]`

   -  Possiamo connettere questa trasformazione irreversibile con una
      reversibile :math:`R`, allora vale
      :math:`W_R=nRTln[\frac{V_f}{V_i}],\ Q_R=W_R`
   -  Dunque :math:`W_R - W = T\Delta S_u`

-  passaggio di calore da una sorgente calda ad una sorgente fredda

   -  :math:`W=0,\ \Delta S_u = -\frac{Q}{T_2} + \frac{Q}{T_1}`
   -  Usando una trasformazione reversibile invece:
      :math:`W_R = \eta _R Q_R = Q(1-\frac{T_1}{T_2})`
   -  Allora :math:`W_R-W=T_1\Delta S_u`

-  Una macchina irreversibile che lavora tra due sorgenti :math:`Q_1` e
   :math:`Q_2` con :math:`T_1 < T_2` e producendo :math:`W>0` lavoro
   prendendo da :math:`Q_2` e cedendo a :math:`Q_1` (classica macchina
   termica).

   -  Per il teorema di Carnot: :math:`W_R > W`
   -  Allora
      :math:`W_R-W=Q_2(1-\frac{T_1}{T_2})-(Q_1+Q_2)= T_1(-\frac{Q_1}{T_1} - \frac{Q_2}{T_2})= T_1\Delta S_u`

Notiamo che:

.. math:: W_R - W = T_1\Delta S_u

Osservando che :math:`W_R - W` e’ energia, e’ come se vi fosse una certa
energia che viene “sprecata” dalla trasformazione irreversibile.
Chiamiamo questa **energia inutilizzata**:

.. math:: E_{in} = T_0 \Delta S_u

Si potrebbe dire che l’universo e’ un grande spreco di energia.

Diagrammi T S
-------------

E’ comodo rappresentare lo stato termodinamico di un sistema con il
grafico temperatura-entropia. Il cambiamento di entropia disegnerà una
curva, dove l’area sottesa rappresenta la quantità di calore scambiata.

Definizione statistica di entropia
----------------------------------

Supponiamo di avere un sistema termodinamico composto da 6 componenti.
Assumiamo che ogni componente abbia due stati energetici :math:`S_1` e
:math:`S_2`. Definisco come variabile di stato :math:`S` il numero di
componenti con stato :math:`S_2`. Contiamo il numero di combinazioni
:math:`N` di ogni valore di :math:`S`, vale:

::

   S N
   0 1
   1 6
   2 15
   3 30
   4 15
   5 6
   6 1

La definizione statistica dell’entropia vale:

.. math:: S=^{def}K_b ln(N)

-  :math:`N`: numero di stati del macrostato che stiamo considerando

L’entropia e’ dunque la quantificazione di raggiungere uno stato con
maggiore probabilità. Infatti:

.. math:: \Delta S_u \ge 0

.. math:: K_B \ln [N_f] - K_b \ln[N_i] \ge 0

.. math:: K_B \ln[\frac{N_f}{N_i}]\ge 0

.. math:: \frac{N_f}{N_i}\ge1

.. math:: N_f \ge N_i
