Cinematica
==========

La cinematica e’ quella branca della meccanica che studia il moto dei
corpi ricorrendo esclusivamente alle nozioni di spazio e di tempo,
indipendentemente dalle cause (forze) del moto stesso di cui si occupa
invece la dinamica.

Vettori
-------

Un vettore e’ caratterizzato da:

-  verso (“punta”)
-  direzione (retta)
-  lunghezza (o modulo)

Operazioni tra vettori:

1. **Somma**: :math:`\vec{c} = \vec{a} + \vec{b}` e’ uguale alla somma
   degli elementi individuali

   -  graficamente questo so può rappresentare con il metodo del
      parallelogramma o il metodo del punta-coda

2. **Prodotto**: :math:`\vec{w}=c\vec{v}` e’ uguale al prodotto di tutti
   gli elementi di v

   -  :math:`|v^2|=\sum_{i=0}^{N} v_i^2`

3. **Sottrazione**:
   :math:`\vec{d}=\vec{a}-\vec{b} = \vec{a} + -1 * \vec{b}`
4. **Prodotto scalare**: :math:`s = \vec{a} * \vec{b}`

   -  :math:`\vec{a} * \vec{b} = cos(\theta) |\vec{a}| |\vec{b}|`

Moto rettilineo uniforme
------------------------

La legge oraria del moto uniforme, ossia lo spazio in funzione del
tempo, ha accelerazione nulla ed e’ la seguente:

.. math::  \vec{X}(t) = \vec{X_0} + \vec{v}(t-t_0) 

Moto rettilineo uniformemente accelerato
----------------------------------------

Nel moto rettilineo uniformemente accelerato, l’accelerazione non e’
nulla, bensi’ costante. La funzione della velocità e dello spazio sono
le seguenti:

.. math::  (1)\ \vec v(t) = \vec{v_i} + a\Delta t

.. math::  (2)\ \vec{X}(t) = \vec{X_i} + \vec{v_i}\Delta t + \frac{1}{2}a\Delta t^2 

Equazione della velocità
~~~~~~~~~~~~~~~~~~~~~~~~

Sappiamo che, per definizione:

.. math::  \vec{a} = \lim_{\Delta t \to 0} \frac{\Delta \vec{v}}{\Delta t} = \frac{d\vec{v}}{dt}

.. math::  \vec{a}\ dt = d\vec{v} 

Integriamo ora a destra e a sinistra:

.. math::  \int_{t_i}^{t_f} a\ dt = \int_{t_i}^{t_f} d\vec{v} 

Per la proprietà fondamentale degli integrali, l’integrale di :math:`dt`
è proprio :math:`\Delta t`. Lo stesso discorso vale per delta v:

.. math::  \vec{a} \Delta t = \Delta \vec{v} 

Dunque

.. math::  \vec{v_f} = \vec{v_i} + a\Delta t 

Equazione dello spazio
~~~~~~~~~~~~~~~~~~~~~~

Per il moto rettilineo uniforme, vale:

.. math::  \vec{X}(t) = \vec{X_0} + \vec{v}\Delta t

.. math::  \vec{X}(t) = \vec{X_0} + \vec{v} \int_{0}^{t_f} dt 

.. math::  \vec{X}(t) = \vec{X_0} + \int_{0}^{t_f}\vec{v}dt 

Sostituisco :math:`v` con quanto risultato precedentemente:

.. math::  \vec{X}(t) = \vec{X_0} + \int_{0}^{t_f} (\vec{v_i} +a \Delta t) dt 

.. math::  \vec{X}(t) = \vec{X_0} + \int_{0}^{t_f}\vec{v_i} dt + \int_{0}^{t_f} a\Delta t dt 

.. math::  \vec{X}(t) = \vec{X_0} + \vec{v_i}\Delta t + \frac{1}{2}a\Delta t^2 

Alternativamente, si puo’ vedere lo spazio come la somma di tanti
piccoli spazi :math:`S=\int dS`, dove ogni differenza di spazio e’ data
da :math:`dS = v_f dt` e dalla definizione di accelerazione
:math:`v_f = a\Delta t + v_o`, dunque
:math:`S = \int (a \Delta t + v_o) dt = S_o + v_o \Delta t + \frac{1}{2}a\Delta t^2`

Moto Parabolico
---------------

Osserviamo che il moto parabolico può essere visto come l’unione di due
moti rettilinei:

-  sull’asse :math:`x`, un moto rettilineo uniforme
-  sull’asse :math:`y`, un moto rettilineo uniformemente accelerato

.. math:: x=v_{0x}t

.. math:: y=v_{oy}t -\frac{1}{2}gt^2

Allora:

.. math:: y = -\frac{g}{2v_{ox}^2}x^2 + \frac{v_{0y}}{v_0x}x+0

Infatti l’equazione rappresenta proprio il moto di una parabola.

.. math:: y = ax^2 + bx + c

-  :math:`a` e’ sempre minore di 0
-  :math:`b = tan(\alpha)`
-  :math:`x_{max}` si ottiene ponendo la derivata dello spazio a 0
-  la gittata si ottiene ponendo :math:`y` a 0

