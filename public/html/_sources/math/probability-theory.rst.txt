Probability Theory
==================

In this section I will summarize the core ideas of probability theory.

Basic Definitions
~~~~~~~~~~~~~~~~~

There are two main interpretations of what probability is. The first one
is to think of a probability as the frequency of a certain event
occurring. If a coin has 0.5 probability of landing heads, then we
expect the coin to land heads about half of the time. The other
interpretation views probability as a quantity of uncertainty or
ignorance about something, this is more related to information rather
than repeated trials and is more general. In the coin example, it can be
interpreted so that the coin is equally likely to land heads or tails on
the next toss. This interpretation is usually referred to as the
Bayesian view.

Generally, we say that *probability* is the study of likelihood of
events at priori, while *statistic* is the study of their likelihood at
posteriori. Probability gives us a principled language for uncertainty
in both data and model parameters.

Sample space
^^^^^^^^^^^^

We define the *sample space* :math:`\Omega` as the set of all possible
outcomes of an experiment.

Sigma algebra
^^^^^^^^^^^^^

A :math:`\sigma`-algebra :math:`\Sigma \subseteq 2^{\Omega}` is a subset
of the sample space such that:

1. :math:`\Sigma` contains the sample space: :math:`\Omega \in \Sigma`
2. :math:`\Sigma` is closed under *complement*: if :math:`A \in \Sigma`
   then :math:`(\Omega
   \setminus A) \in \Sigma`. It follows that the empty set is in the
   sigma algebra.
3. :math:`\Sigma` is closed under *countable unions*: if
   :math:`A_1, A_2, ... \in \Sigma` then
   :math:`\bigcup_i A_i \in \Sigma`

Suppose we want to toss a coin. On :math:`\Omega_C = \{H, T\}` the
:math:`\sigma`-algebra :math:`\Sigma_C` contains: :math:`\emptyset`
(neither head nor tail), :math:`\{H\}, \{T\}, \{H,
T\}`.

Probability measure
^^^^^^^^^^^^^^^^^^^

Let :math:`\Sigma \subseteq 2^{\Omega}` be a :math:`\sigma`-algebra. A
*probability measure* is a function
:math:`P_r: \Sigma \rightarrow [0, 1]` such that:

-  :math:`P` is non negative: :math:`P_r(A)\ge 0\ \forall A\in \Omega`
-  :math:`P` is normalized: :math:`P_r(\Omega)=1`
-  :math:`P` is :math:`\sigma` -additive: if
   :math:`A_i \cap A_j = \emptyset,\ A\in \Omega` then
   :math:`P_r(\cup_i A_i)=\sum_i P_r(A_i)`

Probability space
^^^^^^^^^^^^^^^^^

A *probability space* is a tripe :math:`(\Omega, \Sigma, P_r)` where:

-  :math:`\Omega` is a smaple space

-  :math:`\Sigma` is a :math:`\sigma`-algebra

-  :math:`P_r` is a probability function on :math:`\Sigma`

Let :math:`(\Omega, \Sigma, P_r)` be a probability space. The following
properties hold:

-  For any :math:`A \in \Sigma`,
   :math:`P_r(\Omega \setminus A) = 1 - P_r(A)`

-  From set theory, you can demonstrate that the following holds:
   :math:`A, B \in
   \Sigma`, :math:`P_r(A \cup B) = P_r(A) + P_r(B) - P_r(A \cap B)`

-  In particular,
   :math:`P_r(\emptyset ) = 0 \land A \subseteq B \Rightarrow P_r(A) \le
   P_r(B)`

Let :math:`A, B \in \Sigma` with :math:`P_r(B) > 0`. The conditional
probability of :math:`A` occurring, given that :math:`B` has occurred,
is:

.. math:: P_r(A|B) = \frac{P_r(A \cap B)}{P_r(B)}

It follows that:

-  if :math:`A` and :math:`B` are *mutually exclusive*
   :math:`(A \cap B = \emptyset)`, then :math:`P_r(A|B) = 0`

-  if :math:`B` is a *precondition* for :math:`A`, meaning
   :math:`(A \subseteq B)`, then :math:`P_r(A
   \cap B) = P_r(A)`, so :math:`P_r(A|B) = P_r(A) / P_r(B)`

