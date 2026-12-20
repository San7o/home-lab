Process Algebra
===============

Regular Expressions
-------------------

We begin our discussion with regular expressions. Let’s start with some
definitions.

In formal languages, we call a *terminal* any symbol that are allowed in
a language, such as the alphabet and numbers. Any other symbol is called
a *non-terminal*. A *production* is a rewrite rule that replaces some
symbols with other symbols. A prduction is represented in the form
:math:`\delta \rightarrow \beta`, where:

-  :math:`\delta` contains at least a non-terminal
-  :math:`\delta` is called the *driver* of the production
-  :math:`\beta` is called the *body* of the production

We define the *grammar* :math:`G` as the tuple :math:`G = (V, T, S, P)`
where:

-  :math:`V` is the vocabulary of terminals and non terminals
-  :math:`T` is the set of terminals
-  :math:`S` is the start symbol (:math:`V \backslash T`)
-  :math:`P` is a set of productions

The set of terminals (often called “strings”) that a grammar generates
is called a *language*, and we write :math:`[|G|]` as the language
denoted by the grammar :math:`G`.

According to the standard interpretation, a regular expression is
defined as the grammar with the following *production rules* (separated
by a “:math:`|`”):

.. math:: e\ ::=\ 0\ |\ 1\ |\ a\ |\ e\ +\ e\ |\ e\ \cdot \ e\ |\ e*

.. math:: e \rightarrow ^{[| - |]} [| e |] \subseteq (Alf)^*

Where:

-  :math:`+` is the “or” operator, :math:`\cdot` is the concatenation
   operator, and :math:`*` is the kleene star, as defined later
-  :math:`a \in (Alf)`, where :math:`Alf` is the alphabet
-  e is a non terminal
-  :math:`[|  0 |] = \emptyset`
-  :math:`[| 1|] = \{\lambda \}`, meaning termination. Note that
   :math:`\emptyset \neq \{ \lambda \}`
-  :math:`[| a |] = \{ a\}\ \forall a \in Alf`

We define the following algebraic operations on regular expressions:

-  *union*: :math:`[| e_1 + e_2 |] = [| e_1 |] \cup [| e_2|]`
-  *concatenation*:
   :math:`[| e_1 \cdot e_2 |] = [| e_1 |] \cdot [| e_2|]`, meaning
   :math:`A \cdot B = \{ u \cdot w \ |\ u \in A, w \in B \}`
-  *kleene star*: :math:`[| e* |] = ([| e |])^*`, where, given the
   axiom: :math:`e^* = 1 + e \cdot e^*`, then
   :math:`L^i = L \cdot L \cdot ... \cdot L`, so
   :math:`L^* = \bigcup_{i\ge 0} L^i`

Examples of regular expressions: `a(b+c)`, `a*(ba*)*`, `(a+b)*`

Example languages:

-  :math:`[|a^*|] = \{ \lambda, a, a, aa, aaa, ... \}`
-  :math:`[|(a+b)^*|] = \{ \lambda, a, b, ab, ba, aa, bb, ... \}`

Trace equivalence
~~~~~~~~~~~~~~~~~

Two regular expressions are said to be *trace equivalent* if:

.. math:: e_1 =_{tr} e_2 \iff [| e_1 |] = [| e_2 |]

For example, consider the regular expressions :math:`e_1` and
:math:`e_2`:

.. math:: e_1 = a \cdot (b + c)

.. math:: e_2 = a \cdot b + a \cdot c

If we compute the language that they generate, we see that it is the
same language, therefore they are trace equivalent:

.. math:: e_1: [| a \cdot (b | c) |] = [| a |] \cdot [| b + a |] = \{a\} \cdot \{b, c\} = \{ ab, ac \}

.. math:: e_2: [| ab + ac |] = [| ab |] \cup [| ac |] = [|a|] \cdot [|b|] \cup [|a|] \cdot [|c|]  = \{ ab, ac \}

However, if we create a graph of the states and transitions of the two
regexes, for example through Thompson construction, we see that they
look different:

