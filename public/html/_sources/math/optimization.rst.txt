Optimization
============

In this text we will delve into the realm of optimization and in
particular we will look at the *Lagrange dual function*. I will be using
the book “Convex Optimization” by Stephen Boyd and Lieven Vandenberghe
as my reference.

Optimization problems
~~~~~~~~~~~~~~~~~~~~~

A mathematical optimization problem, or just *optimization problem*, has
the form:

.. math:: minimize\ f_0(x)

subject to:

.. math:: f_i(x)\le b_i,\ i=1, ..., m

.. math:: h_i(x) = 0,\ i=1, ..., p

Here the vector :math:`x=(x_1, ..., x_n)` is the optimization variable
of the problem, the function
:math:`f_0: \mathbb{R}^n \rightarrow \mathbb{R}` is the objective
function, the functions
:math:`f_i, h_i: \mathbb{R}^n \rightarrow \mathbb{R},\ i=1,
..., m` are the constraint functions, and the constants
:math:`b_i, ..., b_m` are the limits, or bounds, of the constraints. A
vector :math:`x*` is called optimal, or a solution of the problem, if it
has the smallest objective value among all vectors that satisfy the
constraints.

The optimal value :math:`x*` of the above problem, also referred to as
:math:`p*`, is defined as:

.. math::

   x* = inf\{ f_0(x) | f_i(x) \le 0,\ i=1, ..., m,\ h_i(x)=0,\ i=1,
   ..., p \}

The optimal value for a maximization problem would be the greater value
instead.

The types of optimization problems can be divided into:

-  *linear programming* where the objective and all constraint functions
   are linear meaning they satisfy the equality
   :math:`f_i(\alpha x+ \beta y) = \alpha f(x)
   + \beta f(y)` for all :math:`x, y \in \mathbb{R}^n` and all
   :math:`\alpha, \beta \in
   \mathbb{R}`. There is no simple analytical formula for the solution
   of a linear program, but there are a variety of very effective
   methods including Dantzig’s simplex method and interior-point
   methods.

-  *convex optimization* where the objective and constraint functions
   are convex meaning they satisfy the equation
   :math:`f_i(\alpha x+ \beta y) \le \alpha f(x) +
   \beta f(y)` for all :math:`x, y \in \mathbb{R}^n` and all
   :math:`\alpha , \beta \in
   \mathbb{R},\ \alpha + \beta = 1, \alpha \ge 0, \beta \ge 0`. We say a
   function :math:`f` is *concave* if :math:`-f` is convex. If just the
   objective function is convex but not the constraints, the problem is
   called *quasiconvex*. Similar to linear programming, in general there
   is no analytical formula for solving these problems, but there are
   effective methods to do so like interior-point methods. Fortunately,
   those are quite efficient for computers and we are able to solve them
   quickly.

-  *non linear optimization* for problems with non linear objective or
   constraints which further divides into *local* optimization (finding
   a local best solution) or *global* optimization which is usually
   slower in terms of computation time. There is no general efficient
   solution.

The Lagrangian
~~~~~~~~~~~~~~

Consider a minimization problem as defined above, we assume the domain
:math:`D=\prod_{i=1}^m dom(f_i) \cap \prod_{i=1}^p dom(h_i)` is non
empty and denote the optimal value by :math:`p*`.

The idea is to account for the constraints by augmenting the objective
function with a weighted sum of the constraints. We define the
*Lagrangian*
:math:`L:\ \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}^p
\rightarrow \mathbb{R}` as:

.. math::

   L(x, \lambda, \nu) = f_0(x) + \sum_{i=1}^m \lambda_i f_i(x) +
   \sum_{i=1}^p \nu_i h_i(x)

We refer to :math:`\lambda_i` as the *Lagrange multiplier* associated
with the i-th inequality constraint :math:`f_i\le 0` and :math:`\nu_i`
as the Lagrange multiplier associated with the i-th equality constraint
:math:`h_i(x)=0`. The vectors :math:`\lambda` and :math:`\nu` are called
the dual variables or Lagrange multiplier vectors associated with the
problem.

We define the *Lagrange dual function* :math:`g: \mathbb{R}^m \times
\mathbb{R}^p \rightarrow \mathbb{R}` as the minimum value of the
Lagrangian over :math:`x` associated to the previous problem: for
:math:`\lambda
\in \mathbb{R}^n,\ \nu \in \mathbb{R}^p`,

