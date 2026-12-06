Probability distributions
=========================

Bernoulli Distribution
~~~~~~~~~~~~~~~~~~~~~~

Let us consider a random variable :math:`X` with image
:math:`im(X) = \{0, 1\}` and :math:`x \in
im(X)`. The probability that :math:`X=1` is denoted by a parameter
:math:`\mu \in [0,1]`, so that :math:`P_X(X=1|\mu ) = \mu`.

The PMF of the *Bernoulli distribution* over :math:`x` can be written in
the form:

.. math:: Bern(x | \mu ) = \mu^x (1 - \mu)^{1-x}

If :math:`X \sim Bern(\mu)`, then:

.. math:: \mathbb{E}[X] = \mu

.. math:: \mathbb{V}ar[X] = \mu (1-\mu)

Likelihood
^^^^^^^^^^

Let :math:`X_1, ..., X_N \sim^{i.i.d.} Bern(\mu)` with unknown parameter
:math:`\mu \in [0,
1]`, and let :math:`x_i \in \{0, 1\}` denote the observed realization of
:math:`X_i` for :math:`i
= 0, .., N`. For the dataset :math:`D=\{x_1, ..., x_N\}`, the joint PMF
(viewed as a likelihood function of :math:`\mu`) is:

.. math:: L(\mu) = p_X(x_1,...,x_N|\mu ) = \prod_{i=1}^N p(x_i | \mu) = \prod_{i=1}^N \mu^{x_i}(1-\mu)^{1-x_i} = \mu^{m} (1-\mu)^{N-m}

where :math:`m = \sum_{i=1}^N \mathbb{I}(x_i = 1)` is the number of
observations :math:`x_i` equal to 1.

Given :math:`D`, how can we estimate the parameter :math:`\mu`?

To do this, we maximise the likelihood function :math:`L(\mu)`, or,
equivalently (!!), its logarithm:

.. math:: \ln p_X(D|\mu) = \sum_{i=1}^N \ln p_X(x_i|\mu )

.. math:: \ln p_X(D|\mu) = (\ln \mu) \sum_{i=1}^N x_i + \ln (1-\mu )\sum_{i=1}^N (1-x_i)

We derive this and set it equal to 0, note that
:math:`\frac{d \ln(f(x))}{dx} =
\frac{\frac{d f(x)}{dx}}{f(x)}`. We obtain the *maximum likelihood
estimator*:

.. math:: \mu_{ML}=\frac{1}{N}\sum_{n=1}^N x_n

which is also known as the *sample mean*. If we denote the number of
observations of :math:`x=1` with :math:`m`, since
:math:`x \in \{0, 1\}`, we can write this in the form:

.. math:: \mu = \frac{m}{N}

Note that this only works for a high value of :math:`N`.

Binomial distribution
~~~~~~~~~~~~~~~~~~~~~

Suppose :math:`X_1, ..., X_N \sim^{i.i.d.} Bern(\mu)` with
:math:`\mu \in [0, 1]`, and define the random variable
:math:`M = \sum_{i=1}^N X_i` (the number of observations equal to 1 in a
sample of size :math:`N`), with realization
:math:`m \in \{0, 1, ... N\}`. The PMF of :math:`M` follows the
*binomial distribution*:

.. math::

   Bin(m|N, \mu) = \binom{N}{m} \mu^m(1-\mu)^{N-m} \qquad \binom{N}{m} \equiv
   \frac{N!}{(N-m)!m!}

Using the binomial theorem:

.. math::

   (x+y)^n = \sum_{k=0}^n \binom{n}{k} x^{n-k} y^k = \sum_{k=0}^n \binom{n}{k}
   x^k y^{n-k}

and by using :math:`m! = m (m-1)!` and :math:`m^2 = m(m - 1) + m`, we
obtain:

.. math:: \mathbb{E}[M] = N \mu \qquad \mathbb{V}ar[M] = N \mu (1-\mu )

Beta distributions
~~~~~~~~~~~~~~~~~~

Now we develop a Bayesian treatment of parameter estimation for a
Bernoulli distribution (the same technique can be used for other
distributions, such as binomial and geometric), meaning that we
introduce a prior distribution :math:`p(\mu)` over :math:`\mu`.

Let the *gamma function* :math:`\Gamma` be:

.. math:: \Gamma (x) = \int_0^{\infty} u^{x-1}e^{-u}du

With the following properties:

-  :math:`\Gamma (1) = 1`

-  :math:`\Gamma (x+1) = x \Gamma (x)`

The gamma function generalizes the factorial function from the positive
integers to :math:`\mathbb{C} \backslash \{0, -1, -2, ...\}`, it can be
thought as the continuous version of the factorial in the complex
numbers.

Let :math:`U` be a continuous random variable taking values
:math:`\mu \in (0, 1)`, and let :math:`a, b >0` be shape parameters. We
say :math:`U \sim Beta(a, b)` if its PDF is given by:

.. math:: Beta(\mu | a, b) = \frac{\Gamma (a+b)}{\Gamma(a) \Gamma(b)}\mu^{a-1}(1-\mu)^{b-1} \qquad \mu \in (0, 1)

and 0 otherwise, satisfying the normalization condition:

.. math:: \int_0^1 Beta(\mu | a, b) d\mu = 1

For :math:`U \sim Beta(a, b)`, the expectation and variance are:

.. math:: \mathbb{E}[U] = \frac{a}{a+b}

.. math:: \mathbb{V}ar[U] = \frac{ab}{(a+b)^2 (a+b+1)}

The parameters :math:`a > 0` and :math:`b > 0` are often called
*hyperparameters* because they control the distribution of the parameter
:math:`\mu`. In some sense, they represent our assumptions or our prior
knowledge.

We assume :math:`U` to be Beta-distributed, with given hyperparameters
:math:`a` and :math:`b` and :math:`\mu \in im(U)`:
:math:`p(\mu) = Beta(\mu | a, b)`. Let :math:`m` and :math:`l` be the
numbers of positive and negative results, respectively
:math:`(N = m + l)`. Then:

.. math:: p(\mu | m, l) \propto p(m, l | \mu ) p(\mu) \propto \mu^{m + a - 1} (1-\mu)^{l+b-1}

The posterior has the same form as the prior: it is again a Beta
distribution (key fact about the beta distribution):

.. math:: p(\mu | m, l, a, b) = \frac{\Gamma (m+a+l+b)}{\Gamma (m+a) \Gamma (l+b)}\mu^{m+a-1} (1-\mu)^{l+b-1}