Un’altra definizione di parabola e’ come il luogo geometrico dei punti
equidistanti da un punto fisso, detto *fuoco* e da una retta, detta
*direttrice*.

Moto armonico
-------------

La funzione oraria del moto armonico e’ sa seguente:

.. math::  X(t) = A sin(\omega t + \phi) 

Dove chiamiamo:

-  :math:`A`: ampiezza di oscillazione
-  :math:`w`: pulsazione
-  :math:`\phi`: fase

La :math:`\phi` rappresenta la traslazione dallo 0 sull’asse del tempo.
Osservando l’analisi dimensionale, vale che :math:`A` e’ una lunghezza e
:math:`wt` e’ una quantità non dimensionale. Di conseguenza omega delve
essere :math:`|\frac{1}{t}|` scritto anche :math:`T^{-1}`. Nella
prossima sezione mostreremo che vale :math:`\omega T = 2 \pi` dunque
omega si può misurare anche in :math:`\frac{rad}{s}`.

Periodo del moto armonico
~~~~~~~~~~~~~~~~~~~~~~~~~

Una funzione f(x) si dice periodica con periodo T se

.. math::  f(x+T) = f(x)\ \forall x \in D_f 

Ci chiediamo ora per quale :math:`T` vale la seguente espressione:

.. math::  sin(\omega t + \phi) =?\ sin(\omega (T+t) +\phi)

Assumiamo la fase nulla. Deve valere che

.. math::  sin(\omega (T+t)) = sin(\omega t + 2 \pi) 

Questo si verifica se

.. math::  \omega (T+t) = \omega t +2\pi 

.. math::  \omega T = 2 \pi 

.. math::  T = \frac{2 \pi}{\omega} 

Velocità e accelerazione del moto armonico
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Possiamo derivare lo spazio per ottenere l’equazione della velocità:

.. math::  v(t) = \omega A cos(\omega T + \phi) 

E deriviamo ulteriormente per ottenere l’accelerazione:

.. math:: a(r)= -w^2 A cos(\omega T + \phi) 

Possiamo fare delle altre osservazioni, per esempio che il punto di
velocità massima e’ quando l’equazione dello spazio tocca lo zero,
questo perché quando il seno e’ 0, il suo coseno e’ 1. L’accelerazione
e’ specchiata rispetto all’asse x allo spazio.

Equazione differenziale del moto armonico
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Osserviamo che l’equazione del moto armonico vista in precedenza e’ la
soluzione dell’equazione differenziale:

.. math::  \theta (t)'' + \omega^2\theta (t)= 0 

Infatti questa e’ un’equazione differenziale lineare di secondo ordine,
e ha come soluzione:

.. math:: \theta (t) = Asin(\omega t)+Bcos(\omega t)

Questa osservazione ci e’ molto utile per trovare :math:`w` sia nel moto
del pendolo che nel moto della molla.

Moto circolare
--------------

Un caso di moto armonico e’ il moto circolare, dove entrambe le
direzioni :math:`x` ed :math:`y` seguono il moto armonico.

Coordinate polari
~~~~~~~~~~~~~~~~~

In un **moto circolare**, e’ utile identificare un punto nello spazio in
funzione del raggio :math:`\rho` e dell’angolo :math:`\phi`

.. math:: (x, y) \rightarrow (\rho, \phi)

Dati :math:`x` e :math:`y`:

.. math:: (\rho, \phi) = (\sqrt{x^2 + y^2},\ atan(\frac{y}{x}))

Dati :math:`\rho` e :math:`\phi`:

.. math:: (x, y) = (\rho\ cos(\phi), \rho \ sin(\phi))

per casa: calcolare velocità e accelerazione.

Accelerazione nel moto circolare
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

La velocità, per definizione, e’ sempre **tangente alla traiettoria**,
infatti descrive la direzione dello spostamento nel prossimo istante.

.. math:: \frac{v_y}{v_x} = \frac{\frac{dy}{dt}}{\frac{dx}{dt}}=\frac{dy}{dx} = y'(x)

Sia :math:`\hat{u}_t` il versore della tangente, posso scrivere:

.. math:: \vec{v} = |\vec{v}| \hat{u}_t

Allo stesso modo l’accelerazione:

.. math:: \vec{a} = \frac{d\vec{v}}{dt} = \frac{d}{dt}(|\vec{v}|\hat{u}_t)=\frac{d|\vec{v}|}{dt}\hat{u}_t + |\vec{v}|\frac{d\vec{u}_t}{dt}

Vale:

.. math:: \frac{d\hat{u}_t}{dt} = \frac{ \hat{u}_t' - \hat{u}_t}{dt}=\frac{d\phi}{dt}\hat{u}_{normale}

infatti, la differenza infinitesima tra le tangenti di due velocità
vicine nel tempo, sara’ il vettore perpendicolare alla velocità (per la
regola dei parallelogrammi) anche detto vettore **normale**. E’ molto
semplice una dimostrazione grafica: osserviamo che lo spazio tra due
angoli :math:`\phi` molto vicini nel tempo può essere **approssimato**
ad un arco di circonferenza di raggio :math:`r` (anche se il percorso
più in grande e’ un circuito di formula 1), **usando un sistema di
riferimento che meglio approssima la circonferenza**.

Usando ora la formula per calcolare l’arco di circonferenza (che viene
approssimato qua):

.. math:: r\ d\phi=dS \rightarrow \frac{d\phi}{dS}=\frac{1}{r}

Vale:

.. math:: \frac{d\phi}{dt} = \frac{d\phi}{dS} \frac{dS}{dt} = \frac{v}{r}

Riportando questo all’equazione dell’accelerazione:

.. math:: \vec{a}=\frac{dv}{dt}\hat{u}_t + \frac{v^2}{r}\hat{u}_{normale}

Dunque abbiamo 3 vettori:

-  **accelerazione tangenziale** :math:`\hat{v}_t`
-  **accelerazione normale** con verso :math:`\hat{u}_{normale}`
-  il raggio di curvatura :math:`r`

Moto Circolare Uniforme
~~~~~~~~~~~~~~~~~~~~~~~

Un oggetto si muove lungo una circonferenza con velocità angolare
:math:`\omega`.

Con velocità costante, l’accelerazione normale dalla formula precedente
diventa:

.. math:: \hat{a}=\frac{v^2}{R}\hat{u}_n

Con accelerazione normale e velocità costante, anche il raggio e’
costante. Chiamiamo l’accelerazione normale come **accelerazione
centripeta**. Definiamo la **velocità angolare** come:

.. math:: \omega =^{def} \frac{d\phi}{dt} = \frac{dS}{Rdt} = \frac{v}{R}

Da notare che questa definizione vale solo per il moto circolare
uniforme.

Velocità e Accelerazione
^^^^^^^^^^^^^^^^^^^^^^^^

Sia :math:`P` un punto nella circonferenza di raggio :math:`R`.
Ricordando che il moto circolare e’ la composizione di due moti
armonici, vale a dire che possiamo scomporre il moto nelle sue
componenti :math:`X` e :math:`Y`:

.. math::  X_p = Rcos(\alpha) 

.. math::  Y_p = Rsin(\alpha) 

Inoltre, dato che l’angolo e’ dato da:

.. math::  \alpha = \omega t 

Vale:

.. math::  X_p = Rcos(\omega t) 

.. math::  Y_p = Rsin(\omega p) 

Deriviamo ora lo spazio, trovando la velocità:

.. math::  v_{xp} = -\omega Rsin(\omega t) 

.. math::  v_{yp} = \omega Rcos(\omega t) 

Derivando ancora troviamo l’accelerazione:

.. math::  a_{xp} = -\omega ^2 Rcos(\omega t) 

.. math::  a_{yp} = -\omega ^2Rsin(\omega t) 

Osserviamo che possiamo sostituire :math:`R\ cos(wt)` con :math:`X`,
allo stesso modo :math:`Y`:

.. math::  a_{xp} = -\omega ^2X_p 

.. math::  a_{yp} = -\omega ^2Y_p 

Sommando ora le componenti:

.. math::  |\vec{a_p}| = \sqrt{a_{xp}^2 + a_{yp}^2} 

.. math::  |\vec{a_p}| = \sqrt{\omega ^4 X_p^2 + \omega ^4 Y_p^2} 

.. math::  \vec{a_p} = \omega ^2 \sqrt{X_p^2 + Y_p^2}

Concludiamo che:

.. math::  a = \omega ^ 2R 

Questa accelerazione rappresenta l’accelerazione centripeta vista in
precedenza, infatti le due equazioni sono equivalenti:

.. math:: a=\frac{v^2}{R}=\frac{(\frac{C}{T})^2}{R}=\frac{(\frac{2\pi R}{T})^2}{R}=\frac{4\pi^2 R}{T^2}=\omega^2 R

Accelerazione centrifuga
~~~~~~~~~~~~~~~~~~~~~~~~

Quanto discusso sull’accelerazione centripeta vale nei sistemi di
riferimento inerziali, tuttavia se ci posizioniamo nel sistema di
riferimento centrato nell’oggetto in movimento, osserviamo che l’oggetto
vedrà il centro della circonferenza ruotare intorno a se. Lo stesso
oggetto non verrà spinto verso la direzione dell’accelerazione
centripeta perché dalla sua prospettiva e’ il mondo esterno a muoversi,
ma sentirà una forza apparente, uguale ma opposta alla forza centripeta
cosi’ da bilanciare le forze. Chiamiamo questa **accelerazione
centrifuga**.

Definizioni importanti
----------------------

Definiamo:

-  velocità tangenziale: :math:`v = \frac{C}{T} = \frac{2\pi R}{T}`
-  velocità angolare istantanea:
   :math:`\omega = \frac{2\pi}{T}\ (\frac{rad}{s})`
-  :math:`a_c = \frac{\Delta \vec{v}}{\Delta t}`

Ne deriviamo che:

-  :math:`v = \omega R`
-  :math:`a_{centripeta} = \omega ^ 2R = \frac{v^2}{R}`
-  :math:`\vec{F}_c = m\vec{a}_c`
-  L’accelerazione centripeta è sempre rivolta verso il centro.
