Linear Algebra
==============

Linear algebra is the study of vectors and certain rules to manipulate
vectors. These notes are based on the book "Matrix Analysis and Applied Linear
Algebra" by Carl D. Meyer.

Systems of linear equations
^^^^^^^^^^^^^^^^^^^^^^^^^^^

We start our discussion by studying systems of linear equations. The problem is
to calculate, if possible, a common solution for a system of `m` linear
algebraic equations of `n` unknowns

.. math:: a_{11}x_1 + a_{12} x_2 + ... + a_{1n}x_n = b_1
.. math:: a_{21}x_1 + a_{22} x_2 + ... + a_{2n}x_n = b_2
.. math:: ...
.. math:: a_{m1}x_1 + a_{m2} x_2 + ... + a_{mn}x_n = b_m

Such systems of equations can have three distinct possibilities for the set of
solutions:

* Unique solution: there is one and only one set of values for the :math:`x_i`'s
  that satisfies all equations simultaneously

* No solution: there is no set of values for the :math:`x_i`'s that satisfies
  all equations simultaneously

* Infinitely many solutions: there are infinitely many different sets of values
  for the :math:`x_i`'s that satisfy all equations simultaneously

If we take the system as a list of rows :math:`E_1, E_2, ..., E_m`, we can apply
three elementary operations that result in an equivalent system:

* Interchange the :math:`i^{th}` and :math:`j^{th}` equations

* Replace the :math:`i^{th}` equation by a nonzero multiple of itself

* Replace the :math:`j^{th}` equation by a combination of itself plus a multiple
  of the :math:`i^{th}` equation

For a *square system*, that is a system with `n` equations and `n` unknowns
there is a unique solution. A possible algorithm for solving these types of
systems is called Gaussian elimination: at each step, we take the non zero item
at the left of a row, called the *pivot position*, and eliminate all terms below
using the three elementary positions; then move to the next row and one to the
right to find the next pivot (thereby creating a diagonal staircase of non-zero
values, also known as *triangularization*); at the end, you can substitute from
the last row to its previous to find all variables, known as *back
substitution*.

We can represent a system of equations with a matrix. A matrix have *size*
:math:`m \times n` meaning that it has `m` rows and `n` columns. Whenever `m=n`,
the matrix is called a *square matrix*, otherwise it is said to be
*rectangular*. Matrices consisting of a single row or single column are called
*row vectors* or *column vectors* respectively.

An :math:`m \times n` matrix `E` with rows :math:`E_{i*}` and columns
:math:`E_{*j}` is said to be in *row echelon form* provided the following two
conditions hold:

* If :math:`E_{i*}` consists entirely of zeros, then all rows below
  :math:`E_{*j}` are also entirely zero; i.e., all zero rows are at the bottom

* If the first nonzero entry in :math:`E_{i*}` lies in the :math:`j^{th}`
  position, then all entries below the :math:`i^{th}` position in columns
  :math:`E_{*1}, E_{*2}, ..., E_{*j}` are zero.

Suppose :math:`A_{m \times n}` is reduced by row operations to an echelon form
`E`. The *rank* of `A` is defined to be the number of pivots, or of nonzero rows
in `E`, or of basic columns in `A`, where the *basic columns* of `A` are defined
to be those columns in `A` that contain the pivotal positions.

Let :math:`A_{m \times n}` be the coefficient matrix for a homogeneous (all
solutions of the equations are 0) system of `m` linear equations in `n`
unknowns, and `rank(A) = r`. The unknowns that correspond to the positions of
the basic columns (the pivotal positions) are called *basic variables*, and the
unknowns  corresponding to the positions of the nonbasic columns are called the
*free variables*. There are exactly `r` basic variables, and `n - r` free
variables. If `A` were non-homogeneous, then the system possesses an unique
solutions if and only if any of the following is true:

* `rank(A) = n`

* there are no free variables

* the associated homogeneous system possesses only the trivial solution

Matrices
^^^^^^^^

Matrix Definition
~~~~~~~~~~~~~~~~~

Let :math:`m, n \in \mathbb{N}`, a real-valued :math:`(m, n)` *matrix*
:math:`A` is an :math:`m \cdot n` tuple of elements
:math:`a_{ij},\ i=1, ..., m,\ j=1, ..., n` which is ordered according to
a rectangular scheme consisting of :math:`m` rows and :math:`n` columns.

By convention, :math:`(1, n)`-matrices are called *rows* and
:math:`(m, 1)`-matrices are called *columns*.

:math:`\mathbb{R}^{m\times n}` is the set of all real-valued
:math:`(m, n)`-matrices.

Matrix addition
~~~~~~~~~~~~~~~

The sum of two matrices :math:`A \in \mathbb{R}^{m\times n}` is defined
as the element-wise sum.

If `A` and `B` are :math:`m \times n` matrices, the *sum* of `A` and `B` is
defined to be the :math:`m\times n` matrix `A+B` obtained by summing entries
elements-wise. That is:

.. math:: [A + B]_{ij} = [A]_{ij} + [B]_{ij}, for\ each\ i\ and\ j

For :math:`m \times n` matrices `A`, `B` and `C`, the following properties hold:

* Closure property: :math:`A+B` is again an :math:`m\times n` matrix

* Associative property: :math:`(A+B) + C = A + (B +C)`

* Commutative property: :math:`A + B = B + A`

* Additive identity: The :math:`m\times n` matrix `0` consisting of all zeros has
  the property that `A + 0 = A`

* Additive inverse: The :math:`m\times n` matrix :math:`(-A)` has the property
  that :math:`A + (- A) = 0`

Scalar multiplication
~~~~~~~~~~~~~~~~~~~~~

The product of a scalar :math:`\alpha` times a matrix `A`, dented by
:math:`\alpha A`, is defined ti be the matrix obtained by multiplying each entry
of `A` by :math:`\alpha`. That is, :math:`[\alpha A]_{ij} = \alpha [A]_{ij}` for
each `i` and `j`.

For :math:`m\times n` matrices `A` and `B` and for scalars :math:`\alpha` and
:math:`\beta`, the following properties hold:

* Closure property: :math:`\alpha A` is again an :math:`m\times n` matrix

* Associative property: :math:`(\alpha \beta) A = \alpha (\beta A)`

* Distributive property: :math:`\alpha(A + B) = \alpha A + \alpha B`,
  :math:`(\alpha + \beta)A = \alpha A + \beta A`

* Identity property: :math:`1 A = A`

Matrix multiplication
~~~~~~~~~~~~~~~~~~~~~

For matrices :math:`A\in \mathbb{R}^{m\times n}`,
:math:`B\in \mathbb{R}^{n\times k}`, the elements :math:`c_{ij}` of the
product :math:`C = AB \in \mathbb{R}^{m\times k}` are computed as:

.. math:: c_{ij} = \sum_{l=1}^n a_{il}b_{lj} \qquad i=1, ..., m \qquad j=1, ..., k

Identity matrix
~~~~~~~~~~~~~~~

In :math:`\mathbb{R}^{n\times n}`, we define the *identity matrix* as
the :math:`n\times
n`-matrix containing 1 on the diagonal and 0 everywhere else.

Properties
~~~~~~~~~~

Here are some properties of matrices:

-  associativity:
   :math:`\forall A \in \mathbb{R}^{m\times n},B\in \mathbb{R}^{n\times p}, C\in \mathbb{R}^{p\times q}`:

   .. math:: (AB)C = A(BC)

-  distributivity:
   :math:`\forall A \in \mathbb{R}^{m\times n},B\in \mathbb{R}^{n\times p}, C\in \mathbb{R}^{p\times q}`:

   .. math:: (A+B)C = AC + BC

   .. math:: A(C+D) = AC + AD

-  Multiplication with the identity matrix:
   :math:`\forall A \in \mathbb{R}^{m\times n}`:

   .. math:: I_m A = AI_n = A

Inverse matrix
~~~~~~~~~~~~~~

Consider a square matrix :math:`A\in \mathbb{R}^{n\times n}`. Let matrix
:math:`B\in
\mathbb{R}^{n\times n}` have the property that :math:`AB = I_n = BA`.
:math:`B` is called the *inverse* of :math:`A` and is denoted by
:math:`A^{-1}`.

Transpose matrix
~~~~~~~~~~~~~~~~

For :math:`A\in \mathbb{R}^{m\times n}` the matrix
:math:`B\in \mathbb{R}^{n\times m}` with :math:`b_{ij} = a_{ji}` is
called the *transpose* of A. We write :math:`B = A^T`.

The *transpose* of :math:`A_{m\times n}` is defined to be the :math:`n\times m`
matrix :math:`A^T` obtained by interchanging rows and columns in `A`. More
precisely, if :math:`A = [a_{ij}]`, then :math:`[A^T]_{ij} = a_{ji}`.

For all matrices, :math:`(A^T)^T = A`.

Conjugate Transpose
~~~~~~~~~~~~~~~~~~~

For :math:`A = [a_{ij}]`, the *conjugate matrix* is defined to be :math:`\bar{A}
= [\bar{a}_{ij}]`, and the *conjugate transpose* of `A` is defined to be
:math:`\bar{A}^T = \bar{A^T}`, which is sometimes denoted with :math:`A^*`.

If `A` and `B` are two matrices of the same shape, and if :math:`\alpha` is a
scalar, then each of the following statements is true:

.. math:: (A + B)^T = A^T + B^T

.. math:: (A + B)^* = A^* + B^*

.. math:: (\alpha A)^T = \alpha A^T

.. math:: (\alpha A)^* = \bar{\alpha} A^*

Symmetric matrix
~~~~~~~~~~~~~~~~

A square matrix :math:`A\in \mathbb{R}^{n\times n}` is said to be *symmetric*
whenever :math:`A=A^T`.

Linearity
^^^^^^^^^

