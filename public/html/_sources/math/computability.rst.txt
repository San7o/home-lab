Computability
=============

An `algorithm` is a step-by-step procedure for solving a problem. To be
`effective`, an algorithm must complete in a finite number of steps and use a
finite amount or resources (such as memory). To be `useful`, an algorithm must
complete in a `reasonable` number of steps and use a reasonable amount of
resources.

How do we know whether we have found the best algorithm to solve a problem? The
time complexity of `known` algorithms can be compared, but what about algorithms
we have not thought of? Are there problems for which there is no algorithm that
can solve them? These are difficult questions.

Assume that the input to an algorithm is a member of a set `W` of al possible
inputs, and the output is a member of a set `Z` of all possible outputs. The
algorithm computes a function :math:`f: W \rightarrow Z`. The function
:math:`f`, a mathematical object, is the `problem` to be solved, and the
algorithm is the `mechanism` by which the problem is solved.

There are interesting questions. Is there a function of the form :math:`f: W
\rightarrow Z` for which there is no algorithm that can compute the function for
all inputs :math:`w \in W`? This is a computability question. Given a particular
function :math:`f: W \rightarrow Z`, is there a lower bound on the time
complexity of an algorithm to compute the function? This is a complexity
question.

If `W` is a finite set, then the answer to the first question is clearly no.
Given a particular function :math:`f: W \rightarrow Z`, one algorithm that will
always work uses a lookup table listing :math:`f(w)` for all :math:`w\in W`.
Given an input :math:`w\in W`, this algorithm simply looks up the answer in the
table. This is a constant-time algorithm; it requires only one step, a table
lookup. Hence, this algorithm provides the answer to the second question, which
is that if `W` is a finite set, then the lowest time complexity is constant
time.

The above questions become particularly interesting when the set `W` of possible
inputs is infinite. We will focus on `decision problems`, where :math:`Z =
\{YES, NO\}`, a set with only two elements. A decision problem seeks a yes or no
answer for each :math:`w\in W`. The simplest infinite set of possible inputs is
:math:`W = \mathbb{N}`, the natural numbers. Hence, we will next consider
fundamental limits on decision problems of the form :math:`f: \mathbb{N}
\rightarrow \{YES, NO\}`. We will see next that for such problems, the answer to
the first question above is yes. There are functions of this form that are not
computable.

Fundamental Limitations of Programs
-----------------------------------

One way to describe an algorithm is to give a computer program. A computer
program is always representable as a member of the set :math:`\{0, 1\}^*`, i.e.,
the set of finite sequences of bits. A programming language is a subset of
:math:`\{0, 1\}^*`. It turns out that not all decision problems can be solved by
computer programs.

**Proposition B.1** No programming language can express a program for each and
every function of the form :math:`f: \mathbb{N} \rightarrow \{YES, NO\}`.

**Proof** To prove this proposition, it is enough to show that there are
strictly more functions of the form :math:`f: \mathbb{N} \rightarrow \{YES,
NO\}` than there are programs in a programming language. It is sufficient to
show that the set :math:`\{YES, NO\}^\mathbb{N}` is strictly larger than the set
:math:`\{0, 1\}^*`, because a programming language is a subset of :math:`\{0,
1\}^*`. This can be done with a variant of `Cantor's diagonal argument`, which
goes as follows.

First, note that the members of the set :math:`\{0, 1\}^*` can be listed in
order. Specifically, we list them in the order of binary numbers,

.. math:: \lambda, 0, 1, 00, 01, 10, 11, 000, 001, 010, 011, ...

where :math:`\lambda` is the empty sequence. This list is infinite, but it
includes all members of the set :math:`\{0, 1\}^*`. Because the members of the
set can be so listed, the set :math:`\{0, 1\}^*` is said to be `countable` or
`countably infinite`.

For any programming language, every program that can be written will appear
somewhere in the list written above. Assume that first such program in the list
realizes the decision function :math:`f_1: \mathbb{N} \rightarrow \{YES, NO\}`,
the second one in the list realizes :math:`f_2: \mathbb{N} \rightarrow \{YES,
NO\}`, etc. We can now construct a function :math:`g: \mathbb{N} \rightarrow
\{YES, NO\}` that is not computed by any program in the list. Specifically, let

.. math::

   g(i) = \begin{cases} YES & if\ f_i(i)= NO \\ NO & if\ f_i(i) = YES \end{cases}