Our goal is to predict the outcome of the next trial, given the observed
data set :math:`D`:

.. math::

   P(X_{N+1}=1 | D) = \int_0^1 P(X_{N+1}=1 | \mu) p(\mu | D) d\mu = \int_0^1 \mu p(\mu | D)
   d\mu = \mathbb{E}[U | D]

.. math:: P(X_{N+1}=1 | D) = \frac{m + a}{m + a + l + b}

When :math:`m, l \rightarrow \infty,\ P(X_{N+1}=1 | D)` reduces to the
maximum likelihood estimate :math:`m/N` (the sample mean)!

Multinomial distribution
~~~~~~~~~~~~~~~~~~~~~~~~

Binary variables describe quantities that can take one of two possible
values. Often, however, we encounter discrete variables that can take
one of :math:`K` possible mutually exlusive states. A particularly
convenient representation is the *1-of-K* scheme: the random vector
:math:`X = (X_1, ..., X_K)^T` takes values :math:`x =
(x_1, ..., x_K)^T \in \{0, 1\}^K` in which exactly one component
:math:`x_k = 1` and all others equal :math:`0`, satisfying
:math:`\sum_{k=1}^K x_k = 1`. So, for instance, if we have a variable
that can take :math:`K=6` states and a particular observation of the
variable happens to correspond to the state where :math:`x_3 = 1`, then
:math:`x` will be represented by:

.. math:: x=(0, 0, 1, 0, 0, 0)^T

If we denote the probability that :math:`x_k = 1` by the parameter
:math:`\mu_k` for :math:`k = 1,
..., K`, then the PMF of :math:`X` is:

.. math:: p_X(x|\mu) = \prod_{k=1}^K \mu_k^{x_k}

where :math:`\mu = (\mu_1, ..., \mu_k)^T` satisfied :math:`\mu_k \ge 0`
for all :math:`K`, and :math:`\sum_k \mu_{k=1}^K = 1`.

This is a generalization of the Bernoulli distribution to more than two
outcomes. Let :math:`X = (X_1, ..., X_K)^T` be the random vector taking
values :math:`x =
(x_1, ..., x_K)^T \in \{0, 1\}` with :math:`\sum_{k=1}^K x_k = 1`, then:

.. math:: \mathbb{E}[X|\ \mu] = \sum_x p_X(x|\ \mu) x = (\mu_1, ..., \mu_k)^T = \mu

Let :math:`D` be a data set of :math:`N` independent observations
:math:`x_1, ..., x_n`. The corresponding likelihood function takes the
form:

.. math::

   p_X(D|\ \mu) = \prod_{i=1}^N \prod_{k=1}^K \mu_k^{x_{nk}} = \prod_{k=1}^K
   \mu_k^{\sum_{i=1}^N x_{ik}} = \prod_{k=1}^K \mu_k^{m_k}

we see that the likelihood function depends on the :math:`N` data point
only through the :math:`K` quantities:

.. math:: m_k = \sum_n x_{nk}

which represent the number of observations of :math:`x_k = 1`. These are
called the *sufficient statistics* for this distribution.

Log likelihood
^^^^^^^^^^^^^^

To find the maximum likelihood solution for :math:`\mu`, we maximize
:math:`\ln p_X(D|\mu)` with respect to the components :math:`\mu_k` of
:math:`\mu`, subject to the constraint :math:`\sum_{k=1}^K \mu_k = 1`.

This can be achieved using a Lagrange multiplier :math:`\lambda`,
maximizing:

.. math:: \sum_{k=1}^K m_k \ln \mu_k + \lambda (\sum_{k=1}^K \mu_k - 1)

Setting the derivative with respect to :math:`\mu_k` to zero, we obtain:

.. math:: \mu_k = -m_k / \lambda

We can solve for the Lagrange multiplier :math:`\lambda` by substituting
this into the constraint :math:`\sum_k \mu_k = 1` to give
:math:`\lambda = - N`. Thus we obtain the maximum likelihood solution in
the form:

.. math:: \mu_k^{ML} = \frac{m_k}{N}

which is the fraction of the :math:`N` observations for which
:math:`x_k = 1`.

We can consider the joint distribution of the quantities
:math:`m_1, ..., m_K`, conditioned on the parameters :math:`\mu` and on
the total number :math:`N` of observations. So we have this PMF:

.. math::

   Mult(m_1, m_2, ..., m_K | \mu, N) = \binom{N}{m_1 m_2 ... m_k} \prod_{k=1}^K
   \mu_k^{m_k}

which is known as the *multinomial* distribution. The coefficient is
called the *multinomial coefficient* which is the generalization of a
binomial coefficient from 2 outcomes up to :math:`K` outcomes: is the
number of ways of partitioning :math:`N` objects into :math:`K` groups,
each one of size :math:`m_i` and is given by:

.. math:: \binom{N}{m_1 m_2 ... m_K} = \frac{N!}{m_1! m_2! ... m_K!}

Note that the variables :math:`m_k` are subject to the constraint:

.. math:: \sum_{k=1}^K m_k = N

An example event that can be modeled in this way is the face of a dice.

Dirichlet Distribution
~~~~~~~~~~~~~~~~~~~~~~

We now introduce a family of prior distributions of the parameters
:math:`\{ \mu_k \}` of the multinomial distribution. By inspection of
the likelihood, the *conjugate prior* has the form:

.. math:: p(\mu| \alpha) \propto \prod_{k=1}^K \mu_k^{\alpha_k - 1}

where :math:`0 \le \mu_k \le 1` and :math:`\sum_k \mu_k = 1`. Here
:math:`\alpha_1, ..., \alpha_K` are the parameters of the distribution,
and :math:`\alpha` denotes :math:`(\alpha_1, ...,
\alpha_K)^T`.

Because of the constraints, the distribution over the space of the
:math:`\{\mu_k\}` is confined to a simplex of dimensionality
:math:`K-1`. The normalized form of the distribution is:

.. math::

   Dir(\mu| \alpha) = \frac{\Gamma (\alpha_0)}{\Gamma (\alpha_1) \cdot \cdot
   \cdot \Gamma (\alpha_K)} \prod_{k=1}^K \mu_k^{a_k - 1}

which is called the *Dirichlet* distribution. Where
:math:`\alpha_0 = \sum_{k=1}^K
\alpha_k`

