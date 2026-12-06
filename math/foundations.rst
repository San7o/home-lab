Foundations of mathematics
==========================

Set theory
~~~~~~~~~~

Let’s start from the very foundation of math (the standard one according
to the ZFC framework): set theory. A *set* is a primitive notion, that
is: it can only described in terms of its properties. We can define a
set with three approaches:

-  by listing its elements (extensional): :math:`A = \{2, 4, 6, 8\}`
-  by stating a defining property (intensional):
   :math:`A = \{x : P(x)\}`
-  by enumeration: a rule generating elements one by one,
   e.g. :math:`A=\{1, 2, 3,
   ...\}`

Some basic terminology now. We call the *empty set* :math:`\emptyset` as
the set such that for any :math:`x`, :math:`x \notin \emptyset`. A
*singleton* is a set with a single value. A *subset* is defined in terms
of :math:`\in`:

.. math:: A \subseteq B \iff  x, (x \in A \Rightarrow x \in B) 

Some notable sets that you will find often:

-  *Natural numbers* :math:`\mathbb{N}`: defined inductively (Peano)

-  *Integers* :math:`\mathbb{Z}`

-  *Rational numbers* :math:`\mathbb{Q}`

-  *Real numbers* :math:`\mathbb{R}` (informal description): all numbers
   expressible as a (possibly infinite, non-repeating) decimal
   expansion; :math:`\mathbb{R}` also contains the irrationals which
   cannot be written as :math:`p/q`

Note that:

.. math::

   \mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}
   \subseteq{C}

There are several operations on sets. The membership operator
:math:`\in` as in :math:`x \in
A` means “x is an element of A”, while :math:`x \notin A` is its
negation. We can define basic pointwise operations in terms of
membership:

-  union: :math:`A \cup B = \{ x: x\in A \lor x\in B \}`
-  intersection: :math:`A \cap B = \{ x: x\in A \land x\in B \}`
-  difference: :math:`A \backslash B = \{ x: x\in A \land x\notin B \}`
-  complement: :math:`A^C = \{x\in A: x\notin A \}`
-  cartesian prodict:
   :math:`A \times B = \{(a, b): a\in A \land b\in B\}`

Relations
~~~~~~~~~

Let :math:`A` and :math:`B` be sets. A *binary relation* :math:`R` from
:math:`A` ro :math:`B` is any subset of the Cartesian product
:math:`A \times B`:

.. math:: R \subseteq A \times B

-  if :math:`(a, b)\in R`, we say that :math:`a` is related to :math:`b`
   by :math:`R`, often written as :math:`aRb`
-  if :math:`(a, b)\notin R`, they are not related

A relation :math:`R` on :math:`A` is an equivalence relation if it
satisfies, for all :math:`a, b,
c\in A` the following conditions:

-  *reflective*: :math:`a\ R\ a`
-  *symmetric*: :math:`a\ R\ b \Rightarrow b\ R\ a`
-  *transitive*: :math:`a\ R\ b \land b\ R\ c \Rightarrow a\ R\ c`

The *equivalence classes* of a R partition A is defined as:

.. math:: A / R = \{[x]: x\in A\}

A relation :math:`R` on :math:`A` is a *partial order* if it satisfies,
for all :math:`a, b, c\in
A`:

-  reflective: :math:`a\ R\ a`
-  antisymmetric: :math:`a\ R\ b \land b\ R\ a \Rightarrow a = b`
-  transitive: :math:`a\ R\ b \land b\ R\ c \Rightarrow a\ R\ c`

A set :math:`A` equipped with a partial order is a *partially ordered
set* (poset), usually written :math:`(A, \le )`.

*Total* (linear) order is a partial order where every pair is
comparable.

.. math:: \forall a, b\in A,\ a\ R\ b \lor \ b\ R\ a

Functions
~~~~~~~~~

A *function* :math:`f` from :math:`A` to :math:`B`, written
:math:`f: A\rightarrow B`, is a relation :math:`f\subseteq A\times B`
such that:

.. math:: \forall a\in A, \exists !\ b\in B\ such\ that\ (a, b)\in f

Where :math:`A` is the *domain*, :math:`B` is the *codomain*. The
*image* (or range) is :math:`f(A) = \{f(a): a\in A\} \subseteq B`. In
other words, a function is a particular relation mapping an element in a
domain to another element in a codomain: every :math:`a\in A` must have
the same :math:`b\in B`.

Now the three famous characterization of functions which I always
forget:

-  A function :math:`f` is called *injective* if
   :math:`\forall a_1, a_2 \in A, f(a_1) =
   f(a_2) \Rightarrow a_1 = a_2`
-  A function is *surjective* if :math:`\forall b \in B, \exists a\in A`
   such that :math:`f(a)=b`.
-  If :math:`f` is both injective and *surjective*, the relation is a
   bijection and has a well-defined *inverse* :math:`f^{-1}`.

Cardinality
~~~~~~~~~~~

The sets :math:`A, B` have the same *cardinality*, written
:math:`|A| = |B|`, if there exists a bijection
:math:`f: A\rightarrow B`. :math:`A` is *finite* with :math:`|A| = n` if
there is a bijection :math:`f:\{1, ..., n\}\rightarrow A`;
:math:`|\emptyset|=0`. :math:`A` is *infinite* if it is not finite.

A set :math:`A` is *countable* if it is finite, or if there exists a
bijection :math:`f:
\mathbb{N} \rightarrow A` (in which case :math:`A` is countably
infinite).

A set is *uncountable* if it is infinite and not countable: no bijection
with :math:`\mathbb{N}` exists. Because of Cantor’s diagonal argument,
:math:`|\mathbb{N}| \neq
|\mathbb{R}|`.

Looking at our beloved sets:

-  :math:`\mathbb{N}` is countable: this can be trivially demonstrated
   (the identity map), hence :math:`|\mathbb{N}| = |\mathbb{N}|`
-  :math:`\mathbb{Z}` is countable: list +1, -1, +2, -1… with the
   bijection :math:`f(x) =
   x` if x is even or :math:`-x` if it is odd. Hence
   :math:`|\mathbb{N}| = |\mathbb{Q}|`.
-  :math:`\mathbb{Q}` is countable: proof using a space filling curve.
   :math:`|\mathbb{N}| =
   |\mathbb{Q}|`.
-  :math:`\mathbb{R}` is not countable: because of Cantor’s
   diagonalization, :math:`|\mathbb{N}| \neq |\mathbb{R}|`.

Distance functions
~~~~~~~~~~~~~~~~~~

A *distance function* (or *metric*) on a set :math:`X` is a function:

.. math:: d: X \times X \rightarrow \mathbb{R}

such that, for all :math:`x, y, z\in X` the following conditions hold:

1. Identity of indiscernibles: :math:`d(x, y) = 0 \iff x = y`
2. Symmetry: :math:`d(x, y) = d(y, x)`
3. Triangle inequality: :math:`d(x, z) \le d(x, y) + d(y, z)`
4. Non-negativity: this is not a separate axiom, it follows form the
   three above: :math:`0 = d(x, x) \le d(x, y) + d(y, x) = 2 d(x, y)`,
   so :math:`d(x, y \ge 0)` always.

A set :math:`X` together with a metric :math:`d` is called a *metric
space*, written :math:`(X,
d)`.

We can define :math:`d` in many ways:

-  Euclidean: :math:`d(x, y) = (\sum_i (x_i - y_i)^2)^{1/2}`,
   “:math:`L2`”
-  Manhattan: :math:`d(x, y) = \sum_i |x_i - y_i|`, “:math:`L1`”
-  Chebyshev: :math:`d(x, y) = max_i |x_i - y_i|`, “:math:`L_{\infty}`”
-  Minkowsky: :math:`d(x, y) = (\sum_i |x_i - y_i|^p)^{1/p}`
-  Discrete: :math:`d(x, y)  = 0` if :math:`x=y`, else 1
-  Hamming: number of positions where two equal-length strings differ
-  Haccard / Tanimoto: :math:`d(A, B)=1-\frac{|A \cup B|}{A \cap B}`