for all :math:`i \in \mathbb{N}`. This function `g` differs from every function
:math:`f_i` in the list, and hence it is not included in the list. Thus, there
is no computer program in the language that computes function `g`.

.. math:: \square

This theorem tells us that programs, and hence algorithms, are not capable of
solving all decision problems. We next explore the class of problems they can
solve, known as `effectively computable` functions. We do this using Turing
machines.

Turing Machines and Undecidability
----------------------------------

In 1936, Alan Turing proposed a model for computation that is now called the
`Turing Machine`. A Turing machine is similar to a finite-state machine, but
with an unlimited amount of memory. This memory had the form of an infinite tape
that the Turing machine can read from and write to. The machine comprises a
finite-state machine (FSM) controller, a read / write head, and an infinite tape
organized as a sequence of cells. Each cell contains a value drawn from a finite
set :math:`\Sigma` or the special value :math:`\square`., which indicated an
`empty cell`. The FSM acts as a control for the read / write head by producing
outputs that move the read / write head over the tape.

The tape is initialized with an `input string`, which is an element of the set
:math:`\Sigma^*` of finite sequences of elements of :math:`\Sigma`, followed by
an infinite sequence of empty cells. The Turing machine starts in the initial
state of the FSM with the read / write head on the left end of the tape. At each
reaction, the FSM receives as input the value from the current cell under the
read / write head. It produces an output that specifies the new value of that
cell and a command to move the head left or right.

The control FSM of the Turing machine has two final states: an `accepting state`
accept and a `rejecting state` reject. If the Turing machine reaches accept or
reject after a finite number of reactions, then it is said to `terminate`, and
the execution is called a `halting computation`. If it terminates in `accept`,
then the execution is called an `accepting computation`, otherwise it is a
`rejecting computation`. It is also possible for a Turing machine to reach
neither accept nor reject, meaning that is does not halt. When a Turing machine
does not halt, we say that it `loops`.

When the control FSM is `deterministic`, we say that the Turing machine is also
deterministic. Given an input string :math:`w\in \Sigma^*`, a deterministic
Turing machine :math:`D` will exhibit a unique computation. Therefore, given an
input string :math:`w\in \Sigma^*`, a deterministic Turing machine :math:`D`
will either halt or not, and if it halts, it will either accept `w` or reject
it.

Structure of a Turing Machine
-----------------------------

More formally, each deterministic Turing machine can be represented by a pair
:math:`D = (\Sigma, M)`, where :math:`\Sigma` is a finite set of symbols and
:math:`M` is any FSM with the following properties:

* a finite set :math:`States_M` of states that includes two final states accept
  and reject;

* an output port `read` of type :math:`\Sigma`;

* an output port `write` of type :math:`\Sigma`; and

* an output port `move` of type :math:`\{L, R\}`.

As with any FSM, it also must have an initial state :math:`s_0` and a transition
function :math:`update_M`. If the read / write head is over a cell containing
:math:`\square`, then the input to the read port of the FSM will be absent. If
at a reaction the write output of the FSM is absent, then the cell under the
read / write head will be erased, setting its contents to :math:`\square`.

A Turing machine described by :math:`D = (\Sigma, M)` is a synchronous
composition of two machines, the FSM :math:`M` and a tape :math:`T`. The tape
:math:`T`  is distinctly not an FSM, since it does not have finite state.

Let :math:`\Sigma = \{0, 1\}`. Then any input string :math:`w\in \Sigma^*` can
be interpreted as a binary encoding of a natural number in :math:`\mathbb{N}`.
Thus, a Turing machine implements a `partial function` of the form :math:`f:
\mathbb{N} \rightarrow \{accept, reject\}`. This function is partial because for
some :math:`n\in \mathbb{N}`, the machine may loop. Since a Turing machine is a
program, it is incapable of realizing all functions of the form :math:`f:
\mathbb{N} \rightarrow \{accept, reject\}` as demonstrated before. This
limitation manifests itself as looping.

Church-Turing thesis
--------------------

A principle that lies at the heart of computer science, known as the
Church-Turing thesis, asserts that every effectively computable function can be
realized by a Turing machine. Our intuitive notion of computation, as expressed
in today's computers, is equivalent to the Turing machine model of computation
in this sense. Computers can realize exactly the functions that can be realized
by Turing machines: no more, no less. This connection between the information
notion of an algorithm and the precise Turing machine model of computation is
not a theorem; it cannot be proved. It is a principle that underlies what we
mean by computation.

Decidable and Undecidable Problems
----------------------------------