.. figure:: ./images/mermaid1.png
   :alt: Diagram of e1
   :width: 75.0%

   Diagram of e1

.. figure:: ./images/mermaid2.png
   :alt: Diagram of e2
   :width: 75.0%

   Diagram of e2

While the two regular expressions may be equivalent with respect to the
strings generated (the standard interpretation of regexes), if
transitions represents changes in state of cuncurrent processes, then
the behaviour is not the same. Suppose we provide the stream of
terminals `a`, `b` to both :math:`e_1` and :math:`e_2`, how will the
two automas recognize this language? Let’s assume that State :math:`1`
and State :math:`2` in :math:`e_2` are different concurrent processes.
In :math:`e_2`, if state :math:`1` runs first during the transition on
:math:`a` then he can only accept :math:`b`, but if state 2 runs first,
then the automata only accepts :math:`b`. On :math:`e_1` any process can
accept both :math:`b` and :math:`c` after reading :math:`a`. Now some
notation is introduced to formalize this concurrent bahaviour. We write
the terminals that the external system provides to the machine with the
notation :math:`|| \bar{a} . \bar{b} . \bar{\omega}`, where
:math:`\omega` means a stop. To move from one state to the other is
known as a :math:`\tau` transition, and we use the symbol
:math:`\xrightarrow[\tau]{(a,\bar{a})}` to transition via the terminal
:math:`a`.

In :math:`e_2`, a :math:`\tau` transition on :math:`a` would be:

.. figure:: ./images/parallel1.png
   :alt: Tau transition on a
   :width: 85.0%

   Tau transition on a

We notice that:

1. In a parallel setting,
   :math:`a \cdot (b + c) \neq a \cdot b + a \cdot c`
2. This can lead to deadlock: the system cannot proceed if it reaches
   state 2 an it cannot accept :math:`b`. We can think of :math:`a` and
   :math:`b` as processes, such as printing a paper, or fetching
   something.

We can detect deadlocks my modeling the system, representing it with a
formula :math:`q` and checking for correctness.

Process Expressions
-------------------

Recall the production rules of a regular expression:

.. math:: e ::=\ 0\ |\ 1\ |\ a\ |\ e+e\ |\ e\cdot e\ |\ e^* 

In our new interpretation:

-  :math:`0` means *unsuccesfull termination*
-  :math:`1` means *successfull termination*
-  :math:`a` is a *process* that can perform an *action* and then
   succesfully terminates
-  :math:`e_1 + e_2` behaves like either :math:`e_1` or :math:`e_2` but
   never together. It denotes *non determinism*, adds parallelism.
-  :math:`e_1 \cdot e_2` represents *sequential composition*. It behaves
   like :math:`e_1`; as soon as :math:`e_1` reaches :math:`1`, then the
   system can pass the control to :math:`e_2`. If :math:`e_1` reaches
   :math:`0` (for example, a deadlock happens), then the system does not
   execute :math:`e_2`.
-  :math:`e^*` is *iterative*. It behaves like
   :math:`e^* = 1 + e \cdot e^*` and loops a non deterministic number of
   times.

Each regular expression represents a *process*. We use induction to
represent every combination of processes.

Operational semantics
~~~~~~~~~~~~~~~~~~~~~

.. math:: P \rightarrow^a Q

Where :math:`P,\ Q` are regular expressions of our application or
process. The arrow is called *transition relation*. This is read as: “P
becomes Q by performing an action a”.

For example, the following regular expression denotes the process of a
coffee machine:

.. math:: CM ::= (coin \cdot (tea + coffee))^*

.. figure:: ./images/coffee-machine.png
   :alt: Coffee machine process
   :width: 70.0%

   Coffee machine process

Consider the regular expression :math:`r_1 = (a+1)`. Intuitively, we say
that :math:`a` cannot “immediately” terminate because it needs to
execute its process, and, only afterwards, successful terminate. However
:math:`r_1` can immediately terminate because :math:`a` is composed
non-deterministically with :math:`1`. Consider
:math:`r_2 = (a+1) \cdot (1+b)`, this can terminate immediately. Indeed,
using the algebraic rule :math:`(X + Y) \cdot Z = X \cdot Z + Y \cdot Z`
and :math:`1 \cdot X = X`, we can derive