Multiplying the prior by the likelihood function, we obtain the
posterior distribution for the parameters :math:`\{\mu_k \}` in the
form:

.. math::

   p(\mu| D, \alpha) \propto p(D|\mu) p(\mu | \alpha) \propto \prod_{k=1}^K
   \mu_k^{a_k + m_k - 1}

The posterior preserved the form of a Dirichlet: the Diricklet is a
conjugate prior of the multinomial. This allows us to determine the
normalization coefficient so that:

.. math::

   p (\mu | D, \alpha) = Dir(\mu | \alpha + m) = \frac{\Gamma (\alpha_0 +
   N)}{\Gamma (\alpha_1 + m_1) \cdot \cdot \cdot \Gamma(\alpha_K + m_K)} \prod_{k=1}^K \mu_k^{a_k + m_k - 1}

where we have denoted :math:`m = (m_1, ..., m_K)^T`. As for the case of
the binomial distribution with its beta prior, we can interpret the
parameters :math:`\alpha_k` of the Dirichlet prior as an effective
number of observations of :math:`x_k = 1`.

The predictive probability of the next observation begin in state
:math:`k` is:

.. math:: p(x_k = 1 | D) = \frac{a_k + m_k}{a_0 + N}

When :math:`K=2`, the Dirichlet distribution reduces to the Beta
Distribution!

Key discovery
^^^^^^^^^^^^^

You can see that the Bernoulli likelihood is a special case of a
Bernoulli for :math:`N` events, with :math:`N=1`. The Binomial
likelihood is the N-Bernoulli but for any order of events, and the
Bernoulli likelihood is a special case of the Binomial likelihood with
:math:`N=1, m=1`. The Binomial likelihood is a special case of the
Multinomial likelihood with :math:`K=2`. Similarly, the Beta
distribution is a special case of the Dirichlet distribution with
:math:`K=2`. Fundamentally, the most general formula is the Multinomial
with Dirichlet prior; all the others are just special cases.

Gaussian Distribution
~~~~~~~~~~~~~~~~~~~~~

The Gaussian or *normal* distribution is a popular PDF for continuous
values. It is defined with the following formula.

.. math:: N(x| \mu, \sigma^2) = \frac{1}{\sqrt{2\pi \sigma^2}} exp(-\frac{(x-\mu)^2}{2\sigma^2})

Fully described by mean :math:`\mu` and variance :math:`\sigma^2`

The *central limit theorem* states that sums of many independent effects
tend to a Gaussian. For example, we assume Gaussian-distributed noise in
linear regression:
:math:`t = y(x, w) + \epsilon,\ \epsilon \sim N(0, \sigma^2)`.
Graphically, this looks like a bell curve, which is symmetric about
:math:`\mu` and its peak is :math:`\frac{1}{\sqrt{2\pi}}` at
:math:`x=0`.

.. _properties-2:

Properties
^^^^^^^^^^

We have a lot of interesting properties, they are not hard to prove. Let
:math:`X\sim
N(\mu, \sigma^2)`, consider the following properties:

-  Normalisation: X is normalized; this property is derived from the
   Gaussian integral
   :math:`\int_{-\infty}^\infty e^{-y^2/2}dy = \sqrt{2\pi}`

.. math:: \int_{-\infty}^{\infty } N(x | \mu, \sigma^2 ) dx = 1

-  Mean: with :math:`y=x - \mu`, the term :math:`y N(y | 0, \sigma^2 )`
   is an odd function, so its integral is 0, and we can calculate the
   expected value:

   .. math::

      \mathbb{E}[X] = \int_{-\infty}^{\infty} (y + \mu ) N(y|0, \sigma^2 ) dy = 0
      + \mu = \mu

-  Variance:
   :math:`\mathbb{V}ar[X] = \mathbb{E}[(X - \mu)^2] = \sigma^2`, and the
   *precision* is :math:`\beta = 1 / \sigma^2` (to derive this, use
   Feynman’s trick:
   :math:`\frac{d[\int_{-\infty}^{\infty} e^{-ay^2} dy]}{da} = \frac{d[\sqrt{\frac{\pi}{a}}]}{da}`)

-  Mean = median = mode = :math:`\mu` by symmetry

-  Linear transformations: if :math:`X\sim N(\mu, \sigma^2)` and
   :math:`a\ne 0`, then:

.. math:: aX + b \sim N(a\mu + b, a^2 \sigma^2)

-  Standardisation: as a special case, the *standard normal*
   distribution is:

.. math:: Z = \frac{X - \mu}{\sigma} \sim N(0, 1)

-  Sums: if :math:`X_1 \sim N(\mu_1, \sigma_1^2)` and
   :math:`X_2 \sim N(\mu_2, \sigma_2^2)` are independent, then:

.. math:: X_1 + X_2 \sim N(\mu_1 + \mu_2, \sigma^2_1 + \sigma_2^2)

-  Averages: the mean of :math:`N` independent copies of :math:`X`
   satisfied :math:`\bar{X} \sim
   N(\mu , \sigma^2 / N)`: averaging reduces the spread by a factor of
   :math:`\sqrt{N}`

For a continuous variable, probabilities are *areas under the density*.
With the distribution function :math:`F(x) = Pr(X\le x)`:

.. math:: Pr(a\le X \le b) = \int_a^b N(x|\mu, \sigma^2) dx = F(b) - F(a)

The standard normal distribution function
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

:math:`e^{-y^2}` has no closed form so we cannot calculate it
analytically; we use table values instead. To do this practically, we
only need the distribution function of :math:`Z\sim N(0, 1)`, computed
once and for all:

.. math:: \Phi = Pr(Z\le z) = \int_{-\infty}^z \frac{1}{\sqrt{2\pi}} e^{-t^2 / 2} dt

Since :math:`X \le x` if and only if
:math:`Z = \frac{X - \mu }{\sigma } \le \frac{x - \mu}{\sigma}`, for any
:math:`X \sim N(\mu, \sigma^2)`:

.. math::

   F(x) = \Phi (\frac{x- \mu}{\sigma}) \Rightarrow Pr(a \le X \le b) =
   \Phi(\frac{b - \mu}{\sigma}) - \Phi (\frac{a - \mu}{\sigma})

There are some useful identities of :math:`\Phi`:

-  :math:`\Phi (0) = 0.5`

-  :math:`\Phi (-z) = 1 - \Phi(z)`

