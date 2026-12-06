Lavoro ed Energia
=================

Lavoro di una forza
-------------------

Definizione
~~~~~~~~~~~

Definiamo il lavoro come di una forza :math:`F` di un oggetto che si
muove sulla curva :math:`\gamma`:

.. math:: W_{F, \gamma} =^{def} \int_{\gamma} \vec{F}\cdot d\vec{l} \cdot = \int_{\gamma} |\vec{F}|\cdot |d\vec{l}|\cdot cos(\theta)

-  :math:`d\vec{l}` e’ un piccolo spostamento sulla curva
-  Il lavoro rappresenta quanto una forza contribuisce allo spostamento.
   Per questa ragione proiettiamo il vettore della forza su quello dello
   spostamento tramite il coseno.

Parametrizzando nel tempo, con :math:`\gamma (t)` funzione dello spazio
in funzione del tempo:

.. math:: W(t) = \int_{t_A}^{t_B} F(\gamma (t)) * \gamma(t)' dt 

-  :math:`F` e’ una funzione da :math:`R^3` a :math:`R^3` (campo
   vettoriale)
-  vale che :math:`\gamma (t)'dt` e’ :math:`ds`, ossia il vettore della
   curva :math:`\gamma` nell’intervallo :math:`dt`. Infatti
   :math:`ds = \frac{ds}{dt}dt = s(t)'ds`.
-  :math:`*` e’ il prodotto scalare

Tipi di lavoro
~~~~~~~~~~~~~~

Distinguiamo tre tipi di lavori:

-  **lavoro Motore**: :math:`dW > 0`
-  **lavoro resistente**: :math:`dW < 0`
-  **lavoro nullo**: :math:`dW = 0`

   -  Per esempio, la forza centripeta è sempre ortogonale allo
      spostamento, dunque non contribuisce mai lo spostamento perciò il
      suo lavoro e’ nullo.

Analisi dimensionale
~~~~~~~~~~~~~~~~~~~~

Dimensionalmente abbiamo che:

.. math::  [dW] = [Fdr] = [M\frac{L}{T^2}L] = [M(\frac{L}{T})^2] 

-  nel sistema internazionale usiamo il joule per descrivere il lavoro:
   :math:`1\ J = 1Nm = 1 Kg m^2 / s^2`

Lavoro della forza peso
-----------------------

ll lavoro della forza peso è:

.. math::  W_{A\rightarrow B} = mgh 

Dimostriamo ora quanto sopra. Osservo che il lavoro totale è la somma do
tutti i lavori nei vari momenti; con infiniti momenti sempre più piccoli
posso utilizzare l’integrale.

.. math::  W_{A->B} = \int_A^B dW 

- A e B sono due punti. :math:`dW` e’ il lavoro in un microspostamento

Si prenda come classico esempio una persona che va sul Bondone,
concentrandoci sul :math:`dW` dato dalla forza peso:

.. math::  dW = \vec{P} \cdot d\vec{r} = |\vec{P}| \cdot |d\vec{r}|\cdot \cos(\theta)

Osservo che :math:`|dr|cos(\theta)` è la proiezione di :math:`dr` su
:math:`P`, che è la forza peso. Dato che la forza peso e’ sempre
verticale, l’unica componente dello spostamento che contribuisce al
lavoro e’ la componente verticale. La somma ti tutti gli spostamenti
verticali è lo spostamento verticale totale :math:`h`:

.. math::  W_{A->B} = \int_{A}^{B}\vec{P} \cdot d\vec{r} = \int_{A}^{B}mg \cdot  dh = mgh 

Teorema dell’energia cinetica o delle forze vive
------------------------------------------------

Definiamo l’energia cinetica :math:`E_k` come:

.. math::  E_K =^{def} \frac{1}{2}mv^2 

Vale:

.. math::  dW^{TOT} = dE_K

.. math::  W_{i\to f}^{TOT} = E_{Kf} - E_{ki} 

-  Il lavoro totale è dato dalla risultante di tutte le forze.

Dimostriamo ora quanto detto sopra. Sia nota la seconda legge della
dinamica, che può essere riscritta come:

.. math::  F=m\frac{d\vec{v}}{dt} 

Moltiplico a destra e a sinistra per il prodotto scalare dello
spostamento otteniamo:

.. math::  F \cdot d\vec{s} = m \frac{d\vec{v}}{dt}\cdot d\vec{s}

Sposto il :math:`dt` (non ditelo ai matematici che si arrabbiano):