-  Two events are *independent* if knowing that one occurred tells us
   nothing about hte probability of the other,
   i.e. :math:`P_r(A|B) = P_r(A)`, or equivalently:

   .. math:: P_r(A \cap B) = P_r(A) \times P_r(B)

The two rules of probability
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

There are two very important rules in probability:

The sum rule
^^^^^^^^^^^^

.. math:: p(X) = \sum_Y p(X, Y)

The product rule
^^^^^^^^^^^^^^^^

.. math:: p(X,Y) = p(Y|X)p(X)

Where :math:`p(X, Y)` is a joint probability, meaning that it is the
probability of :math:`X` *and* :math:`Y`. :math:`p(X|Y)`, instead, is a
conditional probability, meaning the probability of :math:`X` given
:math:`Y`.They are not hard to demonstrate, if you are curious an
explanation is provided in chapter 1.2 of Bishop’s “Pattern Recognition
and Machine Learning” book (2006).

Bayes Theorem
~~~~~~~~~~~~~

Let :math:`P(A|H)` be the probability of A given H, then, from the
product rule, it follows that:

.. math:: P(A|H)=\frac{P(A\cap H)}{P(H)},\ P(H)>0

The *Bayes theorem* states:

.. math:: P(A_i|B)=\frac{P(B|A_i)P(A_i)}{\sum_j P(B|A_j)P(A_j)}=\frac{P(B|A_i)P(A_i)}{P(B)}

In the Bayesian interpretation of probability, we could state this
theorem as: a *posterior* observation is directly proportional to the
*likelihood* times the *prior* observation, where:

-  :math:`p(A_i)` is the *prior*: the belief of :math:`A_i`, before
   seeing B

-  :math:`p(B|A_i)` is the *likelihood*: how probably the B is, given
   :math:`A_i`

-  :math:`p(A_i|B)` is the *posterior*: updated belief after seeing B

-  :math:`p(B)` is a normalizing constant (evidence)

The denominator is computed with the *law of total probability*:
:math:`P(B) = \sum_i
P(B|A_i) P(A_i)`.

Stochastic Independence
~~~~~~~~~~~~~~~~~~~~~~~

Events :math:`A\in \Omega` are said to be *independent* if:

.. math:: P_r(A_{i1} \cap A_{i2} \cap ... \cap A_{ik}) = \prod_{j=1}^k P_r(A_{ij}) = P_r(A_{i1})\cdot P_r(A_{i2})\cdot ...\cdot P_r(A_{ik})

The same applies to bivaraite functions:

.. math:: P_{X, Y}(x, y) = P_X(x)\cdot P_Y(y),\ \forall (x, y)\in R_x \times R_y

moreover:

.. math:: P_{X|Y}(x|y) = P_X(x)

.. math:: P_{Y|X}(y|x) = P_Y(y)

Random Variable
~~~~~~~~~~~~~~~

Random variables are a mathematical formalization used to model
quantities which depend on random events, it lets us quantify random
events so that we can make probability calculations.

More formally, a random variable is a function that maps an event in a
sample space :math:`\Omega` to a set of outcomes in measurable space
:math:`E`, which is often :math:`\mathbb{R}`.

.. math:: X:\Omega \to E

Probability of a random variable
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The probability that :math:`X` takes on a value in a measurable set
:math:`S\subseteq E` is written as

.. math:: P_r(X\in S) = P_r(\{ \omega \in \Omega \ |\ X(\omega)\in S \})

Distribution Function
~~~~~~~~~~~~~~~~~~~~~

CDF
^^^

Let :math:`X` be a random variable on the probability space
:math:`(\Omega, \Sigma, P_r)`. A function
:math:`F: \mathbb{R}\to [0, 1]` is a *cumulative distribution function*
(CDF) if:

-  :math:`F` never decreases
-  :math:`F` is right-continuous
-  :math:`F` always has a left-limit
-  :math:`\lim_{x\to - \infty} F(x)=0`
-  :math:`\lim_{x\to\infty} F(x)=1`