-  :math:`P_r(X > x) = 1 - \Phi(z)`

-  :math:`P_r(|X - \mu| \le k \sigma) = 2\Phi (x) - 1`

The inverse :math:`\Phi^{-1}` gives *quantiles*: the value :math:`x`
such that :math:`P_r(X\le x) =
q` is:

.. math:: x = \mu + \sigma \Phi^{-1} (q)

You can remember quantiles with the :math:`68-95-99.7` rule:

-  :math:`P_r(|X - \mu| \le \sigma) \approx 0.683`

-  :math:`Pr(|X-\mu | \le 2 \sigma ) \approx 0.954`

-  :math:`Pr(|X-\mu | \le 3 \sigma ) \approx 0.997`

The Multivariate Gaussian Distribution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For a D-dimensional vector :math:`x`, the multivariate Gaussian
distribution takes the form:

.. math::

   N(x|\mu, \Sigma) = \frac{1}{(2\pi)^{D/2}}
   \frac{1}{|\Sigma|^{1/2}}exp(-\frac{1}{2}(x - \mu)^T \Sigma^{-1} (x - \mu))

where :math:`\mu` is the D-dimensional mean vector, :math:`\Sigma` is
the :math:`D \times D` convariance matrix and :math:`|\Sigma|` is its
determinant.

Let :math:`\Delta` be:

.. math:: \Delta^2 = (x - \mu)^T \Sigma^{-1} (x - \mu)

The quantity :math:`\Delta` is called the *Mahalanobis distance* form
:math:`\mu` to :math:`x`. It reduces to the Euclidean distance when
:math:`\Sigma` is the identity matrix.

Moments:

.. math::

   \mathbb{E}[X] = \mu \qquad \mathbb{V}ar[XX^T] = \mu \mu^T + \Sigma \qquad
   \mathbb{C}ov[X] = \Sigma

The covariance Matrix
^^^^^^^^^^^^^^^^^^^^^

The covariance matrix :math:`\Sigma` is *symmetric*, since
:math:`\mathbb{C}ov[x_i, x_j] = \mathbb{C}ov[x_j,
x_i]`, and is assumed to be *positive definite* (all eigenvalues are
positive, it is invertible and the determinant is greater than 0). The
eigenvectors of :math:`\Sigma` are real and can be chosen to form an
*orthonormal* set:

.. math:: \Sigma u_i = \lambda_i u_i

.. math:: u_i^T u_j = I_{ij} = 1\ if\ i=j,\ 0\ otherwise

Moreover:

.. math::

   \Sigma = \sum_{i=1}^D \lambda_i u_i u_i^T \qquad \Sigma^{-1} = \sum_{i=1}^D
   \frac{1}{\lambda_i} u_i u_i^T

We have that:

.. math:: \Delta^2 = \sum_{i=1}^D \frac{y_i^2}{\lambda_i}

where :math:`y_u = u_i^T (x - \mu )`. We can interpret
:math:`y = (y_1, ..., y_d)^T` as a new coordinate system:

.. math:: y = U (x - \mu)

where :math:`U` is the orthogonal matrix whose rows are the
:math:`u_i^T`, so that :math:`UU^T =
U^T U = I`, meaning that it only rotates the space.

The idea of this is to center each vectors by shifting it by
:math:`\mu`, then we rotate them with :math:`U` to get the new
coordinate system by projecting each vector to its eigenvalue without
scaling! Therefore, :math:`y` is the coordinate vector of
:math:`(x - \mu)` expressed in the orthonormal eigenvector basis of
:math:`\Sigma`.

Conditional Gaussian Distributions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Suppose :math:`x` is a D-dimensional vector with Gaussian distribution
:math:`N(x|\mu,
\Sigma)`, and that we partition :math:`x` into two disjoint subsets
:math:`x_a` and :math:`x_b`:

.. math::


   \bm{x} = \begin{pmatrix} \bm{x}_a \\ \bm{x}_b \end{pmatrix} 
   \qquad\qquad 
   \bm{\mu} = \begin{pmatrix} \bm{\mu}_a \\ \bm{\mu}_b \end{pmatrix} 
   \qquad\qquad 
   \bm{\Sigma} = \begin{pmatrix} \bm{\Sigma}_{aa} & \bm{\Sigma}_{ab} \\ \bm{\Sigma}_{ba} & \bm{\Sigma}_{bb} \end{pmatrix}

It is convenient to work with the *precision matrix*
:math:`\Lambda = \Sigma^{-1}`:

.. math::


   \bm{\Lambda} = \begin{pmatrix} \bm{\Lambda}_{aa} & \bm{\Lambda}_{ab} \\ \bm{\Lambda}_{ba} & \bm{\Lambda}_{bb} \end{pmatrix}

Our goal is to find the distribution of :math:`x_a` given
:math:`x_b,\ p(x_a | x_b)`. This can be obtained by fixing :math:`x_b`
in :math:`p(x)` and renormalising. The result is again a Gaussian:

.. math:: p(x_a | x_b) = N(x_a | \mu_{a|b}, \Sigma_{a|b})

where:

.. math:: \mu_{a|b} = \mu_a + \Sigma_{ab} \Sigma_{bb}^{-1} (x_b - \mu_b)

.. math::

   \Sigma_{a|b} = \Lambda_{aa}^{-1} = \Sigma_{aa} - \Sigma_{ab} \Sigma_{bb}^{-1}
   \Sigma_{ba}

The *marginal* distribution is Gaussian too:

.. math:: p(x_a) = \int p(x_a, x_b) dx_b = N(x_a | \mu_a, \Sigma_{aa})

Bayes theorem for Gaussian Variables
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Given a Gaussian distribution for :math:`x` and a conditional Gaussian
distribution for :math:`y` given :math:`x`, of the form

.. math:: p(x) = N(x|\mu, \Lambda^{-1}) \qquad \qquad p(y|x) = N(y | Ax + b, L^{-1})

where :math:`\mu, A` and :math:`b` are parameters governing the means,
and :math:`\Lambda` and :math:`L` are precision matrices. The marginal
distribution of :math:`y` and the conditional distribution of :math:`x`
given :math:`y` are:

.. math:: p(x) = N(y | A\mu + b, L^{-1} + A \Lambda^{-1} A^T)

.. math:: p(x | y) = N(x | \Sigma\{A^T L(y = b) + \Lambda \mu \}, \Sigma )

