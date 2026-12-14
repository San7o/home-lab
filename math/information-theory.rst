Information theory
==================

Information theory answers two fundamental questions in communication theory:
what is the ultimate data compression and what is the ultimate transmission rate
of communication. Information theory connects with many other areas of maths.

Entropy
-------

We first introduce the concept of `entropy`, which is a measure of the
uncertainty of a random variable, or of the amount of information required on
average to describe the random variable. Let :math:`X` be a discrete random
variable with alphabet :math:`\Omega` and probability mass function :math:`p(x)
= Pr\{X =x\}, x\in \Omega`. We denote the probability mass function by
:math:`p(x)` rather than :math:`p_X(x)` for convenience.

**Definition** The `entropy` :math:`H(X)` of a discrete random variable
:math:`X` is defined by:

.. math:: H(X) = - \sum_{x \in \Omega} p(x) \log p(x)

We also write :math:`H(p)` for the above quantity. The log is to the base 2 and
entropy is expressed in bits. For example, the entropy of a fair coin toss is 1
bit. We will use the convention that :math:`0 \log 0 = 0`.

Let :math:`X \sim p(x)`, the entropy of :math:`X` can also be interpreted as the
expected value of the random variable :math:`\log \frac{1}{p(X)}`. Thus:

.. math:: H(X) = \mathbb{E}_p \log \frac{1}{p(X)}

This definition of entropy is related to the definition of entropy in
thermodynamics.

We derive some immediate consequences of the definition:

**Lemma 2.1.1**: :math:`H(X) \ge 0`

**Proof**: :math:`0 < p(X) < 1` implies that :math:`\log \frac{1}{p(X)} \ge 0`

**Lemma 2.1.2**: :math:`H_b(X) = (\log_b a) H_a (X)`

**Proof**: :math:`\log_b p = \log_b a \log_a p`

Let :math:`X` be a random variable having outcome `1` with probability `p`, and
outcome `1` with probability `1-p`. If we plot a graph of `p` in the `x` axis,
and `H(p)` in the `y` axis, then it shows a concave function (a parabola growing
downward) with `H(0) = 0` and `H(1) = 0` because there is no uncertainty at
these points, and maximum entropy at `p = 1/2` which corresponds to maximum
uncertainty.

Joint and Conditional Entropy
-----------------------------

We now extend the definition of entropy to a pair of random variables.

**Definition** The `joint entropy` :math:`H(X, Y)` of a pair of discrete random
variables :math:`(X, Y)` with a joint distribution :math:`p(x, y)` is defined
as:

.. math:: H(X, Y) = - \sum_{x \in \Omega_x} \sum_{y \in \Omega_y} p(x, y) \log
   p(x, y)

which can also be expressed as:

.. math:: H(X, Y) = - \mathbb{E} \log p(X, Y)

**Definition** If :math:`(X, Y) \sim p(x, y)`, the `conditional enttopy`
:math:`H(Y | X)` is defined as:

.. math:: H(Y | X) = \sum_{x \in \Omega_x} p(x) H(Y | X = x)
.. math:: = - \sum_{x \in \Omega_x} p(x) \sum_{y\in \Omega_y} p(y | x) \log p(y
   | x)
.. math:: = - \sum_{x \in \Omega_x} \sum_{y \in \Omega_y} p(x, y) \log p(y | x)
.. math:: = - \mathbb{E} \log p(Y | X)

**Theorem 2.2.1**: (Chain rule)

.. math:: H(X, Y) = H(X) + H(Y | X)

**Proof**: left as an exercise

**Corollary**:

.. math:: H(X, Y | Z) = H(X | Z) + H(Y | X, Z)

**Remark** Note that :math:`H(Y | X) \ne H(X | Y)`. However, :math:`H(X) - H(X |
Y) = H(Y) - H(Y | X)`.

Relative entropy and mutual information
---------------------------------------

The `relative entropy` is a measure of the distance between two distributions.
In statistics, it arises as an expected logarithm of the likelihood ration. The
relative entropy :math:`D(p \| q)` is a measure of the inefficiency of assuming
that the distribution is :math:`q` when the true distribution is :math:`p`. For
example, if we knew the true distribution :math:`p` of the random variable, we
could construct a code with average description length :math:`H(p)`. If,
instead, we used the code for a distribution :math:`q`, we would need
:math:`H(p) + D(q \| q)` bits on the average to describe the random variable.