.. math::  dW = m d\vec{v}\cdot \frac{d\vec{s}}{dt} 

La derivata dello spazio è la velocità, dunque:

.. math::  dW = m\vec{v}\cdot d\vec{v} 

Espandiamo il prodotto scalare abbiamo:

.. math::  m \vec{v} \cdot d \vec{v} = m(\vec{v_x}d\vec{v_x} + \vec{v_y}d\vec{v_y} + ...) 

Osservo che:

.. math::  \int xdx = \int dy\ ,\ con\ y=\frac{x^2}{2} \longrightarrow \int d[\frac{x^2}{2}]

.. math::  \vec{v_x}d\vec{v_x} = d[\frac{\vec{v_x}^2}{2}] 

Dunque

.. math::  dW = m(d[\frac{\vec{v_x^2}}{2}] + d[\frac{\vec{v_y^2}}{2}] + ...) = md[\frac{\vec{v^2}}{2}] 

.. math::  dW = d[\frac{1}{2}mv^2] 

Vale:

.. math:: W_{F, i\rightarrow f}\vec{F} d\vec{s} = \int_i^f dW = \int_i^f \frac{1}{2} m d[v^2]

Dunque:

.. math:: W_{F, i\rightarrow f} = \frac{1}{2}mv_f^2 - \frac{1}{2}mv_i^2

Definiamo:

.. math::  E_K =^{def} \ \frac{1}{2}mv^2 

Allora:

.. math:: W_{F, i\rightarrow f} = \Delta E_k

Forze conservative e non conservative
-------------------------------------

Una forza è conservativa se vale almeno una delle seguenti proposizioni:

1. Qualunque sia il percorso, vale:

   .. math::  W_{F, A\rightarrow A}^{Forze\ Cons.}= 0 

   Anche scritto come:

   .. math:: \oint \vec{F} d\vec{s} = 0
2. Il lavoro della forza non di pende dal percorso, ma solo da i suoi
   estremi.
3. Esiste una primitiva U detta **energia potenziale** tale che

   .. math::  W_{A\rightarrow B}^{F.C.} = -[U(\vec{x_B}) - U(\vec{x_A})] = - \Delta U_{A\rightarrow B}  

Dimostriamo ora :math:`(1) \rightarrow (2), (3)`. Assumiamo vera
:math:`(1)`, dunque vale:

.. math::  W_{A\rightarrow A}[\vec{F}] = \int_{A}^{A}\vec{F}\cdot d\vec{s} = 0 

Prendiamo ora un percorso chiuso, e due punti A e B in questo percorso.
Vale:

.. math::  \int_{A}^{A}\vec{F}\cdot d\vec{s} = \int_{A}^{B}\vec{F}\cdot \vec d{s} + \int_{B}^{A}\vec{F}\cdot d\vec{s} =^{hp} 0 

Allora:

.. math::  \int_{A}^{B}\vec{F}\cdot \vec d{s} = - \int_{B}^{A}\vec{F}\cdot d\vec{s} 

Osserviamo che, i due percorsi :math:`A\rightarrow B` e
:math:`B\rightarrow A` hanno lo stesso lavoro in valore assoluto:
l’integrale nella curva è lo stesso, nonostante la scelta di andare
verso destra o verso sinistra. Il lavoro totale che è dato dalla somma
dei due sarà quindi indipendente dal percorso scelto :math:`(2)`
Dimostriamo ora :math:`(3)` assumendo :math:`(1)` e :math:`(2)`. Si
sappia che l’integrale è una funzione lineare, dunque per definizione è
un polinomio generato trasformando le variabili della funzione. Andiamo
ad analizzare le due trasformazioni possibili:

.. math::  \int_{A}^{B}\vec{F}\cdot d\vec{s} = f(A, B) = c_AA+c_bB 

.. math::  \int_{A}^{B}\vec{F}\cdot d\vec{s} = f(A, B) = c_AA-c_bB 

Osserviamo che il lavoro necessario per andare da :math:`A` a :math:`B`
è diverso dal lavoro necessario per andare da :math:`B` ad :math:`A`,
dunque, se prendessimo il primo polinomio, verrebbe:

.. math::  \int_{A}^{B}\vec{F}\cdot d\vec{s} = f(A, B) = c_AA+c_bB 

.. math::  \int_{B}^{A}\vec{F}\cdot d\vec{s} = f(B, A) = c_bB+c_AA 

Osserviamo che:

.. math::  c_AA+c_BB = c_BB+c_AA 