where :math:`\Sigma = (\Lambda + A^T L A)^{-1}`

Learning the Parameters of a Gaussian
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. _log-likelihood-1:

Log likelihood
^^^^^^^^^^^^^^

Given i.i.d observations
:math:`X = (x_1, ..., x_N)^T, x_i\in \mathbb{R}^D`, the log likelihood
function of a Normal distribution is:

.. math:: L(\mu, \Sigma) = \ln p(X|\mu, \Sigma) = \ln \prod_{i=1}^N \frac{1}{(2\pi)^{D/2}}\frac{1}{|\Sigma|^{1/2}} e^{-\frac{1}{2} (x_i - \mu)^T\Sigma^{-1}(x_i - \mu)} = 

.. math::

   = \ln p(X| \mu, \Sigma) = - \frac{ND}{2} \ln (2\pi) - \frac{N}{2} \ln |\Sigma| -
   \frac{1}{2} \sum_{i=1}^N (x_i - \mu)^T \Sigma^{-1} (x_i - \mu)

Knowing that :math:`(x-\mu)^T = x^T - \mu^T`, and the following
sufficient statistics:

.. math:: \sum_i x_i \qquad \sum_i x_i x_i^T

we can calculate the gradient and set it to 0 to find the maximum
likelihood parameters:

.. math::

   \frac{\partial L(\mu, \Sigma)}{\partial \mu} = 0 \qquad \frac{\partial L(\mu,
   \Sigma)}{\partial \Sigma} = 0

.. math:: \mu_{ML} = \frac{1}{N} \sum_i x_i \qquad \Sigma_{ML} = \frac{1}{N} \sum_i (x_i - \mu_{ML})(x_i - \mu_{ML})^T

If we are estimating :math:`\mu_{ML} = \frac{1}{N}\sum_{i=1}^N x_i`,
then :math:`\Sigma_{ML}` is biased:
:math:`\mathbb{E}[\Sigma_{ML}] = \frac{N-1}{N}\Sigma`. Dividing by
:math:`N-1` instead of :math:`N` removes the bias.

Sequential Estimation
^^^^^^^^^^^^^^^^^^^^^

We can update the mean as new experiments are gathered (sequential
estimation):

.. math:: \mu_{ML}^{(N)} = \frac{1}{N} \sum_{i=1}^N x_i = \frac{1}{N} x_N + \frac{1}{N} \sum_{i=1}^{N-1} x_i = \frac{1}{N} x_N + \frac{N-1}{N} \mu_{ML}^{N-1}

.. math::   = \mu_{ML}^{(N-1)} + \frac{1}{N} (x_N - \mu_{ML}^{(N-1)}) 

Robbins-Monro algorithm
^^^^^^^^^^^^^^^^^^^^^^^

We can generalize the previous approach. Consider a pair of random
variables :math:`\theta` and :math:`z` governed by a joint distribution
:math:`p(z, \theta)`. By definition, the maximum likelihood solution
:math:`\theta_{ML}` is a stationary point of the log likelihood function
of the probability of a set of :math:`N` points :math:`D = (x_1, x_2,
..., x_N)`:

.. math:: \nabla_{\theta} \ln p(D | \theta) = 0

.. math::

   \frac{\partial }{\partial \theta}\{ \frac{1}{N} \sum_{i=1}^N \ln p(x_i |
   \theta) \} = 0

Exchanging derivative and summation, and taking the limit
:math:`N \rightarrow \infty` (using the Law of Large Numbers):

.. math::

   \lim_{N \rightarrow \infty} \frac{1}{N} \sum_{i=1}^N \frac{\partial}{\partial
   \theta} \ln p(x_i | \theta ) = \mathbb{E}_x[\frac{\partial}{\partial \theta} \ln
   p(x|\theta )]

For a general random variable :math:`z`, we define a deterministic
function :math:`f(\theta)`, called the *regression function*:

.. math:: f(\theta) = \mathbb{E}[z|\theta ] = \int_{-\infty}^{\infty} zp(z|\theta ) dz

Let :math:`z = -\frac{\partial}{\partial \theta} \ln p(x | \theta)` (the
negative score function). Finding the maximum likelihood solution is
finding the root of a regression function (specifically, a stationary
point of the expected log-likelihood, when :math:`z` is chosen to be the
negative score function)! So our goal is to find a root :math:`\theta^*`
such that :math:`f(\theta^*) = 0`.

Assume that the conditional variance of :math:`z` is finite:

.. math:: \mathbb{E} [(z - f)^2 | \theta ] < \infty 

and, without loss of generality, that :math:`f(\theta)` is monotone
across the root (speficailly, :math:`f(\theta) < 0` if
:math:`\theta < \theta^*` and :math:`f(\theta) > 0` if
:math:`\theta > \theta^*`). Then the Robbins-Monro algorithm defines a
sequence of successive estimates of :math:`\theta^*`. At each step
:math:`N`, we do not update :math:`z` recursively from :math:`z_{N-1}`;
rather, we observe a new noisy sample :math:`z_N` (using the current
estimate :math:`\theta^{(N-1)}`) and newly observed data :math:`x_N`)
and use it to update :math:`\theta`:

.. math:: \theta^{(N)} = \theta^{(N-1)} - a_{N-1} z(\theta^{(N-1)})

Substituting
:math:`z(\theta^{(N-1)}) = -\frac{\partial}{\partial \theta^{(N-1)}}\ln
p(x_N | \theta^{(N-1)})` gives sequential gradient ascent on the
log-likelihood:

.. math:: \theta^{(N)} = \theta^{(N-1)} + a_{N-1} \frac{\partial}{\partial \theta^{(N-1)}} \ln p(x_N | \theta^{(N-1)})

where :math:`z(\theta^{(N-1)})` is an observed value of :math:`z` when
:math:`\theta` takes the value :math:`\theta^{(N-1)}`, and the
coefficients :math:`\{a_N\}` satisfy:

-  :math:`\lim_{N \rightarrow \infty} a_N = 0`

-  :math:`\sum_{N=1}^{\infty} a_N = \infty`

-  :math:`\sum_{N=1}^{\infty} a_N^2 < \infty`

Under these conditions the sequence converges to the root
:math:`\theta^*` with probability one.

Example (Gaussian Mean): For the mean of a Gaussian distribution with
known variance :math:`\sigma^2`, :math:`\theta^{(N)}` is
:math:`\mu_{ML}^{(N)}`, and the random variable :math:`z` is given by:

.. math::

   z = - \frac{\partial}{\partial \mu_{ML}} \ln p(x | \mu_{ML}, \sigma^2) =
   -\frac{1}{\sigma^2} (x - \mu_{ML})

Choosing the coefficients :math:`a_{N-1} = \sigma^2 / N` we obtain

.. math:: \mu_{ML}^{(N)} = \mu_{ML}^{(N-1)} + \frac{1}{N} (x_N - \mu_{ML}^{(N-1)})

which is exactly the sequential formula derived before.

General likelihood estimation algorithm
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A general recipe for maximum likelihood with a model
:math:`p(x|\theta )`:

1. Write the *negative log-likelihood*
   :math:`NLL(\theta) = -\sum_{i=1}^N \ln p(x_i|
   \theta )`

2. If :math:`\nabla NLL(\theta ) = 0` can be solved, use the *closed
   form*:

   -  Bernoulli: :math:`\mu_{ML} = m/N`
   -  Multinomial: :math:`\mu_{k, ML} = m_K/N`
   -  Gaussian:
      :math:`\mu_{ML} = \bar{x},\ \sigma_{ML}^2 = \frac{1}{N} \sum_i (x_i -
      \bar{x})^2`

3. Otherwise, minimise :math:`NLL` *numerically*, with various methods
   (gradient descent, Newton, BGFS). For instance, the shape parameter
   of the Gamma distribution has no closed form.

Example: unknown mean
^^^^^^^^^^^^^^^^^^^^^

Assume :math:`\sigma^2` is known, we consider the task of inferring the
mean :math:`\mu` given a set of :math:`N` i.i.d. observations
:math:`x = \{ x_1, ..., x_N \}`. The likelihood function is:

.. math::

   p(x|\mu ) = \prod_{i=1}^N p(x_1 | \mu ) = \frac{1}{(2\pi \sigma^2)^{N/2}}
   exp(-\frac{1}{2\sigma^2} \sum_{i=1}^N (x_i - \mu )^2)

This is a Gaussian shape as a function of :math:`\mu` (but not a
distribution over :math:`\mu`). The conjugate prior is therefore a
Gaussian over :math:`\mu`:

.. math:: p(\mu ) = N(\mu | \mu_0, \sigma_0^2)

which gives the posterior :math:`p(\mu | x ) \propto x(x | \mu ) p(x)`.

By completing the square in the exponent, and with :math:`\mu =
\frac{1}{N}\sum_{i=0}^N x_i` we obtain:

.. math:: p(\mu | x) = N(\mu | \mu_N, \sigma^2_N)

where:

.. math:: \mu_N = \frac{\sigma^2}{N \sigma^2_0 + \sigma^2} \mu_0 + \frac{N \sigma_0^2}{N\sigma^2 + \sigma^2} \mu_{ML} \qquad \mu_{ML} = \frac{1}{N}\sum_{i=1}^{N}x_i \qquad \frac{1}{\sigma_N^2} = \frac{1}{\sigma_N^2} + \frac{N}{\sigma^2}

So the posterior mean is a compromise between the prior mean
:math:`\mu_0` and the maximum likelihood solution :math:`\mu_{ML}`. We
also see that each observation increases the precision of the posterior
by :math:`1/\sigma^2`.

The posterior after :math:`N-1` observations become the prior when we
observe the :math:`N`-th value:

.. math::

   p(\mu | x) \propto p(\mu)p(x | \mu ) = [p(\mu)\prod_{i=1}^{N-1}p(x_i | \mu)]
   p(x_N | \mu)

.. math:: \propto N(\mu | \mu_{N-1}, \sigma_{N-1}^2)p(x_N|\mu )

Example: Unknown precision
^^^^^^^^^^^^^^^^^^^^^^^^^^

Let us now assume that :math:`\mu` is known, and infer the *precision*
:math:`\lambda =
\frac{1}{\sigma^2}`. The likelihood function for :math:`\lambda` is:

.. math:: p(x | \lambda ) = \prod_{i=1}^N N(x_i | \mu, \lambda^{-1}) \propto^{N/2} exp(-\frac{\lambda }{ 2} \sum_{i=1}^N (x_i - \mu)^2)

As a function of :math:`\lambda` this has the shape of a *gamma
distribution*:

.. math::

   Gam(\lambda | a, b) = \frac{1}{\Gamma (a)} b^a \lambda^{a-1} e^{-b\lambda}
   \qquad \mathbb{E}[ \lambda ] = \frac{a}{b} \qquad \mathbb{V}ar[\lambda] =
   \frac{a}{b^2}

Combining a gamma prior :math:`Gam(\lambda | a_0, b_0)` with the
likelihood function for :math:`\lambda` we obtain:

.. math::

   p(\gamma | x) \propto \lambda^{a_0 - 1} \lambda^{N/2} exp (-b_0 \lambda -
   \frac{\lambda}{2} \sum_{i=1}^N (x_i - \mu)^2)

This is again a gamma distribution, :math:`Gam(\lambda | a_N, b_N)`
with:

.. math::

   a_N = a_0 + N / 2 \qquad b_N = b_0 + \frac{1}{2} \sum_{i=1}^N (x_i - \mu)^2 =
   b_0 + \frac{N}{2} \sigma_{ML}^2

Exercise: Unknown Mean and Precision
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If both :math:`\mu` and :math:`\lambda` are unknown, the joint
likelihood function is:

.. math::

   p(x | \mu, \lambda ) = \prod_{i=1}^N
   (\frac{\lambda}{2\pi})^{1/2}exp(-\frac{\lambda}{2}(x_i - \mu)^2)

.. math::

   \propto [\lambda^{1/2}exp(-\frac{\lambda \mu^2}{2})]^N exp(\lambda \mu
   \sum_{i=1}^N x_i - \frac{\lambda}{2}\sum_{i=1}^N x_i^2)

We need a prior with the same functional dependence on :math:`\mu` and
:math:`\lambda`. The *Gaussian-gamma* (or normal-gamma) distribution:

.. math:: p(\mu, \lambda) = N(\mu | \mu_0, (\beta \lambda)^{-1})Gam(\lambda | a, b)

Multivariate Conjugate Priors
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For a D-dimensional Gaussian :math:`N(x | \mu, \Lambda^{-1})`:

-  :math:`\mu` unknown, :math:`\Lambda` is known: the conjugate prior
   :math:`p(\mu)` is a Gaussian