.. math:: (a+1) \cdot (1+b) = (a\cdot (1 + b)) + (1 \cdot (1 + b)) = a \cdot (1+b) + (1 + b)

which terminates immediately.

Inference rules
~~~~~~~~~~~~~~~

We write *inference rules* with the following syntax:

.. math:: \frac{premesies}{conclusions}

where we go from premesies to conclusions via inductive hypothesys. For
example, Given :math:`a\rightarrow^a 1` as an axiom, we can write:

*  :math:`a`: :math:`\frac{-}{a \rightarrow^a 1}`

We also use :math:`OK` to denote that the program terminates. The table
looks like this:

Operational Semantics Table
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 8 62 25 5
   :header-rows: 1

   * - R.E.
     - Transition
     - Condition
     - 

   * - 0
     - -
     - -
     - 

   * - 1
     - -
     - 1 OK
     - 

   * - a
     - :math:`a \rightarrow^a 1`
     - NONE
     - 

   * - :math:`e_1 + e_2`
     - :math:`\frac{e_1 \rightarrow^a e_1'}{(e_1 + e_2) \rightarrow^a e_1'}; \frac{e_2 \rightarrow^a e_2'}{(e_1 + e_2) \rightarrow^a e_2'}`
     - :math:`\frac{e_1\ \text{OK} \lor e_2\ \text{OK}}{(e_1 + e_2)\ \text{OK}}`
     - 

   * - :math:`e_1 \cdot e_2`
     - :math:`\frac{e_1 \rightarrow^a e_1'}{e_1 \cdot e_2 \rightarrow^a e_1' \cdot e_2}; \frac{e_1\ \text{OK} \land e_2 \rightarrow^a e_2'}{e_1 \cdot e_2 \rightarrow^a e_2'}`
     - :math:`\frac{e_1\ \text{OK} \land e_2\ \text{OK}}{(e_1 \cdot e_2)\ \text{OK}}`
     - 

   * - :math:`e^*`
     - :math:`\frac{e \rightarrow^a e'}{e^* \rightarrow^a e' \cdot e^*}`
     - :math:`e^*\ \text{OK}`
     -

Examples (note that :math:`1\cdot a = a`):

-  :math:`a^*`, :math:`\frac{a\rightarrow^a 1}{a^* \rightarrow a^*}`
-  :math:`a\cdot b + a\cdot c`, given :math:`a\rightarrow^a 1` then
   :math:`\frac{a\cdot b \rightarrow^a b}{a\cdot b + a\cdot c \rightarrow^a b}`,
   :math:`\frac{a\cdot c \rightarrow^a c}{a\cdot b + a\cdot c \rightarrow^a c}`
-  :math:`(a+b)^*`:

   -  given :math:`a\rightarrow^a 1` then
      :math:`\frac{(a+b)\rightarrow^a 1}{(a+b)^* \rightarrow^a (a+b)^*}`
   -  given :math:`b\rightarrow^a 1` then
      :math:`\frac{(a+b)\rightarrow^b 1}{(a+b)^* \rightarrow^b 1 \cdot (a+b)^*}`

-  :math:`a^* \cdot (b\cdot a^*)^*`:

   -  given :math:`a\rightarrow^a 1` then
      :math:`\frac{a^* \rightarrow^a a^*}{a^* \cdot (b\cdot a^*)^* \rightarrow^a a^* \cdot (b\cdot a^*)^*}`
   -  given :math:`a^*\ OK`, given :math:`b\rightarrow^b 1`, then
      :math:`b\cdot a^* \rightarrow^b a^*`, which implies
      :math:`(b\cdot a^*)^* \rightarrow^b a^* \cdot (b\cdot a^*)^*`, so
      :math:`a^* \cdot (b\cdot a^*)^* \rightarrow^b a^* \cdot (b\cdot a^*)^*`.

Isomorphic models
~~~~~~~~~~~~~~~~~