.. math::

   g(\lambda , \nu) = inf_{x\in D} L(x, \lambda , \nu ) = inf_{x\in
   D}(f_0(x) + \sum_{i=1}^m \lambda_i f_i(x) + \sum_{i=1}^p \nu_i
   h_i(x))

It is easy to see that :math:`g(\lambda , \nu)` is the lower bound of
the optimal value :math:`p*`, in fact the sum of :math:`f_i(x)` is
negative and the sum of :math:`h_i(x)` is zero for valid solutions,
hence we are subtracting from :math:`f_0(x)` and we are looking for the
vectors :math:`\lambda` and :math:`\nu` that give the smaller valid
value (or the greater subtraction), which is the lower bound.

The dual problem
~~~~~~~~~~~~~~~~

We showed that :math:`g(\lambda , \nu)` is the lower bound of the
optimal value :math:`p*`. But to find the optimal value we need to find
the highest lower bound. Hence, we need to maximize the dual function,
meaning we need to solve the problem:

.. math:: maximize g(\lambda , \nu)

subject to:

.. math:: \lambda \ge 0

This problem is called the Lagrange dual problem associated with the
original minimization problem. We refer to :math:`(\lambda *, \nu *)` as
dual optimal or optimal Lagrange multipliers if they are optimal for the
problem.

The Lagrange dual problem is a *convex optimization problem*, since the
objective to be maximized is concave (because “the dual function is the
point-wise infium of a family of affine functions”, gl) and the
constraint is convex (indeed the constraint :math:`f(x) < \lambda_i` has
function :math:`f(x)=0` which satisfies the definition of convex). This
is always the case whether or not the original problem (sometimes
referred to as primal problem) is convex.

Convex optimization problems
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Let’s now consider convex optimization problems. A fundamental property
of convex optimization problems is that any locally optimal point is
also globally optimal, this can be proven my contradiction.

The convex optimization problem is called a quadratic program if the
objective function is convex and quadratic, and the constraint functions
are affine (linear). A quadratic program can be expressed in the form:

.. math:: minimize\ \frac{1}{2}x^TPx + q^Tx+r

subject to:

.. math:: Gx \le h

.. math:: Ax=b

where :math:`P` is a symmetric positive matrix where :math:`x^TPx` is
always positive.

There are many techniques to solve these kind of problems. If the
problem is unconstrained, you can use backtracking (move in steps and
reduce the step size incrementally), gradient descent, steepest descent
or newton’s method. If it is also very simple, you can calculate the
first and second derivatives and equal them to 0. In equality
constrained problems you can use more sophisticated versions of the
Newton step or using barriers. In general, you can use the
interior-point method.

Multi variable optimization
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The *derivative* of :math:`f: \mathbb{R} \rightarrow \mathbb{R}` at
:math:`w` (when the limit exists) is the slope of the tangent to the
graph of :math:`f` at :math:`w`\ ”

.. math:: f'(w) = \frac{df}{dw}(w) = \lim_{h\rightarrow 0} \frac{f(w+h) - f(w)}{h}

Where if :math:`f'(w) > 0` then :math:`f` increases mobing right and if
:math:`f'(w) < 0` then :math:`f` decreases: the sign of :math:`f'` tells
us which way is *downhill*. At a minimum (or maximum) :math:`w^*` in the
interior of the domain, :math:`f'(w^*) = 0` implies that :math:`w^*` is
a *stationary point*. The second derivative test tells us if :math:`w^*`
is a local minimum :math:`f'(w^*) = 0 \land f''(w^*) > 0` or maximum
:math:`f'(w^*) = 0 \land f''(w^*)
< 0`. If we follow the tangent line of the curve, which we can find via
its derivative (or a *gradient* in a multi-variable function), we arrive
at a local minimum from the starting point.

The *partial derivative* of :math:`f` with respect to :math:`w_i` is the
derivative obtained by varying :math:`w_i` only, keeping all the other
variables fixed (:math:`e_i` is the :math:`i`-th unit vector):

.. math::

   \frac{\partial f}{\partial w_i} (w) = \lim_{h\rightarrow 0} \frac{f(w_1, ...,
   w_i + h, ..., w_D) - f(w)}{h} = \lim_{h \rightarrow 0} \frac{f(w+he_i) -
   f(w)}{h}