-  :math:`\Lambda` is unknown, :math:`\mu` is known: the conjugate prior
   :math:`p(\Lambda)` is a Wishart distribution

   .. math:: W(\Lambda | W, \nu) = B | \Lambda |^{(\nu - D - 1) / 2} exp(-\frac{1}{2}Tr(W^{-1}\Lambda))

   where :math:`\nu` is the number of degree of freedom, :math:`W` is a
   :math:`D \times D` scale matrix and :math:`B` a normalisation
   constant.

-  :math:`\mu` and :math:`\Lambda` both unknown: the conjugate prior is
   the Gaussian-Wishart distribution:

   .. math:: p(\mu, \Lambda | \mu_0, \beta, W, \nu) = N(\mu | \mu_0, (\beta \Lambda)^{-1}) W(\Lambda | W, \nu)

Student’s t-Distribution
~~~~~~~~~~~~~~~~~~~~~~~~

If we have a univariate Gaussian :math:`N(x | \mu, \tau^{-1})` together
with a gamma prior :math:`Gam(\tau | a, b)` over its precision, and we
integrate out the precision, we obtain the marginal distribution of
:math:`x`:

.. math::

   p(x | \mu, a, b) = \int_{0}^{\infty } N(x | \mu, \tau^{-1}) Gam(\tau | a, b)
   d\tau = 

.. math::

   = \frac{\Gamma(\frac{\nu + 1}{2})}{\sqrt{\pi \nu} \Gamma (\frac{\nu}{2})}
   \sqrt{\lambda}[ 1 + \frac{\lambda (x - \mu)^2}{\nu} ]^{-\frac{\nu + 1}{2}} =
   St(x | \mu, \lambda, \nu)

where :math:`\nu = 2a` (the *degrees of freedom*) and
:math:`\lambda = a / b` (the precision of the t-distribution). This is
essentially an infinite mixture of Gaussians with the same mean and
different precisions. For :math:`\nu = 1` it is the *Cauchy*
distribution; for :math:`\nu \rightarrow \infty` it becomes
:math:`N(x | \mu, \lambda^{-1})`

Informally, with the t-Distribution we handle better the outliers: they
do not affect dramatically the variance. For a small sample size, the
tails are heavier meaning that there is more uncertainty: estimation
introduces uncertainty (!!!). As the sample size increases, the
t-Distribution converges to a Normal distribution.

If you know the standard deviation, use the Gaussian. If you are
estimating the standard deviation, use the Student’s T distribution,
unless your sample size if more than 30.

Estimating the paramiters of a t-Distribution
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

We are now interested in estimating the parameters of a t-Distribution.
There is *no closed form*. Setting the derivatives of the log-likelihood
to zero gives:

.. math:: \mu = \frac{\sum_i w_i x_i}{\sum_i w_i}

.. math:: \lambda^{-1} = \frac{1}{N} \sum_i w_i (x_i - \mu )^2

with: :math:`w_i = \frac{\nu + 1}{\nu + \lambda (x_i - \mu )^2}`. But
the weights :math:`w_i` depend on :math:`\mu` and :math:`\lambda`
themselves.

Iteratively reweithted estimation, for fixed :math:`\nu`:

1. Start from :math:`\mu = median(x)` and :math:`\lambda^{-1} =` sample
   variance

2. Compute the weights :math:`w_i`, then update :math:`\mu` (weighted
   mean) and :math:`\lambda^{-1}`; repeat until convergence

The D-dimensional case is:

.. math::

   St(x | \mu, \Lambda , \nu) = \frac{\Gamma(D/2 + \nu / 2)}{\Gamma(\nu / 2)}
   \frac{|\Lambda |^{1/2}}{(\pi \nu)^{D/2}} [1 + \frac{\Delta^2}{\nu}]^{-D/2 - \nu
   /2}

where :math:`\Delta^2 = (x - \mu)^T \Lambda (x-\mu)` is the squared
Mahalanobis distance.

Properties:

-  :math:`\mathbb{E}[x] = \mu`, if :math:`\nu > 1`

-  :math:`\mathbb{C}ov[c] = \frac{\nu}{\nu - 2} \Lambda^{-1}`, if
   :math:`\nu > 2`

-  :math:`mode[x] = \mu`

Beyond the Gaussian
~~~~~~~~~~~~~~~~~~~

Periodic variables
^^^^^^^^^^^^^^^^^^

Sometimes we need to model data with a periodic behaviour, such as when
days and hours are variables in the problem. Such quantities are
naturally represented by *angular* (polar) coordinates
:math:`0 \le \theta < 2\pi`. Consider the problem of evaluating the mean
of a set of observations :math:`D = \{\theta_1, ..., \theta_N\}`
(measured in radians). The simple average
:math:`\frac{1}{N}\sum_{i=1}^N \theta_i` is strongly coordinate
dependent so it does not work.

Each :math:`\theta_i` can be represented as a point on the unit circle,
i.e. a two-dimensional unit vector:

.. math:: x_i = (\cos \theta_i, \sin \theta_i )

and we can compute the mean as
:math:`\bar{x} = \frac{1}{N} \sum_{i=1}^N x_i`.

Writing
:math:`\bar{x} = (\bar{r} \cos \bar{\theta}, \bar{r} \sin \bar{\theta})`
we have:

.. math::

   \bar{r} \cos \bar{\theta} = \frac{1}{N} \sum_{i=1}^N \cos \theta_i \qquad
   \bar{r} \sin \bar{\theta} = \frac{1}{N} \sum_{i=1}^N \sin \theta_i

Since :math:`\tan \theta = \frac{\sin \theta}{\cos \theta}`, we obtain:

.. math::

   \bar{\theta} = tan^{-1} \{ \frac{\sum_{i=1}^N \sin \theta_i}{\sum_{i=1}^N \cos
   \theta_i} \}

which does not depend on the choice of origin.

Von Mises Distribution
^^^^^^^^^^^^^^^^^^^^^^

The *von Mises distribution* is the periodic generalisation of the
Gaussian distribution. By convention, we consider distributions
:math:`p(\theta)` with period :math:`2\pi`:

.. math::

   \forall \theta: p(\theta) \ge 0, \qquad \int_0^{2\pi} p(\theta) d\theta = 1
   \qquad \forall \theta: p(\theta) = p(\theta + 2\pi)