Note the the :math:`LX` notation is used as a special case of :math:`p`
in the Minkowsky distance function.

Continuous functions
~~~~~~~~~~~~~~~~~~~~

Now that we have formalized distance, we can properly define a
continuous function.

Let :math:`(X, d_x)` and :math:`(Y, d_y)` be metric spaces. A function
:math:`f: X \rightarrow Y` is *continuous* at :math:`x_o` if the
following holds:

.. math::

   \forall \epsilon > 0, \exists \delta > 0\ such\ that\ d_x(x, x_o) < \delta
   \Rightarrow d_y(f(x), f(x_0)) < \epsilon

Gradient-based optimisation requires the loss function to be
countinuous, ideally differentiable, in the parameters :math:`w`.

Basic Combinatorics
~~~~~~~~~~~~~~~~~~~

Combinatorics is the branch of mathematics concerned with counting the
number of possible outcomes of a finite process. In probability,
counting techniques are particularly useful when outcomes are equally
likely.

Fundamental Counting Principle
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If a procedure consists of :math:`k` successive steps, and step
:math:`i` can be performed in :math:`n_i` ways, then the total number of
possible outcomes is

.. math:: N = \prod_{i=1}^{k} n_i

In particular, if :math:`n` distinct objects are arranged in a sequence,
there are :math:`n!` possible arrangements, where

.. math:: n! = n(n-1)\cdots 2\cdot 1, \\ \qquad 0! = 1

Permutations
^^^^^^^^^^^^

A permutation is an ordered arrangement of objects. The order in which
the objects appear matters.

Considering the permutations of :math:`n` distinct objects, the number
of ways to arrange all :math:`n` objects is

.. math:: P_n = n!

Considering now the permutations of :math:`n` distinct objects taken
:math:`r` at a time. If we select and arrange :math:`r` objects from
:math:`n` distinct objects, without repetition, the number of possible
arrangements is

.. math::


       P(n,r) = \frac{n!}{(n-r)!}, \\
       \qquad 0 \leq r \leq n.

The first position has :math:`n` choices, the second has :math:`n-1`,
and so on, giving

.. math:: P(n,r) = n(n-1)\cdots(n-r+1)

Combinations
^^^^^^^^^^^^

A combination is a selection of objects in which order does not matter.
We are interested only in which objects are selected, not in how they
are arranged.

The number of ways to select :math:`r` objects from :math:`n` distinct
objects, without repetition, is the binomial coefficient

.. math::


       \binom{n}{r} = \frac{n!}{r!(n-r)!}, \\
       \qquad 0 \leq r \leq n.

To derive this formula, first arrange the :math:`r` selected objects:
there are :math:`P(n,r)` arrangements. Since each selection corresponds
to exactly :math:`r!` arrangements, we divide by :math:`r!`:

.. math::


       \binom{n}{r} \\
       = \frac{P(n,r)}{r!} \\
       = \frac{n!}{r!(n-r)!}.

Useful identities include:

.. math::


       \binom{n}{0} = \binom{n}{n} = 1,
       \qquad
       \binom{n}{r} = \binom{n}{n-r},

and Pascal’s identity:

.. math::


       \binom{n}{r}
       = \binom{n-1}{r-1} + \binom{n-1}{r}.

Selections with Repetition
^^^^^^^^^^^^^^^^^^^^^^^^^^

The counting formula depends on whether repetition is allowed and
whether order matters.

If each of :math:`r` positions can be filled by any of :math:`n`
objects, with repetition allowed, then

.. math:: n^r

The number of ways to select :math:`r` objects from :math:`n` types,
where each type may be selected multiple times, is

.. math:: \binom{n+r-1}{r}

for :math:`n \geq 1` and :math:`r \geq 0`.

This is the classical *stars and bars* result.