For a random variable :math:`X`, its CDF is defined by:

.. math:: F_x(x) = P_r(X \le x) = P_r(\{\omega | X(\omega) \le x \})

The distribution function describes the probability that :math:`X` takes
a value less than or equal to :math:`x`. It is defined for every
real-values random variable, whether discrete or continuous.

For every :math:`x \in \mathbb{R}`, we can consider the probability that
:math:`X` takes exactly the value :math:`x`:

.. math:: p_x(x) = P_r(X = x) = P_r(\{\omega | X(\omega ) = x\})

This is the *point probability* of :math:`X = x`. Its interpretation
depends on the type of random variable.

Continuous and Discrete Random Variables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Now we need to discriminate two different cases of random variables,
since they behave differently in the continuous and in the discrete
case. A random variable :math:`X` is *continuous* if :math:`p_x(x) = 0`
for all real :math:`x`, in other words: it does not have point masses. A
random variable is *discrete* if it takes values in a finite or
countable set :math:`S \subseteq \mathbb{R}`.

Discrete case (PMF)
^^^^^^^^^^^^^^^^^^^

Let :math:`X` be a discrete random variable, then the *probability mass
function* (PMF) :math:`p_X: \mathbb{R} \rightarrow [0, 1]` such that
:math:`p_X(x) = P_r(X=x), x\in
\mathbb{R}` satisfies the following two conditions:

.. math:: p_X(x) \ge 0

.. math:: \sum_x p_X(x) = 1

The probability of an event involving a set
:math:`A \subseteq \mathbb{R}` can be calculated by summing the masses
of the values in that set:

.. math:: P_r(X\in A) = \sum_{x\in A} p_X(x)

Continuous Case (PDF)
^^^^^^^^^^^^^^^^^^^^^

Let :math:`X` be a continuous random variable, the *probability density
function* :math:`f_X: \mathbb{R} \rightarrow [0, \infty]` such that
:math:`f_X(x) =
\frac{dF_X(x)}{dx}` (PDF) which satisfies:

.. math:: f_X(x) \ge 0

.. math:: \int_{-\infty}^{\infty} f(x) dx = 1

.. math:: P_r(a\le X \le b) = \int_a^b f(x) dx

A continuous random variable can assume infinitely (uncountably) many
values, so it is reasonable that the probability of it assuming any
specific value chosen is zero:

.. math:: P_r(X = x) = 0, \qquad \forall x\in \mathbb{R}

Consequently, including or excluding the endpoints of an interval does
not change its probability. Note that the density :math:`f_X(x)` is not
the probability :math:`P_r(X=x)`: it describes how probability is
distributed over the real line, and probabilities are obtained by
integration.

Random variables allow us use standard operations on functions to model
the randomness of a system. In practice we work directly with the
distribution (pmf or density) of a random variable.

Notable Random Variables
~~~~~~~~~~~~~~~~~~~~~~~~

Some random variables appear more than others, so a few of them are
worthy of their name. You will see those everywhere in nature,
economics, populations, and more.

-  Bernoulli :math:`X \sim Ber(p)`:

.. math:: X(\omega)=\{0, 1\}

-  Rademacher:

.. math:: Y(\omega)=\{ -1, 1 \}

-  Binomial :math:`X\sim Bin(n, p)`:

.. math:: P_x(J)=\{ \binom{n}{k}p^J(1-p)^{n-J},\ j=1...n\ |\ 0\ otherwise \}

-  Poissont :math:`X\sim Pois(\lambda)`:

.. math:: P_x\{\frac{\lambda^xe^{-\lambda}}{x!}, n\in \mathbb{N}\cup \{ 0 \}\ |\ 0\ otherwise\}

-  Geometric:

.. math:: P(y)=\{ p(1-p)^{y-1},\ y\in \mathbb{N}\ |\ 0\ otherwise \}

-  Uniform :math:`X\sim Unif[a, b]`:

.. math:: f_x(x)=\{ \frac{1}{b-a},\ x\in [a, b]\ |\ 0\ otherwise \}

-  Normal (Gaussian) :math:`X\sim N(\mu , \sigma^2)`:

.. math:: f_x(x) = \frac{1}{\sqrt{2\pi \sigma^2}}e^{-\frac{1}{2}\frac{(x-\mu)^2}{\sigma^2}}

-  Exponential :math:`X\sim Exp(\lambda)`:

.. math:: f_x(x)=\lambda e^{\lambda x}\mathbb{1}(x>0)

Expected Value
~~~~~~~~~~~~~~

Discrete case
^^^^^^^^^^^^^

Let :math:`X` be a discrete random variable taking values in :math:`S`,
with probability mass function :math:`p(\cdot)`. The *mean* or *expected
value* is defined as:

.. math:: \mu = \mathbb{E}[x] = \sum_{x\in S} x\cdot p_X(x)

Continuous case
^^^^^^^^^^^^^^^

If :math:`X` is a continuous random variable with density function
:math:`f_X(x) =
\frac{dF(x)}{dx}`, the expected value of :math:`X` is:

.. math:: \mu = \mathbb{E}[X] = \int_{-\infty}^{\infty} x\cdot f_x(x) dx 

The expectation only gives us an idea of the average value assumed by a
random variable, not of how much individual values may differ from this
average.

.. _properties-1:

Properties
^^^^^^^^^^

The expected value is a linear function:

.. math:: E[aX+b] = a\mathbb{E}[x]+b

.. math:: E[g(x)]=\sum_{x\in R_x} g(x)p_x(x)

Notable formulas
^^^^^^^^^^^^^^^^

-  Bernoulli: :math:`\mathbb{E}[x]=p`
-  Binomial: :math:`\mathbb{E}[x]=np`
-  Geometric: :math:`\mathbb{E}[x]= \frac{1}{p}-1`
-  Normal: :math:`\mathbb{E}[x]=\mu`
-  Exponential: :math:`\mathbb{E}[x]=\frac{1}{\lambda}`
-  Poisson: :math:`\mathbb{E}[x]=\lambda`

Variance
~~~~~~~~

Let :math:`X` be a random variable on a probability space. We define the
*variance* :math:`\mathbb{V}ar[X]` as:

.. math:: \mathbb{V}ar[X]=\mathbb{E}[X^2]-\mathbb{E}[X]^2 = \mathbb{E}[(X-\mathbb{E}[X])^2]

This indicates the “spread” of values. Moreover:

.. math:: \mathbb{V}ar[X]=\mathbb{E}(\mathbb{V}ar[X|Y]) + \mathbb{V}ar(\mathbb{E}[X|Y])

The *standard deviation* is :math:`\sigma = \sqrt{\mathbb{V}ar[X]}`, and
has the same units as :math:`X`.

Covariance
~~~~~~~~~~

Let :math:`X` and :math:`Y` be two random variables on a probability
space. We define the covariance as:

.. math:: \mathbb{C}ov[X, Y]=\mathbb{E}[(X-\mathbb{E}[X])(Y-\mathbb{E}[Y])]=\mathbb{E}[XY]-\mathbb{E}[X]\mathbb{E}[Y]

Standardization
~~~~~~~~~~~~~~~

Given a random variable :math:`X`, we can standardize it with this
formula:

.. math:: Z=g(Z)=\frac{X-\mathbb{E}[X]}{\sqrt{\mathbb{V}ar[X]}}

After this transformation:

-  :math:`\mathbb{E}[Z]=0`
-  :math:`\mathbb{V}ar[Z]=1`

The inverse operation can be computed too:

.. math:: X=\sigma Z + \mu

Markov Inequality
~~~~~~~~~~~~~~~~~

Let :math:`Y` be a random variable non negative, then
:math:`\forall a>0`:

.. math:: P(Y\ge a)\le \frac{\mathbb{E}[y]}{a}

Chebyshev Inequality
~~~~~~~~~~~~~~~~~~~~

Let :math:`Y` be a random variable, :math:`\mu = \mathbb{E}[y]`,
:math:`\sigma^2=\mathbb{V}ar[y]`, then :math:`\forall \epsilon > 0`:

.. math:: P(|Y-\mu| \ge \epsilon)\le \frac{\sigma^2}{\epsilon^2}