In the previous example, notice that the final regular expression in the
last example is exactly the same as the original one, in fact, we
checked all possible inputs (:math:`a` and :math:`b`). If the model (the
automata) generated by the regular expression is also the same, then
this is an example of *isomorphism*. We can say that two processes are
*euivalent* if they are isomorhpic. However, if the language is the same
but their model is not, then they are *trace equivalent* but not
isomorphic.

Simulation
~~~~~~~~~~

A binary relation :math:`\lesssim` on a set :math:`S` is called
*preorder* or *quasiorder* if it is reflexive and transitive; that is,
if it satisfies:

-  *reflexive*: :math:`s \lesssim s` for all :math:`s \in S`
-  *transitive*:
   :math:`s_1 \lesssim s_2 \land s_2 \lesssim s_3 \implies s_1 \lesssim s_3, \forall s \in X`

Given a preorder :math:`\lesssim` on :math:`S`, we define an
*equivalence relation* :math:`\sim` on :math:`S` by:

.. math:: s_1 \sim s_2\ if\ s_1 \lesssim s_2 \land s_2 \lesssim s_1

The resulting relation :math:`\sim` is reflexive since the preorder
:math:`\lesssim` is reflexive.

To check that two models are isomorphic, we can use what we call a
*simulation*. Intuitively, a system simulates another system if it can
match all of its moves. More formally, we say that :math:`S_1` is a
*simulation* of, or *simulated by*, :math:`S_2`, or equivalently
:math:`S_2` *simulates* :math:`S_1` if:

.. math:: S_1 \lesssim S_2\ \iff \forall a\in Act:

* :math:`S_1\rightarrow^a S_1'\ then\ S_2\rightarrow^a S_2'\ s.t.\ S_1' \lesssim S_2'`

For example, given :math:`S_1 = a\cdot 0` and :math:`S_2 = a \cdot b`,
we can say that :math:`S_1 \lesssim S_2` and
:math:`S_2 \not \lesssim S_1` because, for any transition that
:math:`S_1` can do, also :math:`S_2` can, but not the opposite. So
:math:`\lesssim` is a pre-order of :math:`\{x\}` whichis the set of
model transitions.

Two states :math:`S_1` and :math:`S_2` are said to be *similar*, written
:math:`S_1 \le \ge S_2`, if and only if :math:`S_1` can be simulated by
:math:`S_2` and :math:`S_2` can be simulated by :math:`S_1`:

.. math:: S_1 \le \ge S_2 \iff S_1 \lesssim S_2 \land S_2 \lesssim S_1

Similarity is thus the maximal symmetric subset of the simulation
preorder, which means it is reflexive, symmetric, and transitive; hence
an \_equivalence relation.

Examples:

.. figure:: ./images/simulation-equivalence.png
   :alt: Equivalence relation examples
   :width: 80.0%

   Equivalence relation examples

In general, trace equivalente is too “weak”, while simulation
equivalence is too “strong”. However, look at the following example:

.. figure:: ./images/simulation-equivalence-wrong.png
   :alt: Example 3 equivalence relation
   :width: 60.0%

   Example 3 equivalence relation

Notice how these two are equivalent according to the simulation
according to the definition, but they do not have the same behaviour: if
the model on the right reaches the :math:`a` transition which can only
terminate, then the model on the left cannot simulate it so the two
should not be equivalent. We will see in the next lesson how to deal
with this.

Bisimulation
~~~~~~~~~~~~

Instead of simulating one system by another, we can sumulate them
together. This is called *bisimulation*, which we denote with
:math:`\sim`.

1. A binary relation :math:`R \subseteq \Sigma \times \Sigma` is a
   *bisimulation relation* if
   :math:`\forall (P, Q)\in R,\ \forall a\in Act:`

   -  :math:`P\rightarrow^a P'`, then
      :math:`Q\rightarrow^a Q'\land (P', Q')\in R`;
   -  :math:`Q\rightarrow^a Q'`, then
      :math:`P\rightarrow^a P'\land (P', Q')\in R`;