Turing machines, as described here, are designed to solve decision problems,
which only have a YES or NO answer. The input string to a Turing machine
represents the encoding of a `problem instance`. If the Turing machine accepts,
it is viewed as a YES answer, and if it rejects, it is viewed as a NO answer.
There is the third possibility that the Turing machine might loop.

Recall that a decision problem is a function :math:`f: W\rightarrow \{YES,
NO\}`. For a Turing machine, the domain is a set :math:`W \subseteq \Sigma^*` of
finite sequences of symbols from the set :math:`\Sigma`. A problem instance is a
particular :math:`w \in W`, for which the "answer" to the problem is either
:math:`f(w) = YES` or :math:`f(w) = NO`. Let :math:`Y \subseteq W` denote the
set of all YES instances of problem :math:`f`. That is,

.. math:: Y = \{w \in W | f(w) = YES\}

Given a decision problem :math:`f`, a Turing machine :math:`D = (\Sigma, M)` is
called a `decision procedure` for :math:`f` if :math:`D` accepts every string
:math:`w\in Y`, and :math:`D` rejects every :math:`w\in W \backslash Y`. Note
that a decision procedure always halts for any input string :math:`w \in W`.

A problem :math:`f` is said to be `decidable` (or `solvable`) if there exists a
Turing machine that is a decision procedure for :math:`f`. Otherwise, we say
that the problem is `undecidable` (or `unsolvable`). For an undecidable problem
:math:`f`, there is no Turing machine that terminates with the correct answer
:math:`f(w)` for all input strings :math:`w\in W`.

One of the important philosophical results of the 20th century mathematics and
computer science is the existence of problems that are undecidable. One of the
first problems to be proved undecidable is the so-called `halting problem` for
Turing machines. This problem can be stated as follows:

Given a Turing machine :math:`D=(\Sigma, M)` initialized with input string
:math:`w\in \Sigma^*` on its tape, decide whether or not :math:`M` will halt.

**Proposition B.2.** (Turing 1936) The halting problem is undecidable.

**Proof** This is a decision problem :math:`h: W' \rightarrow \{YES, NO\}`,
where :math:`W'` denotes the set of all Turing machines and their inputs. The
proposition can be proved using a variant of Cantor's diagonal argument.

It is sufficient to prove the theorem for the subset of Turing machine with
binary tape symbols, :math:`\Sigma = \{0, 1\}`. Moreover, we can assume without
loss of generality that every Turing machine in this set can be represented by a
finite sequence of binary digits (bits), so:

.. math:: W' = \Sigma^* \times \Sigma^*

Assume further that every finite sequence of bits represents a Turing machine.
The form of the decision problem becomes:

.. math:: h: \Sigma^* \times \Sigma^* \rightarrow \{YES, NO\}

We seek a procedure to determine the value of :math:`h(D, w)`, where :math:`D`
is a finite sequence of bits representing a Turing machine and :math:`w` is a
finite sequence of bits representing an input to the Turing machine. The answer
:math:`h(D, W)` will be YES if the Turing machine :math:`D` halts with input
:math:`w` and NO if it loops.

Consider the set of all effectively computable functions of the form:

.. math:: f: \Sigma^* \times \Sigma^* \rightarrow \{YES, NO\}

These function can be given by a Turing machine (by the Church-Turing thesis).
and hence the set of such functions can be enumerated :math:`f_0, f_1, f_2,
...`. We will show that the halting problem is not on this list. That is, there
is no :math:`f_i` such that :math:`h = f_i`.

Consider a sequence of Turing machines :math:`D_0, D_1, ...` where :math:`D_i`
is the sequence of bits representing the `i`-th Turing machine, and :math:`D_i`
halts if :math:`f_i(D_i,  D_i) = NO` and loops otherwise. Since :math:`f_i` is a
computable function, we can clearly construct such a Turing machine. Not one of
the computable functions in the list :math:`f_0, f_1, f_2, ...` can possibly
equal to the function :math:`h`, because every function :math:`f_i` in the list
gives the wrong answer for input :math:`(D_i, D_i)`. If Turing machine
:math:`D_i` halts on input :math:`w = D_i`, function :math:`f_i` evaluates to
:math:`f_i(D_i, D_i) = NO`, whereas :math:`h(D_i, D_i) = YES`. Since no function
in the list :math:`f_0, f_1, f_2, ...` of computable functions works, the
function :math:`h` is not computable.

.. math:: \square