For exmple, let :math:`f(w_1, w_2) = w_1^2 + w_1w_2 + w_2^2 - 3w_1`,
then treating the other variables as a constant:

.. math:: \frac{\partial f}{\partial w_1} = 2w_1 + w_2 - 3

.. math:: \frac{\partial f}{\partial w_2} = w_1 + 2 w_2

The *gradient* of :math:`f` at :math:`w` is the vector of its partial
derivatives”

.. math:: \nabla f(w) = (\frac{\partial f}{\partial w_1} (w), ..., \frac{\partial f}{\partial w_D} (w_D))^T

The rate of change of :math:`f` along a unit direction :math:`u` (also
called the *symplex* direction) is the *directional derivative*
:math:`\nabla f(w)^T u = ||\nabla
f(w)||\cos \theta`. The gradient points in the direction of steepest
descent. :math:`\nabla f(w)` is orthogonal to the contour line (level
set) of :math:`f` through :math:`w`.

For :math:`f(w_1, w_2) = w_1^2 + w_1w_2 + w_2^2 - 3w_1`, setting the
gradient to zero gives a system of equations:

.. math::


   \begin{cases}
   2 w_1 + w_2 = 3 \\
   w_1 + 2 w_2 = 0
   \end{cases}

In general, for a quadratic :math:`f` the stationary point solves a
*linear* system. For most loss functions, :math:`\nabla f=0` has no
closed form (we don’t know it exactly), so we need an iterative
technique.

The *Hessian* of :math:`f` is the :math:`D \times D` matrix of its
second partial derivatives,
:math:`H_{ij} = \frac{\partial^2 f}{\partial w_i \partial w_j}`
(symmetric for smooth :math:`f`), where :math:`D` is the number of
dimensions i.e. the number of variables accepted by :math:`f`.

At a stationary point :math:`w^*`, generalising the test on :math:`f''`:

-  all eigenvalues of :math:`H` positive (:math:`H` positive definite)
   implies a local *minimum*

-  all eigenvalues negative implies a local *maximum*

-  eigenvalues of both signs implies a *saddle point* (a minimum along
   some directions, a maximum along others)

Given data :math:`\{(x_n, t_n)\}_{n=1}^N`, fit the line
:math:`y(x) = w_0 + w_1 x` by minimising:

.. math:: E(w_0, w_1) = \frac{1}{2} \sum_{n=1}^N (w_0 + w_1 x_n - t_n)^2

We can find the partial derivatives of this and create a system of
equations:

.. math:: \frac{\partial E}{\partial w_0} = \sum_{n=1}^N (w_0 + w_1 x_n - t_n)

.. math:: \frac{\partial E}{\partial w_1} = \sum_{n=1}^N (w_0 + w_1 x_n - t_n)x_n

To walk downhill, we repeatedly take a small step in the direction of
steepest descent, :math:`- \nabla f`.

.. math:: w_{t+1} = w_t - \eta \nabla f(w_i)

where :math:`\eta > 0` is the *learning rate*. The bigger the learning
rate, the bigger the jumps. The iterative loop can stop when some
criterios is met, :math:`||\nabla f(w_t)|| < \epsilon`.

If we don’t have a closed form of the error function, we can estimate
the derivative without using the limit:

.. math:: f'(w) \approx \frac{f(w+h) - f(w)}{h}

Polynomial Curve Fitting
~~~~~~~~~~~~~~~~~~~~~~~~

Given a function :math:`f`, the derivative :math:`f'(x)` tells us the
slope of :math:`f` at :math:`x`, that is, the direction of steepest
increase. For a multivariate function :math:`f(w)`, the gradient
:math:`\nabla f(w)` is the vector of partial derivatives. At a minimum,
:math:`\nabla f(w^*)=0`.

Given data points :math:`\{(x_n, t_n)\}_{n=1}^N`, fit a polynomial of
order :math:`M`:

.. math:: y(x, w) = w_0 + w_1 x + w_2 x^2 + ... + w_M x^M = \sum_{j=0}^M w_j x^j

Error function (sum of squares):

.. math:: E(w) = \frac{1}{2}\sum_{n=1}^N (y(x_n, w) - t_n)^2

To minimize this error function we can use the gradient descent
approach, where:

.. math:: w_{t+1} = w_t - \delta \nabla f(w_t)

:math:`\delta` is the learning rate. Iterating this finds :math:`w` that
minimise :math:`E(w)`.