Consider a Gaussian distribution over two variables
:math:`x = (x_1, x_2)` with mean :math:`\mu = (\mu_1, \mu_2)` and
covariance matrix :math:`\Sigma = \sigma^2 I`:

.. math::

   p(x_1, x_2) = \frac{1}{2\pi \sigma^2} exp(-\frac{(x_1 - \mu_1)^2 + (x_2 -
   \mu_2)^2}{2 \sigma^2})

Transform from Cartesian coordinates :math:`(x_1, x_2)` to polar
coordinates :math:`(r,
\theta )`, and similarly for the mean:

.. math::

   x_1 = r \cos \theta,\qquad x_2 = r \sin \theta \qquad \mu_1 = t_0 \cos
   \theta_0 \qquad \mu_2 = r_0 \sin \theta_0

Conditioning on the unit circle :math:`(r=1)`, the exponent of the
Gaussian becomes:

.. math::

   -\frac{1}{2\sigma^2} \{ (\cos \theta - r_0 \cos \theta_0)^2 + (\sin \theta -
   r_0 \sin \theta_0)^2 \}

.. math::

    = -\frac{1}{2\sigma^2} \{1 + r_0^2 - 2r_0 \cos \theta
   \cos \theta_0 - 2 r_0 \sin \theta \sin \theta_0\}

.. math::  = \frac{r_0}{\sigma_2} \cos(\theta - \theta_0) + const

Defining :math:`m = r_0 / \sigma^2`, the *von Mises distribution*, or
*circular normal*, is:

.. math::

   p(\theta | \theta_0, m) = \frac{1}{2 \pi I_0 (m)} exp(m \cos (\theta -
   \theta_0))

where:

-  :math:`\theta_0` is the mean of the distribution

-  :math:`m` is the *concentration parameter* (the analogue of the
   inverse variance of a Gaussian)

-  :math:`I_0(m)` is the zeroth-order modified Bessel function of the
   first kind

.. math:: I_0(m) = \frac{1}{2\pi} \int_0^{2\pi} exp(m \cos \theta) d\theta

The log likelihood function is:

.. math::

   \ln p(D | \theta_0, m) = -N \ln (2\pi) - N \ln I_0(m) + m\sum_{i=1}^N \cos
   (\theta_i - \theta_0)

Setting the derivative with respect to :math:`\theta_0` equal to zero
gives:

.. math:: \sum_{i=1}^N \sin (\theta_i - \theta_0) = 0

Using :math:`sin(\alpha - \beta) = \sin \alpha \cos \beta \sin \beta`:

.. math:: \sum_{i=1}^N \sin(\theta_i - \theta_0) = 0

.. math::

   \Rightarrow \sum_{i=1}^N (\cos \theta_0 \sin \theta_i - \cos \theta_i \sin
   \theta_0) = 0

.. math::

   \Rightarrow \cos \theta_0 (\sum_{i=1}^N \sin \theta_i) = \sin \theta_0
   (\sum_{i=1}^N \cos \theta_i)

.. math::

   \Rightarrow \theta_0^{ML} = \tan^{-1} \{ \frac{\sum_i \sin \theta_i}{\sum_i \cos
   \theta_i} \}

Which is the same result as the mean of the observations viewed as unit
vectors.

Maximising with respect to :math:`m`, and using
:math:`I_0'(m) = I_1(m)`, we obtain:

.. math:: A(m_{ML}) = \frac{1}{N} \sum_{i=1}^N \cos (\theta_i - \theta_0^{ML})

where :math:`A(m) = \frac{I_1 (m)}{I_0 (m)}`. The right-hand side can be
written as:

.. math::

   A(m_{ML}) = (\frac{1}{N}\sum_{i=1}^N \cos \theta_i) \cos \theta_0^{ML} +
   (\frac{1}{N} \sum_{i=1}^N \sin \theta_i) \sin \theta_0^{ML}

The function :math:`A(m)` can be inverted numerically to obtain
:math:`m_{ML}`.

Mixtures of Gaussians
^^^^^^^^^^^^^^^^^^^^^

A single Gaussian cannot capture *moltimodal* data. A linear
superposition of :math:`K` Gaussians can:

.. math:: p(x) = \sum_{k=1}^K \pi_k N(x | \mu_k, \Sigma_k)

where the *mixing coefficients* satisfy :math:`0 \le \pi_k \le 1` and
:math:`\sum_k \pi_k =
1`.

We do not have a closed form, but we can use some iterative algorithms
(*EM algorithm*). For example, if we have 1000 response times of a web
service behind a cache, were most requests are hits (fast) and the
others are misses (slow), we can model this with a mixture of gaussians.

A problem that arises is to decide which gaussian component produced a
certain event. To work this out, think of a hidden choice :math:`k` with
prior :math:`p(k) = \pi_k`. By bayes’ theorem, the posterior of compenet
:math:`k` given :math:`x` is its responsibility:

.. math::

   \gamma_k (x) = p(k | x) = \frac{\pi_k N(x | \mu_k, \sigma^2_k)}{\sum_{j=1}^K
   \pi_j N(x | \mu_j, sigma^2_j)}

The log-likelihood is:

.. math::

   \ln p(x | \pi, \mu, \sigma) = \sum_{n=1}^N \ln \sum_{k=1}^K \pi_K N(x_n |
   \mu_k, \sigma^2_k)

but this has no closed form. But if we knew the responsibilities
:math:`\gamma_{nk} =
\gamma_k (x_n)`, each component would be a weighted Gaussian NL problem.
The Expectation-Maximization (EM) algorithm would look like this:

1. E-step: compute :math:`\gamma_{nk}` with the current parameteres

2. M-step: with :math:`N_k = \sum_n \gamma_{nk}` (the effective number
   of points of component :math:`k`)

.. math::

   \pi_k = \frac{N_k}{N} \qquad \mu_k = \frac{1}{N_k} \sum_n \gamma_{nk} x_n
   \qquad \sigma^2_k = \frac{1}{N_k} \sum_n \gamma_{nk} (x_n - \mu_k)^2

3. Repeat until the log-likelihood stops increasing (as for the
   t-distribution weight)

The maximum likelihood always grows with :math:`K` (a mixture with
:math:`K` components can mimic one with :math:`K-1`). For this reason,
we need to penalise the number of parameters :math:`P(3K - 1\ in\ 1D)`
such that the lowest value wins.

.. math:: BIC = -2\ln p(x | \theta_{ML}) + P \ln N