2. Two systems :math:`P, Q\in \Sigma` are (strong) *bisimilar*
   :math:`P\sim Q \iff` there exists a bisimulation relation :math:`R`
   such that :math:`(P, Q)\in R`;

Example 1 is a bisimulation, while example 2 and 3 are not.

Lotos
-----

We will look at a language originally from the ISO/OSI standard. We
study processes in the form of *Calculus of Communicating Systems*
(CCS).

Let :math:`Act = \{a, b, c, ...\}` be a set of actions or activities,
and :math:`Var = \{x, y, z, ...\}` a set of variables. Let
:math:`Act_{\tau}= \{a, b, c, ...\} \cup \{\tau \}` be formed of
*visible actions* :math:`\{a, b, c, ...\}` (computation) and *invidible
actions* :math:`\{\tau \}` (communication).

.. math::


   P ::= nil\ |\ \mu \cdot P \ |\ P + P \ |\ P ||_A P\ |\ P[\phi]\ | \ P - \{a\} \ |\ X P

Where:

-  :math:`nil` is termination

-  :math:`\mu \cdot P`, where :math:`\mu \in Act_{\tau}` is an action,
   whether visible or invisible, and :math:`P` is a CCS proces. Meaning
   “:math:`\mu \cdot P` performs action :math:`\mu` and the proceeds as
   process :math:`P`”

-  :math:`P + Q` is a non-deterministic system

-  :math:`P ||_A Q` is a system where :math:`A \subseteq Act` is a
   synchronization set where :math:`a\in A` is a synchronization action;
   :math:`P, Q` are processes that run in parallel. If they perform
   actions in :math:`A`, then they must synchronize. This is a
   synchronous model. Note that

Example 1:

.. figure:: ./images/parallel-systems.png
   :alt: Example parallel systems
   :width: 80.0%

   Example parallel systems

Example 2:

.. math:: a \cdot nil\ ||_{\{a\}}\ b\cdot a\cdot nil \rightarrow^b\ a \cdot nil \ ||_{\{a\}}\ a\cdot nil \rightarrow^a\ nil\ ||_{\{a\}}\ nil

Example 3: deadlock

.. math:: a\ \cdot nil\ ||_{\{a\}}\ a\cdot a \cdot nil \rightarrow^{a}\ nil\ ||_{\{a\}} a \cdot nil \sim nil

Operators
~~~~~~~~~

-  Relabelling:

   .. math:: P[\phi]\qquad \phi: Act_{\tau} \rightarrow Act_{\tau}

   where :math:`\phi` is called *relabling function*, where
   :math:`\phi [\tau] = \tau`

   Example: :math:`call :== in \cdot out \cdot call`

-  Restriction:

   .. math:: P \backslash \{a\}, a\in Act

   means that :math:`a` in :math:`P` is an invisible action, that is,
   :math:`a` is made private in :math:`P`. If :math:`P` can do a
   sinchronization with :math:`a`, :math:`P \backslash \{a\}` cannot.

   Example: Let
   :math:`P: a ||_{\{a\}} a\cdot b \rightarrow^a nil ||_{\{a\}} b \rightarrow^b nil ||_{\{a\}} nil`,
   then
   :math:`P \backslash \{a\} \rightarrow^{\tau} (nil ||_{\{a\}} b) \rightarrow \{a\}`,
   meaning that :math:`a` became private.

-  Assignment: :math:`X = P, x\in Var`, :math:`P` is a CSS process.

   Example: :math:`x = a\cdot x + b \cdot nil`,
   :math:`cell = in \cdot out \cdot cell`,
   :math:`fact(n) = n \cdot fact(n-1)`

.. _operational-semantics-1:

Operational semantics
~~~~~~~~~~~~~~~~~~~~~

.. math:: P = \ nil\ |\ \mu \cdot P\ |\ P + P\ |\ P ||_{\{a\}} P\ |\ P \backslash \{a\}\ | P[\phi]\ |\ X_{def}

