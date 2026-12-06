Bayesian curve fitting
======================

The goal in the curve fitting problem is to be able to make predictions
for the target variable :math:`t` given some new value of the input
variable :math:`x` on the basis of a set of training data comprising
:math:`N` input values :math:`X = (x_1, ..., x_N)^T` and their
corresponding target values :math:`T = (t_1, ..., t_N)` (the dataset
:math:`D`).

Suppose we model a curve using a linear combination of basis functions
:math:`\phi (x)
= (\phi_0(x), \phi_1(x), ..., \phi_{M-1}(x))^T` where
:math:`\phi_i(x) = x^i`:

.. math:: y(x, W) = W^T\phi(x)

We can express our uncertainty over the value of the target variable
using a probability distribution; for this purpose, we shall assume
that, given the value of :math:`x`, the corresponding value of :math:`t`
has a Gaussian distribution with a mean equal to the value
:math:`y(x, W)` of the polynomial curve. Thus we have:

.. math:: p(t | x, W, \beta) = N(t | y(x, W), \beta^{-1})

.. math:: p(T | X, W, \beta) = \prod_{n=1}^N N(t_n | y(x_n, W), \beta^{-1})

where we have defined a precision parameter :math:`\beta` corresponding
to the inverse variance of the distribution.

To estimate :math:`W^*`, the frequentist approach would be to maximise
the log likelihood by calculating the gradient of :math:`y(x, W)` and
setting it to 0.

.. math::

   \ln p(T | X, W, \beta) = -\frac{\beta}{2} \sum_{n=1}^N \{ y(x_n, W) -t_n \}^2
   + \frac{N}{2}\ln \beta - \frac{N}{2} \ln (2\pi)

Instead, let us consider a Bayesian approach and introduce a prior
distribution :math:`p(w)` on the parameter :math:`w`

.. math::

   p(W | \alpha) = N(W | 0, \alpha^{-1} I) =
   (\frac{\alpha}{2\pi}^{(M+1)/2})e^{-\frac{\alpha}{2}W^TW}

where :math:`\alpha` is the precision of the distribution, and
:math:`M+1` is the total number of elements in the vector :math:`w` for
a :math:`M^{th}` order polynomial.

Using Bayes’ theorem, the posterior distribution for :math:`W` is
proportional to the product of the prior distribution and the likelihood
function:

.. math:: p(W | X, T, \alpha, \beta) \propto p(T | X, W, \beta) p(W | \alpha)

We can now determine :math:`W` by finding the most probable value of
:math:`W` given the data, in other words by maximizing the posterior
distribution. This technique is called *maximum posterior*, or simply
:math:`MAP`. Taking the negative logarithm of the posterior and
combining it with the prior and the log likelihood we find that the
maximum of the posterior is given by the minimum of:

.. math:: \frac{\beta}{2}\sum_{n=1}^N\{ y(x_n, W) - t_n \}^2 + \frac{\alpha}{2}W^T W

We can interpret the term on the right as a regularizing factor of the
form :math:`\lambda ||W||^2` with :math:`\lambda = \frac{\alpha}{\beta}`
which is used to discourage big values of :math:`w_i`.

Although we have included a prior distribution :math:`p(W | \alpha)`, we
still need to make a point estimate of :math:`W` for a full Bayesian
treatment. This consists of a consistent application of the sum and
product rules of probability, which allow the predictive distribution to
be written in the form (using both rules):

.. math:: p(t | x, X, T) = \int p(t | x, W) p(W | X, T) dw

Where we assume Gaussian noise and a Gaussian prior over weights as seen
before:

.. math::

   p(t | x, W, \beta) = N(t | y(x, W), \beta^{-1}),\qquad p(W|\alpha ) = N(W | 0,
   \alpha^{-1} I)

Because both are Gaussian, the posterior :math:`p(w | X, T)` is also
Gaussian, and can be computed in closed form using Bayes’ theorem for
Gaussian variables. We apply the sum and product rules of probability to
find the predictive distribution:

.. math:: p(t | x, X, T) = \int p(t | x, W) p(W | X, T) dw = N(t | m(x), s^2(x))

where the predictive mean and variance are given by

.. math:: m(x) = \beta \phi(x)^T S \sum_{n=1}^N \phi(x_n)t_n

.. math:: s^2(x) = \beta^{-1} + \phi(x)^T S \phi(x)

Where :math:`\phi(x)` is a vector with elements :math:`\phi_i(x) = x^i`
for :math:`i = 0, ..., M`, and the matrix :math:`S` is given by:

.. math:: S^{-1} = \alpha I + \beta \sum_{n=1}^N \phi(x_n)\phi(x)^T

We are now interested in computing the posterior and the predictive
distribution. With the polynomial features
:math:`\phi (x) = (1, x, ..., x^M)^T` and the design matrix :math:`\Phi`
whose rows are :math:`\phi (x_n)^T`, Bayes’ theorem for Gaussian
variables gives:

.. math::

   p(w | X, T) = N(w | m_N, S_N) \qquad S_N^{-1} = \alpha I + \beta \Phi^T \Phi
   \qquad m_N = \beta S_N \Phi^T t

where :math:`m_N = (\frac{\alpha}{\beta} I + \Phi^T \Phi)^{-1} \Phi^T t`
is the *ridge regression* solution with
:math:`\lambda = \alpha / \beta`, meaning that the prior acts as a
regulariser.
