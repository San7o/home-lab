Quantum Computing
=================

Notes from `Quantum computing for the very curious <https://quantum.country/qcvc>`_.

Qbits
-----

Classical computers use bits that can either be in a 0 or 1 state, and they may
be stored in different mediums such as capacitors. Quantum computers use
*quantum bits* or *qbits* and his state is a *vector* in a *two-dimensional
vector space*. This vector space is known as a *state space*; this state may be
stored on an electron, or a proton, or an atom, or something else. There are two
special quantum state which correspond to the 0 and 1 states of a classical bit.
We denote them respectively as :math:`\ket{0}` and :math:`\ket{1}` which is a
fancy notation for the vector:

.. math:: \ket{0} := \begin{pmatrix} 1 \\ 0 \end{pmatrix}

.. math:: \ket{1} := \begin{pmatrix} 0 \\ 1 \end{pmatrix}

This special state :math:`\ket{0}` is called a *computational basis state*.

The qbit vector is a linear combination of these two basis:

.. math:: \ket{\phi} = \alpha \ket{0} + \beta \ket{1} = \begin{pmatrix} \alpha \\ \beta \end{pmatrix}

Where :math:`\alpha` and :math:`\beta` are known as *amplitudes* subject to a
*normalization constraint* :math:`|\alpha|^2 + |\beta|^2 = 1`. This linear
combination is often called a *superposition* of :math:`\ket{0}` and
:math:`\ket{1}`. In general, :math:`\alpha` and :math:`\beta` are complex
numbers, so the two-dimensional vector is in a complex space.

Quantum gates
-------------

We can do quantum operations on quantum bits (otherwise we wouldn't be able to
do any computation). We will now see some gates.

Quantum NOT gate
~~~~~~~~~~~~~~~~

The quantum NOT gate is a generalization of the classical NOT gate: it takes the
:math:`\ket{0}` state to :math:`\ket{1}`, and vice versa:

.. math:: NOT \ket{0} = \ket{1}

.. math:: NOT \ket{1} = \ket{0}

In a general superposition state, the NOT gate acts linearly on the quantum
state:

.. math:: NOT(\alpha \ket{0} + \beta \ket{1}) = \alpha \ket{1} + \beta \ket{0}

Often, the NOT gate us written with the notation :math:`X`. Another notation is
to represent the gate in a *quantum circut* where gates are represented as boxes
on a wire representing time, known as a *quantum wire*.

Yet another representation of the :math:`X` gate is as a :math:`2 \times 2`
matrix:

.. math:: X = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}

This is because when we multiply this matrix by the qbit vector we get
:math:`\alpha` and :math:`\beta` swapped. It turns out that all quantum gates
can be thought of as matrices, with the matrix entries specifying the exact
details of the gate.

Applying :math:`X` twice is equivalent to an empty quantum wire (that is, it has
no gates). Another way to look at is is that by multiplying the :math:`X` matrix
by itself we get the identity matrix:

.. math:: XX = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}

The Hadamard gate
~~~~~~~~~~~~~~~~~

Now we introduce a new gate that involves quantum effects, the *Hadamard* gate.
Denoting the gate by :math:`H`:

.. math:: H \ket{0} = \frac{\ket{0} + \ket{1}}{\sqrt{2}}

.. math:: H \ket{1} = \frac{\ket{0} - \ket{1}}{\sqrt{2}}

More generally:

.. math:: H (\alpha \ket{0} + \beta \ket{1}) = \alpha (\frac{\ket{0} + \ket{1}}{\sqrt{2}}) + \beta ( \frac{\ket{0} - \ket{1}}{\sqrt{2}} )

Or, written in another way:

.. math:: H ( \alpha \ket{0} + \beta \ket{1} ) = \frac{\alpha + \beta}{\sqrt{2}}
   \ket{0} + \frac{\alpha - \beta}{\sqrt{2}} \ket{1}

His matrix representation:

.. math:: H = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}

Using to :math:`H` gates one after the other results in the empty wire.

Y and Z gates
-------------

The :math:`Y` gate is similar to the :math:`X` gate, but instead of 1s on the
off-diagonal, it has :math:`i` and :math:`-i`, so it takes :math:`\ket{0}` to
:math:`i\ket{1}` and :math:`\ket{1}` to :math:`-i \ket{0}`.

.. math:: Y := \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}

The :math:`Z` gate leaves :math:`\ket{0}` unchanged, and takes :math:`\ket{1}`
to :math:`-\ket{1}`:

.. math:: Y := \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}

Another good example of a quantum gate is a rotation:

.. math:: \begin{pmatrix} \cos(\theta) & -\sin(\theta) \\ \sin(\theta) & \cos(\theta) \end{pmatrix}

Measuring a qbit
----------------

Suppose a quantum physicist named Alice prepares a qbit in her laboratory in a
quantum state :math:`\alpha \ket{0} + \beta \ket{1}`. Then she gives her qbit to
another quantum physicist Bob, but doesn't tell gim the values of :math:`\alpha`
and :math:`\beta`. Can Bob figure out :math:`\alpha` and :math:`\beta`? The
answer turns out to be no: there is not way to figure out :math:`\alpha` and
:math:`\beta` if they start out unknown; the quantum state of any system is not
directly observable.

So, what can we figure out from the quantum state? Rather than somehow measuring
the amplitudes, there are other ways of getting useful information out of a
qbit. An important process is called the *measurement in the computational
basis*, which is a fundamental primitive in quantum computing. We will explain
this with a single qbit, and later generalize to multi-qbit systems.

Suppose a qbit is in the state :math:`\alpha \ket{0} + \beta \ket{1}`. When you
measure this qbit in the computational basis it gives you a classical bit of
information: the outcome 0 with probability :math:`|\alpha|^2`, and the outcome
1 with probability :math:`|\beta|^2`. The way quantum computation works is that
we manipulate the quantum state using a series of quantum gates, and the at the
end of the computation we do a measurement to read out the result of the
computation. If our quantum computer is just a single qbit, then the result will
be a single classical bit; if it's multiple qbits, then the measurement result
will be multiple classical bits. A fundamental fact about this measurement
process is that it disturbs the state of the quantum system. After the
measurement, if you get the outcome 0 then the state of the qbit afterwards (the
"posterior state") is the computational basis state :math:`\ket{0}`. Likewise
for outcome 1. After the measurement, there is no trace of :math:`\alpha` or
:math:`\beta`, so you can't get any more information about them; in some sense,
they are a kind of hidden information.

TODO: "What does it mean for a matrix to be unitary?"