.. list-table::
   :widths: 20 80
   :header-rows: 1

   * - Operator
     - Meaning

   * - :math:`nil`
     - /

   * - :math:`\mu \cdot P`
     - :math:`\mu \cdot P \rightarrow^{\mu} P`

   * - :math:`P + Q`
     - :math:`\frac{P \rightarrow^{\mu} P'}{P + Q \rightarrow^{\mu} P'}`
       :math:`\frac{Q \rightarrow^{\mu} Q'}{P + Q \rightarrow^{\mu} Q'}`

   * - :math:`P \|_A Q`
     - :math:`\frac{P \rightarrow^{\mu} P', \mu \notin A}{P \|_A Q \rightarrow^{\mu} P' \|_A Q'}`
       :math:`\frac{Q \rightarrow^{\mu} Q', \mu \notin A}{P \|_A Q \rightarrow^{\mu} P \|_A Q'}`
       :math:`\frac{P \rightarrow^{\mu}, Q \rightarrow^{\mu} Q', \mu \in A}{P \|_A Q \rightarrow^{\tau} P' \|_A Q'}`

   * - :math:`P \backslash A`
     - :math:`\frac{P \rightarrow^{\mu} P', \mu \notin A}{P \backslash A \rightarrow^{\mu} P' \backslash \{a\}}`
       :math:`\frac{P \rightarrow^{\mu} P', \mu \in A}{P \backslash A \rightarrow^{\tau} P' \backslash A}`

   * - :math:`X =_{\mathrm{def}} P`
     - :math:`\frac{P \{X \backslash P\} \rightarrow P'}{P \rightarrow^{\mu} P'}`

Example: Semantics of a buffer with two slots (*ProdCons*: producer and
consumer)

-  Empty buffer: :math:`ProdCons_{0/2} = deposit \cdot ProdCons_{1/2}`
-  Half full buffer:
   :math:`ProdCons_{1/2} = deposit \cdot ProdCons_{2/2} + withdraw \cdot ProdCons_{0/2}`
-  Full buffer: :math:`ProdCons_{2/2} = withdraw \cdot ProdCons{1/2}`

This generates the following state machine:

.. figure:: ./images/prodcons-example.png
   :alt: Producer-Consumer buffer example
   :width: 80.0%

   Producer-Consumer buffer example

An alternative model with parallel composition (PC):

-  :math:`Prod = deposit \cdot Prod`
-  :math:`Cons = withdraw \cdot Cons`
-  :math:`Buff = deposit \cdot withdraw \cdot Buff`
-  :math:`PC_{cons,2} = Prod\ ||_{\{deposit\}}\ (Buff\ ||\ Buff)\ ||_{\{withdraw\}}\ Cons`

   -  This means that we have two lots in the buffer, each slot can be
      deposited to, and then withdrawn. If we denote :math:`0` as empty
      and :math:`1` as full, we have the states: :math:`00, 01, 10, 11`.
      Then they synchronize with :math:`Prod` and :math:`Cons`.

.. figure:: ./images/parallel-producer-consumer.png
   :alt: Parallel producer consumer
   :width: 80.0%

   Parallel producer consumer

We can use bisimulation to prove that
:math:`PC_{cons,2} \sim_B ProdCons_{0/2}`. Indeed by seeing how the
states are colored in different shades of grey, it is clear that the
states and transitions are the same.

We can implement a FIFO by introducing a synchronization transition
:math:`s` to respect the ordering, with the following semantics:

-  :math:`Prod = deposit \cdot Prod`
-  :math:`C1 = deposit \cdot s \cdot C1`
-  :math:`C2 = s \cdot withdraw \cdot C2`
-  :math:`Cons = withdraw \cdot Cons`
-  :math:`PC_{conc\ FIFO/2} = (Prod\ ||_{\{deposit\}} (C1\ ||_{\{s\}} C2)\ ||_{\{withdraw\}} Cons )^{[\phi]}`
-  :math:`\phi: Act \rightarrow Act,\ \phi (a) = \tau,\ \phi(s) = \tau`

By bisimulation, this system and the previous one :math:`PC_{cons, 2}`
are not bisimilar because :math:`s` transitions cannot be executed by
:math:`PC_{cons, 2}`.

