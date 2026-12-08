Abstract Algebra
================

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