**Definition** The `relative entropy` or `Kullback-Leibler distance` between two
probability mass functions :math:`p(x)` and :math:`q(x)` is defined as:

.. math:: D(q \| q) = \sum_{x \in \Omega_x} p(x) \log \frac{p(x)}{q(x)}
.. math:: = E_p \log \frac{p(X)}{q(X)}

This is not a true distance between distributions since it is not symmetric and
does not satisfy the triangle inequality. Nonetheless, it is often useful to
think of relative entropy as a "distance" between distributions.

We now introduce mutual information, which is a measure of the amount of
information that one random variable contains about another random variable. It
is the reduction in the uncertainty of one random variable due to the knowledge
of the other.

**Definition** Consider two random variables :math:`X` and :math:`Y` with a
joint probability mass function :math:`p(x, y)` and marginal probability mass
functions :math:`p(x)` and :math:`p(y)`. The `mutual information` :math:`I(X;
Y)` is the relative entropy between the joint distribution and the product
distribution :math:`p(x) p(y)`:

.. math:: I(X; Y) = \sum_{x\in \Omega_x} \sum_{y\in \Omega_y} p(x, y) \log
   \frac{p(x, y)}{p(x)p(y)}
.. math:: = D(p(x, y) \| p(x) p(y))
.. math:: E_{p(x, y)} \log \frac{p(X, Y)}{p(X) p(Y)}

Note that :math:`D(p \| q) \ne D(q \| p)` in general.

Relationship between entropy and mutual information
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We can rewrite the definition of mutual information :math:`I(X; Y)` as:

.. math:: I(X, Y) = H(X) - H(X | Y)

Thus, the mutual information :math:`I(X; Y)` is the reduction in the uncertainty
of :math:`X` due to the knowledge of :math:`Y`.

By symmetry, it also follows that:

.. math:: I(X; Y) = H(Y) - H(Y | X)

Thus, :math:`X` says as much about :math:`Y` as :math:`Y` says about :math:`X`.

Since :math:`H(X, Y) = H(X) + H(Y | X)`, we have:

.. math:: I(X, Y) = H(X) + H(Y) - H(X, Y)

Finally, we note that:

.. math:: I(X; X) = H(X) - H(X | X) = H(X)

Thus, the mutual information of a random variable with itself is the entropy of
the random variable. This is the reason that entropy is sometimes referred to as
`self-information`.

Collecting these results, we have the following theorem.

**Theorem 2.4.1** (Mutual information and entropy)

.. math:: I(X; Y) = H(X) - H(X | Y)
.. math:: I(X; Y) = H(Y) - H(Y | X)
.. math:: I(X; Y) = H(X) + H(Y) - H(X, Y)
.. math:: I(X; Y) = I(Y; X)
.. math:: I(X; X) = H(X)

The relationship with there quantities is expressed in the following Venn
diagram:

.. image:: ../images/information-theory-venn.png

Chain rules for Entropy, Relative Entropy and Mutual information
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

We now show that the entropy of a collection of random variables is the sum of
the conditional entropies.

**Theorem 2.5.1** (Chain rule for entropy) Let :math:`X_1, X_2, ..., X_n` be
drawn according to :math:`p(x_1, x_2, ..., x_n)`. Then:

.. math:: H(X_1, X_2, ..., X_n) = \sum_{i=1}^n H(X_i | X_{i-1}, ..., X_1)

**Definition** The `conditional mutual information` of random variables
:math:`X` and :math:`Y` given :math:`Z` is defined by

.. math:: I(X; Y | Z) = H(X | Z) - H(X | Y, Z)
.. math:: = \mathbb{E}_{p(x, y, z)} \log \frac{p(X, Y | Z)}{p(X | Z) p(Y | Z)}

Mutual information also satisfies a chain rule.

**Theorem 2.5.2** (Chain rule for information)

.. math:: I(X_1, X_2, ..., X_n; Y) = \sum_{i=1}^n I(X_i; Y | X_{i-1}, X_{i-2},
   ..., X_1)

**Definition** TODO: Page 50

TODO
