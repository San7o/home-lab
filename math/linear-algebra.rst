Linear Algebra
==============

Linear algebra is the study of vectors and certain rules to manipulate
vectors.

Groups
~~~~~~

Consider a set :math:`\mathcal{G}` and an operation
:math:`\otimes : \mathcal{G} \times
\mathcal{G} \to \mathcal{G}` defined on :math:`\mathcal{G}`. Then
:math:`G := (\mathcal{G},
\otimes)` is called a group if the following hold:

-  Closure of :math:`\mathcal{G}` under :math:`\otimes`:

.. math:: \forall x,y \in \mathcal{G} : x \otimes y \in \mathcal{G}

-  Associativity:

.. math:: \forall x,y,z \in \mathcal{G} : (x \otimes y) \otimes z = x \otimes (y \otimes z)

-  Neutral element:

.. math:: \exists e \in \mathcal{G}\ \forall x \in \mathcal{G} : x \otimes e = x \text{ and } e \otimes x = x

-  Inverse element:

.. math:: \forall x \in \mathcal{G}\ \exists y \in \mathcal{G} : x \otimes y = e \text{ and } y \otimes x = e,

where :math:`e` is the neutral element. We often write :math:`x^{-1}` to
denote the inverse element of :math:`x`.

Vector Space
~~~~~~~~~~~~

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

Matrices
~~~~~~~~

Matrix Definition
^^^^^^^^^^^^^^^^^

Let :math:`m, n \in \mathbb{N}`, a real-valued :math:`(m, n)` *matrix*
:math:`A` is an :math:`m \cdot n` tuple of elements
:math:`a_{ij},\ i=1, ..., m,\ j=1, ..., n` which is ordered according to
a rectangular scheme consisting of :math:`m` rows and :math:`n` columns.

By convention, :math:`(1, n)`-matrices are called *rows* and
:math:`(m, 1)`-matrices are called *columns*.

:math:`\mathbb{R}^{m\times n}` is the set of all real-valued
:math:`(m, n)`-matrices.

Matrix addition
^^^^^^^^^^^^^^^

The sum of two matrices :math:`A \in \mathbb{R}^{m\times n}` is defined
as the element-wise sum.

Matrix multiplication
^^^^^^^^^^^^^^^^^^^^^

For matrices :math:`A\in \mathbb{R}^{m\times n}`,
:math:`B\in \mathbb{R}^{n\times k}`, the elements :math:`c_{ij}` of the
product :math:`C = AB \in \mathbb{R}^{m\times k}` are computed as:

.. math:: c_{ij} = \sum_{l=1}^n a_{il}b_{lj} \qquad i=1, ..., m \qquad j=1, ..., k

Identity matrix
^^^^^^^^^^^^^^^

In :math:`\mathbb{R}^{n\times n}`, we define the *identity matrix* as
the :math:`n\times
n`-matrix containing 1 on the diagonal and 0 everywhere else.

Properties
^^^^^^^^^^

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
^^^^^^^^^^^^^^

Consider a square matrix :math:`A\in \mathbb{R}^{n\times n}`. Let matrix
:math:`B\in
\mathbb{R}^{n\times n}` have the property that :math:`AB = I_n = BA`.
:math:`B` is called the *inverse* of :math:`A` and is denoted by
:math:`A^{-1}`.

Transpose matrix
^^^^^^^^^^^^^^^^

For :math:`A\in \mathbb{R}^{m\times n}` the matrix
:math:`B\in \mathbb{R}^{n\times m}` with :math:`b_{ij} = a_{ji}` is
called the *transpose* of A. We write :math:`B = A^T`.

Symmetric matrix
^^^^^^^^^^^^^^^^

A matrix :math:`A\in \mathbb{R}^{n\times n}` is *symmetric* if
:math:`A=A^T`.

Eigenvalues and Eigenvectors
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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

.. math:: V_{\lambda} = \{ v\in T\ |\ T(v)=\lambda v \}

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