A `linear` function is a particular type of function that is characterized by
the following properties. Suppose that :math:`D` and :math:`R` are sets that
prossess and addition operation as well as a scalar multiplication operation,
i.e., a multiplication between scalars and set member. A function :math:`f` that
maps points :math:`D` to points in :math:`R` is said to be a `linear function`
whenever :math:`f` satisfies the conditions that:

.. math:: f(x + y) = f(x) + f(y)

and

.. math:: f(\alpha x) = \alpha f(x)

for every :math:`x` and :math:`y` in :math:`D` and for all scalars
:math:`\alpha`. These two conditions may be combined by saying that :math:`f` is
a linear function whenever:

.. math:: f(\alpha x + y) = \alpha f(x) + f(y)

for all scalars :math:`\alpha` and for all :math:`x, y \in D`.

In other words, linearity means that a function respects addition and scaling.
If you combine inputs first and then apply the function, you get the exact same
result as applying the function to each piece first and the combining the,.

An example of linear function is :math:`f(x) - ax`, an example of non linear
function is :math:`f(x) = \alpha x + \beta`. Translations of linear functions
are referred to as `affine functions`. Virtually all information concerning
affine functions can be derived from an understanding of linear functions.

In :math:`\mathbb{R}^3`, the surface described by a function of the form

.. math:: f(x_1, x_2) = \alpha_1 x_1 + \alpha_2 x_2

is a plane through the origin, and it is easy to verify that :math:`f` is a
linear function. Although we cannot visualize higher dimensions with our eyes,
it seems reasonable to suggest that a general linear function of the form

$$f(x_1, x_2, ..., x_n) = \alpha_1 x_1 + \alpha_2 x_2 + ... + \alpha_n x_n$$

somehow represents a "linear" or "flat" surface passing through the origin $0 =
(0, 0, ..., 0) \in \mathbb{R}^{n+1}$.

TODO: page 99

Vector Space
^^^^^^^^^^^^

A real-valued vector space :math:`V = (\mathcal{V}, +, \cdot)` is a set
:math:`\mathcal{V}` with two operations

.. math:: +: \mathcal{V} \times \mathcal{V} \to \mathcal{V}

.. math:: \cdot : \mathbb{R} \times \mathcal{V} \to \mathcal{V}

where

-  :math:`(\mathcal{V}, +)` is an Abelian group.

-  Distributivity:

   -  :math:`\forall \lambda \in \mathbb{R}, x,y \in \mathcal{V} : \lambda \cdot (x+y) =
      \lambda \cdot x + \lambda \cdot y`

   -  :math:`\forall \lambda,\psi \in \mathbb{R}, x \in \mathcal{V} : (\lambda+\psi)
      \cdot x = \lambda \cdot x + \psi \cdot x`

-  Associativity (outer operation):
   :math:`\forall \lambda,\psi \in \mathbb{R}, x \in
   \mathcal{V} : \lambda \cdot (\psi \cdot x) = (\lambda\psi) \cdot x`

-  Neutral element with respect to the outer operation:
   :math:`\forall x \in
   \mathcal{V} : 1 \cdot x = x`

The elements :math:`x \in V` are called vectors. The neutral element of
:math:`(\mathcal{V},
+)` is the zero vector :math:`0 = [0,\ldots,0]^\top`, and the inner
operation :math:`+` is called vector addition. The elements
:math:`\lambda \in \mathbb{R}` are called scalars and the outer
operation :math:`\cdot` is a multiplication by scalars.

Eigenvalues and Eigenvectors
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Let’s look at Eigenvalues and Eigenvectors now. I will use the great
book “Algebra Lineare” by Marco Abate as my reference. Eigenvectors are
an important theoretical and practical topic as they are used for some
tricks in unsupervised learning, and are often used as the preferred
axis for rotations or other transformations.

Let :math:`T: V\rightarrow V` be an endomorphism (a function that maps a
space onto itself) of a vector space :math:`V`. A vector
:math:`v_0 \ne 0` of :math:`V` is an eigenvector of :math:`T` with
respect to the *eigenvalue* :math:`\lambda` if:

.. math:: T(v_0)=\lambda v_0

The set of *eigenvalues* is called the *spectrum* of :math:`T`. If
:math:`\lambda \in \
spectrum(T)` then the set :math:`V_{\lambda}` is called *eigenspace* and
is defined as follows:

.. math:: V_{\lambda} = \{ v\in T\ \|\ T(v)=\lambda v \}

Notice that from the definition of eigenvalue follows:

.. math:: Tv_0 - \lambda v_0 = 0

.. math:: (T - \lambda I)v_0 = 0

Therefore :math:`T-\lambda I` is singular (non invertible), meaning that
its determinant is 0:

.. math:: det(T-\lambda I)=0

This equation provides a practical way to compute the eigenvalues. Once
you have a specific eigenvalue :math:`\lambda` from solving this last
equation, you can substitute it back into the definition and solve
:math:`(T - \lambda I)v = 0` to find the corresponding eigenspace and
its eigenvectors.