Ma questo andrebbe contro quello che è stato detto in precedenza.
Prendendo, invece, in considerazione il secondo caso, vale:

.. math::  \int_{A}^{B}\vec{F}\cdot d\vec{s} = f(A, B) = c_AA-c_bB 

.. math::  \int_{B}^{A}\vec{F}\cdot d\vec{s} = f(B, A) = c_bB-c_AA 

.. math::  c_AA-c_BB \ne c_BB-c_AA 

Dunque il lavoro può essere scritto nella seguente forma, con le dovute
sostituzioni di variabili:

.. math::  W_{A->B} = c_AA-b_BB = -[ U(B) - U(A) ] 

Banalmente si può dimostrare che vale anche :math:`(2) \rightarrow (1)`,
:math:`(3) \rightarrow (2)` etc.

Mostriamo ora una considerazione interessante. Dalla :math:`(3)` vale:

.. math::  -W_{A->B}^{Forze\ Cons.} = U(B) - U(A) = \Delta U_{A->B} 

.. math::   U(B) = U(A) + \Delta U_{A->B} 

Notiamo che l’energia potenziale in un punto dipende (è in funzione di)
un punto di riferimento A. Si prenda un punto di riferimento :math:`O`:

.. math::  \Delta U_{O->A} = U(A)-U(O) 

.. math::  \Delta U_{O->B} = U(B)-U(O) 

.. math::  \Delta U_{O->B} - \Delta U_{O->A}= U(B) - U(O) - U(A) + U(O) = U(B) - U(A) 

La :math:`\Delta U` non dipende dal punto di riferimento.

Caso peso
~~~~~~~~~

Si consideri un oggetto con massa m che viene lanciato dalla base di un
piano inclinato: l’oggetto salirà, si fermerà, e poi tornerà indietro.
Il lavoro della forza peso è nullo, è infatti uguale al lavoro per
salire più il lavoro per scendere. Se sviluppiamo i calcoli:

.. math::  W = \int P_{//}\cdot d\vec{s} = \int_{salita} P_{//} \cdot d\vec{s} + \int_{discesa}P_{//}\cdot d\vec{s} = 

.. math::  = P_{//}(\int_{s}d\vec{s}cos(\theta_1)+\int_{d}d\vec{s}cos(\theta_2)) = P_{//} (L-L) = 0

Vale la :math:`(1)`, dunque questa è una forza conservativa.

Caso attrito
~~~~~~~~~~~~

Si consideri poi il lavoro della forza di attrito:

.. math::  W = \int P_{//}\cdot d\vec{s} = \int_{salita} P_{//}\cdot d\vec{s} + \int_{discesa}P_{//}\cdot d\vec{s} = 

.. math::   = P_{//}(\int_{s}d\vec{s}\cos(\theta)+\int_{d}d\vec{s}\cos(\theta)) = P_{//} (L+L) 

La :math:`(1)` non vale. Non è una forza conservativa.

Caso molla
~~~~~~~~~~

Calcoliamo il lavoro della forza elastica:

.. math:: W_{el}^{A\rightarrow B} = \int_{A}^{B}\vec{F_{el}}\cdot d\vec{s} = \int_{A}^{B}-K\vec{x}\cdot d\vec{x} = \int_{A}^{B} -Kxdx = -\frac{1}{2}K(x_B^2 -x_A^2)

.. math:: W_{el} = -\frac{1}{2}K\Delta x^2

La (1) vale. Dunque questa è un’altra forza conservativa.

Teorema di conservazione dell’energia meccanica
-----------------------------------------------

Sia noto:

.. math:: (1)\ W_{i->f}^{tot} = \Delta E_{k_{i->f}} = E_{k_f} - E_{k_i}  

.. math::  (2)\ W_{i\rightarrow f}^{F.C.} = -\Delta U_{i\rightarrow f} = -(U_f - U_i) 

-  :math:`(1)` dal teorema delle forze vive
-  :math:`(2)` dalla definizione di forze conservative

Inoltre vale che il lavoro totale in un sistema e’ la somma del lavoro
delle forze conservative e il lavoro delle forze non conservative:

.. math::  W_{i->f}^{Tot} = W_{i\rightarrow f}^{F.N.C.} + W_{i \rightarrow f}^{F.C.} 

.. math::  W_{i\rightarrow f}^{F.N.C.} = W_{i->f}^{Tot} - W_{i \rightarrow f}^{F.C.} = E_{k_f}-E_{k_i} + (U_f - U_i) = \Delta E_k + \Delta U

Definiamo l’energia meccanica come:

.. math::  E =^{def} U + E_k

Concludiamo:

.. math::  W_{i\rightarrow f}^{F.N.C.} = E_f - E_i

-  Nel caso di assenza di forze non conservative, **l’energia meccanica
   si conserva**:

.. math::  E_f = E_i 

.. math::  \Delta E_k = -\Delta U 

Potenza
-------

Definiamo potenza (media) come:

.. math:: P=\frac{W}{\Delta t}

Allora:

.. math:: P_{istantanea}=\frac{dW}{dt} [\frac{J}{S}] = \frac{\vec{F}*d\vec{s}}{dt} = \vec{F}*\vec{v} 

Misuriamo la potenza in **Watt** dove 1 Watt e’ 1 Joule in 1 secondo. A
volte viene usata anche la caloria, che vale :math:`1 cal = 4,18 J`.

Urti
----

Urto elastico
~~~~~~~~~~~~~

Nell’urto elastico vale la conservazione dell’energia cinetica:

.. math:: E_{k,i} = E_{k, f}

.. math::  m_1 \vec{v}_{1, i}^2 + m_2\vec{v}_{2, i}^2 = m_1 \vec{v}_{1, f}^2 + m_2\vec{v}_{2, f}^2 

Assumiamo di avere due masse in posizione :math:`x_1` e :math:`x_2` con
velocità e prendiamo come sistema di riferimento il centro di massa.

-  :math:`x_{CM}=\frac{m_1x_{1i}+m_2x_{2i}}{m_1+m_2}`
-  :math:`x_{1i}'=x_{1i}-x_{CM}=\frac{m_2(x_{1i}-x_{2i})}{m_1+m_2}`
-  :math:`x_{2i}'=x_{2i}-x_{CM}=...`

allo stesso modo vale per le velocità. Allora:

.. math:: p_i' = m_1v_{1i}' + m_2v_{2i}' = \frac{m_1m_2}{m_1+m_2}(v_1-v_2) + \frac{m_1m_2}{m_1+m_2}(v_2-v_1) = 0

vale che la quantità di moto nel centro di massa e’ nulla. Per quanto
riguarda l’energia cinetica:

.. math:: E_{k,i}' = \frac{1}{2}m_iv_{1i}'^2 + \frac{1}{2}m_2v_{2i}'^2 = ... = \frac{1}{2}\frac{m_1m_2}{m_1+m_2}(v_1-v_2)^2

Urto Anelastico
~~~~~~~~~~~~~~~

L’energia cinetica non si conserva.

.. math:: E_{k,i} \ne E_{k, f}

Vale sempre la conservazione della quantità di moto:

.. math::  \vec{p}_{1, i} + \vec{p}_{2,i} = \vec{p}_{1, f} + \vec{p}_{2, f} 

Solo per gli urti **completamente anelastici**, vale inoltre che i due
corpi rimangono attaccati:

.. math::  m_1\vec{v}_i + m_2\vec{v}_2 = (m_1 + m_2)\vec{v}_f 

Se impostiamo il sistema di riferimento nel punto del centro di massa,
allora la sua velocità è zero e anche la sua quantità di moto è 0.
Analizzando la situazione iniziale, vale:

.. math::  E_{k,i} = E_{k1,i} + E_{k2,i} = \frac{1}{2}m_1\vec{v}_{1,i}^2 + \frac{1}{2}m_2\vec{v}_{2,i}^2

Utilizzando un sistema di riferimento centrato sul centro di massa:

.. math::  v_{1,i} = \vec{v}_{cm} + \vec{v}_{1, sismema\ cm} 

.. math::  \frac{1}{2}m_1(\vec{v}_{cm} + \vec{v}_{1, i\ sistema\ cm})^2 + \frac{1}{2}m_2(\vec{v}_{cm} + \vec{v}_{2, i\ sistema\ cm})^2 

.. math:: = \frac{1}{2}(m_1+m_2)\vec{v}_{cm}^2 + E_{k,i}' 

Invece la situazione finale vale:

.. math::  E_{k,f} = \frac{1}{2}m_3\vec{v}_{3, f}^2 = \frac{1}{2}(m_1 + m_2)\vec{v}_{cm}^2 

Da notare che la velocità nel centro di massa iniziale è uguale a quella
finale per la conservazione della quantità di moto. Dunque:

.. math::  E_{k,i} > E_{k,f} 
