Machine Learning
================

Introduction
------------

Machine Learning is the study of computer algorithms that improve
automatically through experience. The goal of this book is to make you
understand how they achieve such mystical behaviour. We will start or
journey with a broad overview of the types of machine learning, as well
as defining some terminology and key concepts. Don’t worry, we will
discuss these algorithms more in detail in the future.

This chapter introduces a lot of concepts and ideas that you will find
and use often when reasoning about machine learning problems. They may
not be obvious at first and brief, but you will reinforce your memory
and understanding as you encounter them in the rest of the book.

The Learning pipeline
^^^^^^^^^^^^^^^^^^^^^

As we have said, in machine learning we want the computer to
automatically detect patterns and predict future data from other data.
To do so, we perform a series of steps which we call a *pipeline*. Some
common steps are necessary in most branches of machine learning and are
relevant to our understanding, so they are worth knowing. These are:

-  *data acquisition*: collect the relevant data for the problems at
   hand.
-  *preprocessing*: cleaning the data and preparing for analysis
   (normalizing the dataset, formatting it…). Techniques include
   *normalization*, *feature scaling*, *handling categorical variables*.
-  *dimensionality reduction* (feature extraction): some methods can be
   applied to reduce the number of features while preserving the most
   important information (magic! but you will learn these tricks later).
   This phase could be categorized as preprocessing.
-  *model learning*: train the mode lon the preprocessed data.
-  *model testing*: evaluated the model using a test set.

Types of problem
^^^^^^^^^^^^^^^^

We define a learning problem in the most general way as a function from
*input* space :math:`X` to *target* space :math:`Y` (and you thought
math was hard):

.. math:: f: X \rightarrow Y

The input space :math:`X` is usually referred to with different names
depending on which phase of the pipeline we are:

-  training dataset: used to fit model parameters
-  validation dataset: used to choose hyperparameters (e.g. polynomial
   degree, regulation strength :math:`\lambda`)
-  test dataset: used *once*, at the very end, to report final
   performance

To make efficiend use of small datasets, you can use a technique called
k-Fold Cross-Validation. Essentially you split data into :math:`k`
groups (folds), train on :math:`k-1` folds, then validate on the
remaining fold; repeat :math:`k` times and average. This is very common
in chemistry, where labelled data is often expensive to obtain.

A *model* is a parametric family of functions :math:`y(x;w)`, one for
each choice of parameters :math:`w`. A model belongs to an *hypothesis
space* (more on this later):

.. math:: H = \{ y(\cdot \ ; w): w \in \mathbb{R}^M \}

Types of learning
^^^^^^^^^^^^^^^^^

Supervised Learning
~~~~~~~~~~~~~~~~~~~

Given labeled examples, create the model to predict the label, and test
if the predicted label is correct. Classic problems are:

-  *classification*: there is a finite set of labels to predict. Given a
   training set :math:`T = \{(x_1,y_1),...,(x_m,y_m)\}` of size m, learn
   a function to predict :math:`y` given :math:`x`:

   .. math:: f: \mathbb{R}^d \rightarrow \{1, 2, ..., k\}

   :math:`x` is generally multidimensional (multiple features).

   Applications include: face recognition, character recognition, spam
   detection (classical problem), medical diagnosis, biometrics

-  *regression*: the label is real value:

   .. math:: f: \mathbb{R}^d \rightarrow \mathbb{R}

-  *ranking*: label indicate an order.

Unsupervised Learning
~~~~~~~~~~~~~~~~~~~~~

The input is given with no labels. The main problems include:

-  *clustering*: Given an input :math:`T = \{x_1, ..., x_m\}`, output
   the hidden structure behind the :math:`x`\ ’s, which represents the
   clusters. Possible applications are: social network analysis,
   genomics, image segmentation, anomaly detection

-  *dimensionality reduction*: reduce the number of features under
   consideration by mapping data into another low dimensional space.

   .. math::  f: \mathbb{R}^d \rightarrow \mathbb{R}^m, m << d 

-  *density estimation*: find a probability distribution that fits the
   data.

-  *visualization*: project the data from a high-dimensional space down
   to two or three dimensions

**Reinforcement learning**
~~~~~~~~~~~~~~~~~~~~~~~~~~

The idea of reinforcement learning is that an *agent* learns from the
*environment* by interacting with it and receiving *rewards* for
performing *actions*. This framework of acting is formally known as the
*Markov Decision Process*. The agent needs to learn which actions to
take given a state to maximize the overall reward collected.

Other learning variations
~~~~~~~~~~~~~~~~~~~~~~~~~

-  *semi-supervised*: some data have have labels, and some don’t.

-  *active learning*: the model learns a labeled dataset, and It
   interactively queries a human user to label new data points.

-  *batch (offline) learning*: the model learns from the entire dataset
   in one go and is updated only after processing all the data

   -  Once the model is trained, it does not change.
   -  Typically used when the dataset fits into memory and can be
      processed efficiently as a whole.

-  *online learning*: the model learns incrementally from each new data
   point or small batches of data.

   -  Allows the model to adapt to changes in the data distribution over
      time.
   -  Suitable for scenarios where data arrives sequentially and needs
      to be processed in real-time or where computational resources are
      limited. Examples include data streams, large-scale dataset and
      privacy-preserving applications.

Loss and Error function
^^^^^^^^^^^^^^^^^^^^^^^

Let :math:`l(f, z)` be a pointwise loss (the loss on a particular point)
and :math:`f(x_m ;
w)` be the learn function. The error :math:`E` or total loss is computed
from a loss function in an hypothesis space and a training set. Note
that the loss function must be continuous and differentiable. An example
of error is the following:

.. math:: E(f, p) = \mathbb{E}_{z\sim pdata} [l(f, z)]

.. math:: E(f, D) = \frac{1}{n}\sum_{i=1}^{n}l(f, t_i)

Another example of an error function is a *rooted mean square error*
(RMSE):

.. math:: RMSE = \sqrt{\frac{1}{N}\sum_{n=1}^N l(f, t_n)^2}

You can also calculate the fraction of variance :math:`R^2`, where 0 is
perfect:

.. math:: R^2 = 1 - \frac{\sum_n (y_n - \hat{y}_n)^2}{\sum_n (y_n - \bar{y}_n)^2}

We want to minimize such error by applying *optimisation* techniques,
such as through gradient descent.

Features
^^^^^^^^

Features are the questions we can ask about the examples. They are
generally represented as *vectors*.

Generalization
^^^^^^^^^^^^^^

Generalization in machine learning refers to the ability of a trained
model to perform well on new, unseen data that was not used during the
training process. This can be done only if there is a correlation
between inputs and ouputs. More technically, we are going to use the
*probabilistic model* of learning.

-  there is some probability distribution over example / label pairs
   called the data generating distribution
-  both the training data and the test set are generated based on the
   distribution

A data *generating distribution* refers to the underlying probability
distribution that generates the observed data points in a dataset.
Understanding this distribution is crucial for building accurate and
generalizable machine learning models because It enables us to make
informed assumptions about the data and to make predictions or decisions
based on probabilistic reasoning. This is valid for every kind of
machine learning.

Learning process
^^^^^^^^^^^^^^^^

The steps to take in order to learn a model are:

1. Collect (annotated) data
2. Define a family of models for the classification task
3. Define an error function to measure how well a model fits the data
4. Find the model that minimized the error, aka train or learn a model

We define the following:

-  *task*: a task represents the type of prediction being made to solve
   a problem on some data. :math:`f: x \rightarrow y`

   -  For example, in the classification case,
      :math:`f: x \rightarrow \{c_1, ..., c_k \}`.
   -  Similarly is clustering, where the output is a cluster index.
   -  Regression: :math:`f: \mathbb{R}^d \rightarrow \mathbb{R}`
   -  Dimensionality reduction:
      :math:`f: x \rightarrow y, dim(y) << dim(x)`
   -  Density estimation: :math:`f: x \rightarrow \Delta (x)`

-  *data*: information about the problem to solve in the form of a
   distribution :math:`p` which is typically unknown.

   -  training set: the failure of a machine learning algorithm is often
      caused by a bad selection of training samples.
   -  validation set
   -  test set

-  *model hypotheses*: a model :math:`Ftask` is an implementation of a
   function :math:`f`:

   .. math:: f \in Ftask

   A set of models forms an hypothesis space:

   .. math:: Hip \subseteq Ftask

   We use an hypothesis space to reduce the number of possible models in
   order to make our life easier.
-  *learning algorithm*: the algorithm of your choice based on the
   problem
-  *objective*: we want to minimize a (generalization) error function
   :math:`E(f, p)`.

   .. math:: f* \in arg\ min\ E(f,p), f \in Ftask

   :math:`Ftask` is too big of a function space, we need an
   implementation (model hypotheses) so we define a model hypothesis
   space :math:`Hip \in Ftask` and seek a solution within that space.

   .. math:: f_{Hip}*(D) \in arg\ min_{f \in Hip_M} E(f, D)

   With :math:`D=\{z_1, ..., z_n\}` being the training data.

Underfitting and Overfitting
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

-  *Underfitting*: the error is very big, the output is very “far” from
   the ideal solution
-  *Overfitting*: there is a large gap between the generalization
   (validation) and the training phase.

How to improve generalization
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Common techniques to improve generalization include:

-  avoid attaining the minimum on training error.

-  reduce model capacity.

-  change the objective with a regularization term:

   .. math:: E_{reg}(f, D_n) = E(f, D_n)+\lambda \Omega (f)

   -  :math:`\lambda` is the trade-off parameter
   -  For example:

      .. math:: E_{reg}(f, D_n) = \frac{1}{n} \sum_{i=1}^{n} [f(x_i)-y_i]^2 + \frac{\lambda}{n} |w|^2

-  inject noise in the learning algorithm.

-  stop the learning algorithm before convergence.

-  increase the amount of data:

   .. math:: E(f, D_N) \rightarrow E(f, p_{data}),\ n \rightarrow \inf

-  augmenting the training set with transformations (rotate the image,
   change brightness…).

-  combine predictions from multiple, decorrelated models (resembling).

   -  train different models on different subsets of data, and we
      average the final solution between all of them

Parametric vs Non-parametric Models
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

-  *Parametric models* have a finite number of parameters

   -  linear regression, logistic regression, and linear support vector
      machines

-  *Nonparametric model*: the number of parameters is (potentially)
   infinite

   -  k-nearest neighbor, decision trees, RBF kernel SVMs

Bias
^^^^

The bias of a model is a measure of how strong the model assumptions are

-  low-bias classifiers make minimal assumptions about the data
-  high-bias classifiers make strong assumptions about the data

The K-nearest neighbors algorithm
---------------------------------

In this chapter we will discuss our first supervised learning algorithm:
*K-nearest neighbors*, aka *K-NN*. Remember that supervised learning
means that the algorithm is given data in an :math:`n`-dimensional space
with labels, we will now focus on the classification problem where the
algorithm should predict the label of new unseen data.

If we make the only assumption that data with similar labels are somehow
“close” together in the space, a simple solution to this problem could
be to look at the nearest known data and their label. We will discuss
the concept distance later. Moreover, we can average over :math:`k`
nearest neighbors to get a more representative result.

More precisely, to *classify* an example :math:`d`:

-  find :math:`k` nearest neighbors of :math:`d`
-  choose as the label the majority label within the :math:`k` nearest
   neighbors

An example speudocode:

::

   KNN(input, K, DATA) -> {1, ..., m}:
       int label_count[m] = {0}
       bool used[#DATA] = {false}
       for k=0 to K do:
           int max_distance = 0
           int max_input = 0
           for x_i, y_i in DATA do:
               d = distance(x_i, input)
               if d > max_distance and not used[x_i] then:
                   max_distance = d
                   max_input = x_i
           label_count[DATA[x_i]] += 1
           used[x_i] = true
       return max_index(label_count)

How do we measure distance?
^^^^^^^^^^^^^^^^^^^^^^^^^^^

Measuring distance / similarity is a domain-specific problem and there
are many different alternatives. We will now see different methods to
model distance.

Euclidean distance
~~~~~~~~~~~~~~~~~~

Euclidean distance is measured in :math:`n` dimensions with the formula:

.. math:: D(a, b) = \sqrt{(a_1 - b_1)^2 + (a_2 - b_2)^2+...}

Note that here we are assuming that all the labels are comparable,
meaning measured in the same range. A trivial example can be made to
motivate this: a certain dimension may represent the cost of an item in
euros and some other dimension may measure It in dollars, to find the
difference we need to first convert everything to the same currency.
Therefore data should be *standardized*, we will now see two common
transformations:

-  *Standardization or Z-score normalization*: Rescale the data so that
   the mean is 0 and the standard deviation from the mean is 1.

   .. math:: x_{norm}=\frac{x-\mu}{\sigma}
-  *Min-Max scaling*: scale the data to a fixed range - between 0 and 1.

   .. math:: x_{norm}=\frac{x-x_{min}}{x_{max}-x_{min}}

Manhatthan Distance
~~~~~~~~~~~~~~~~~~~

The Manhatthan distance is used to find the distance of two paths in a
grid, It was originally invented for the city o Manatthan

.. math:: D(a, b)=\sum_i |a_i - b_i|

Checysher Distance
~~~~~~~~~~~~~~~~~~

The checkysher distance is useful to calculate distances in the chess
board, in particular the number of moved of the kind to reach a certain
square.

.. math:: D(a, b)=max_i|a_i-b_i|

Minkowsky distance
~~~~~~~~~~~~~~~~~~

All the three aforementioned distances can be generalized with the
following formula (Minkowsky Distance) also called :math:`p`-norm or
:math:`L_p`:

.. math:: D(a, b) = (\sum_{k=1}^{n} |a_k - b_k|^p)^{\frac{1}{p}}

-  :math:`p=1`: Manhattan distance
-  :math:`p=2`: Euclidean distance
-  :math:`p\to\infty`: Checkysher distance

:math:`L_1` is popular because it tends to result is sparse solutions.
However, It is not differentiable, so It only works for gradient descent
solvers. :math:`L_2` is also popular because for some loss functions, it
can be solved directly. :math:`L_p` is less popular since they don’t
tend to shrink the weights enough.

Cosine Similarity
~~~~~~~~~~~~~~~~~

Given two different vectors :math:`d_1` and :math:`d_2`, we can find the
cosine :math:`cos` with the formula:

.. math:: cos(d_1, d_2) = (d_1 \cdot d_2) / ||d_1|| ||d_2||

-  where :math:`\cdot` is the dot product and :math:`||d||` is the
   length of vector :math:`d`

In fact, this formula is derived from the definition of dot product:
:math:`d_1 \cdot d_2 = ||d_1||||d_2||cos(\theta)`

Cosine similarity does not depend on the magnitudes of the vectors, but
only on their angle. For example, two proportional vectors have a cosine
similarity of :math:`+1`, two orthogonal vectors have a similarity of
:math:`0`, and two opposite vectors have a similarity of :math:`-1`.

For example, in information retrieval and text mining, each word is
assigned a different coordinate and a document is represented by the
vector of the numbers of occurrences of each word in the document.
Cosine similarity then gives a useful measure of how similar two
documents are likely to be, in terms of their subject matter, and
independently of the length of the documents.

Decision Boundaries
^^^^^^^^^^^^^^^^^^^

The KNN algorithm can be thought of as assigning a label to an object
withing the space enclosed by a *decision boundary*. Decision boundaries
are places in the features space where the classification of a point /
example changes.

Voronoi Diagram / Partitioning
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A Voronoi diagram describes the areas that are nearest to any given
point, given a set of data where each line segment is equidistant
between two points. More formally, the Voronoi region :math:`R_k`
associated with a subset of the points in the space :math:`P_k` is
defined as:

.. math:: R_k = \{ x\in X\ |\ d(x, P_K)\le d(x, P_j)\ for\ all\ j\ne k  \}

KNN does not explicitly compute decision boundaries, but form a subset
of the Voronoi diagram for the training data.

Choosing K
^^^^^^^^^^

Some techniques to pick :math:`k` include:

-  common heuristics
-  use validation set
-  use cross validatoin
-  rule of thumb is k < sqrt(n) where n is the size of training examples

In general, bugger values of :math:`k` give a smoother decision
boundary.

Lazy Learner vs Eager Learner
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

k-NN belongs to the class of lazy learning algorithms.

-  *lazy learning*: simply stores training data and operates when it is
   given a test example. Note that if the data is large, the machine may
   run out of memory.
-  *eager learning*: given a training set, constructs a classification
   model before receiving new test data to classify

This means that k-NN is not really fast during inference, but no
training is required.

Curse of Dimensionality
^^^^^^^^^^^^^^^^^^^^^^^

There is a big problem in high dimensional data that may degrade the
performance of the algorithm. That is, in high dimensions almost all
points are far away from each other. I will now proceed to motivate
this.

Suppose you have a space in :math:`n` dimensions where :math:`m` points
are distributed uniformly. The volume of the space would be :math:`S^n`
where :math:`S` is a measure of a side or the size of a domain in space,
assuming all have the same domain. You could quantify a certain data
density quantity as :math:`\delta = \frac{m}{S^n}`. If we increase the
dimensions by one, the density would decrease by a factor of :math:`S`,
hence we need to have :math:`S` times the original data size :math:`m`
to get the same density: :math:`\delta' = \frac{mS}{S^{n+1}}`. In
general, :math:`\delta''=\frac{mS^k}{S^{n+k}}`, for this reason we say
that the size of the input has to grow exponencially with the
dimensions. A less dense space means that all the data is more spread
apart, hence all points are far away from each other.

The success of KNN is very dependent on having a dense data set since It
requires points to be close in every dimension.

Computational Cost
^^^^^^^^^^^^^^^^^^

-  Linear algorithm (no preprocessing) is :math:`O(kN)` to compute the
   distance for all N datapoints
-  :math:`O(klog(n))` for tree-based data structures: pre-processing
   often using K-D tree

   -  divide the space in regions. To check which region a point belongs
      to, simply traverse a binary tree.

k-NN variations: weighted k-NN where closest neighbors contribute the
most.

Linear Models
-------------

We have seen the KNN algorithm for classification. Said algorithm works
everywhere as long as there is some spacial correlation in the data,
which is often the case. We will now focus on a stricter set of
problems, we will consider data that is *linearly separable*.

We say that labeled data is linearly separable if the classes can be
binary separated by a line in 2 dimensions, or using hyperplanes in
higher dimensions. In other words, a hyperplane defines a partition of
the space and the data can be classified based on in which partition
they live. This is a strong assumption to make and does not hold for
many problems, we will see in a later chapter how we can circumvent
this.

The equation of a plane in n dimensions looks like this

.. math:: (1)\ b+\sum_{i=1}^{n}w_ix_i=0

Where :math:`w_i` are the values of the normal an :math:`x_i` are points
in space in the dimension :math:`i`.

We can classify a linear model by evaluating the equation :math:`(1)`
with an input point and checking the sign of the output: positive values
are classified as one thing, negative values as the other (remember that
we are assuming binary classification).

More formally, given:

-  an input space :math:`X`
-  an unknown distribution :math:`D` over :math:`X \times \{ -1,+1 \}`
-  a training set D sampled from :math:`D`

Compute: A function :math:`f` minimizing
:math:`\mathbb{E}_{(x, y)\sim D}[f(x) \ne  y]`

Training a linear model
^^^^^^^^^^^^^^^^^^^^^^^

Differently from KNN, linear models use *online learning*. The learning
algorithm follows the following structure:

-  the algorithm receives an unlabeled example :math:`x_i`

   -  For example: :math:`w(1, 0),\ x_i(-1,1)`

-  the algorithm predicts a classification of this example

   -  Evaluate the sum equation :math:`b+\sum_{i=1}^n w_ix_i`:
      :math:`1*(-1)+0*1 = -1`

-  the algorithm is them told the correct answer :math:`y_i` and It
   updates the model only if the answer is incorrect

   -  check if the sign of the equation represents the right label, if
      not, add to each weight the current input times the label
      (assuming the label is either :math:`+1` or :math:`-1`)

::

   repeat until convergence (or some # of iterations):
       for each random training example (x1, x2, ..., xn, label):
           check if prediction is correct based on the current model
           if not correct, update all the weights:
               for each wi:
                   wi = wi + xi*label
               b = b + label

The algorithm will converge only if the data can be linearly separated.
The reason why :math:`w_i + f_i\cdot label` improves the solution will
be obvious later when we will discuss gradient descent.

Learning Rate
~~~~~~~~~~~~~

When the model makes an incorrect prediction, you hay have noticed that
the correction of the weights are multiple of the label
(:math:`f_i\cdot label` is added to the weight). This may make
convergence difficult if we need more precise weights, so we multiply
this by a *learning rate*.

.. math:: w_i:=w_i+\lambda x_i*label

Beyond Binary Classification
----------------------------

Multi-class classification
^^^^^^^^^^^^^^^^^^^^^^^^^^

In multi-class classification problem, differently from binary
classification, given:

-  An input space :math:`X` and number of classes :math:`K`
-  An unknown distribution :math:`D` over :math:`X \times [K]`
-  A training set D sampled from :math:`D`

Compute: A function :math:`f` minimizing
:math:`\mathbb{E}_{(x, y)\sim D}[f(x) \ne  y]`

-  Idea: one line does not suffice, but we can combine more lines

There are two approaches to achieve multi-class classification which we
will discuss:

-  one vs all
-  all vs all

One vs All (OVA)
^^^^^^^^^^^^^^^^

For each label :math:`k=1, ..., K` define a binary problem where:

-  all examples with label :math:`k` are positive
-  all other examples are negative

In practice, learn :math:`K` different classification models.

To classify we pick the most confident positive, in none vote positive,
pick least confident negative.

::

   OneVsAllTrain(D, BinaryTrain):
       for i=1 to K do
           D_1 = relabel D so class i is positive and \not i is negative
           f_i = BinaryTrain(D_1)
       end for
       return f_1,...,f_k 

::

   OneVsAllTest(f_1,...,f_k, x):
       score = (0,...,0)
       for i=1 to K do
           y = f_1(x)
           score[i] = score[i] + y
       end for
       return max(score)

All vs All (AVA)
^^^^^^^^^^^^^^^^

All vs All, sometimes called *all pairs*, trains :math:`K(K-1)/2`
classifiers:

-  the classifier :math:`F_{ij}` receives all the examples of class
   :math:`i` as positive and all the examples of class :math:`j` as
   negative, for each pair :math:`(i, j)`
-  every time :math:`F_{ij}` predicts positive, the class :math:`i` gets
   a vote, otherwise, class :math:`j` gets a vote
-  after running all :math:`K(K-1)/2` classifiers, the class with the
   most votes wins

Note: The teacher might ask to explain the algorithm in more detail

Ova vs Ava
^^^^^^^^^^

Train time:

-  AVA learns more classifiers, however, they are trained on much
   smaller data this tends to make it faster if the labels are equally
   balanced

Test time:

-  AVA has more classifiers, so often is slower

Error:

-  AVA tests with more classifiers and therefore has more chances for
   errors

Macroaveraging vs Microaveraging
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

-  Microaveraging: average over examples
-  Macroaveraging: calculate evaluation score (e.g. accuracy) for each
   label, then average over labels

Decision Trees
--------------

Decision trees are simple, intuitive and powerful supervised learning
algorithms used for both classification and regression. They make
predictions by recursively splitting on different attributes according
to a *tree structure*. For continuous attributes splitting is based on
less than or greater than some threshold. During testing time, the
program will walk the tree from the root, based on the split condition
at each intersection, until It reaches the leaf nodes.

Given a training dataset, we need to learn:

-  which attribute to choose for splitting
-  what value of that attribute to use for splitting

Classification and Regression
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Training examples that fall into the region :math:`R_m`

.. math:: \{ (x^{m_1}, t^{m_1}),...,(x^{m_k}, t^{m_k}) \}

*Classification* tree:

-  discrete output :math:`y \in \{1, ..., C\}`

-  after traversing the tree, the final leaf value :math:`y^m` is
   typically set to the most common value in
   :math:`\{t^{m_1}, ..., t^{m_k}\}` which is the set of labels in the
   region, i.e.

   .. math:: y^m = argmax_{t\in \{ 1, ..., C \}} \sum_{m_i}\mathbb{1}_{t} (t^{m_i}) 

   Where :math:`\mathbb{1} (x)` is the indicator function defined as:

   .. math:: \mathbb{1}_A: X\rightarrow \{ 0, 1 \}

   .. math::

      \mathbb{1}_A(x) \equiv
      \begin{cases}
      1,\ x\in A \\
      0,\ x \notin A
      \end{cases}

   *Regression* tree:

-  continuous output: :math:`y\in \mathbb{R}`

-  the leaf value :math:`y^m` typical set to the mean value in
   :math:`\{t^{m_1},...,t^{m_k}\}`

Train a decision tree
^^^^^^^^^^^^^^^^^^^^^

We want to find a simple tree that explains data well. A good enough
approach would be to use a greedy heuristic: start with an empty
decision tree and complete the training set by recursively “splitting”
the best attributes.

We will now discuss three ways to decide which split is the best.

Accuracy Gain
~~~~~~~~~~~~~

A *gain* is defined based on change in some criteria before and after a
split. Let us define *accuracy gain*.

-  suppose we have a region :math:`R`. Denote the misclassification
   error of that region as :math:`L(R)` which is the fraction of
   incorrect classification
-  we split :math:`R` into two regions :math:`R_1` and :math:`R_2` based
   on some attribute
-  the error after the split is:

   .. math:: \frac{|R_1|}{|R|}L(R_1) + \frac{|R_2|}{|R|}L(R_2)

   where :math:`|R|` is the number of samples in :math:`R`.
-  we define the accuracy gain as:

   .. math:: AG = L(R) - \frac{|R_1| L(R_1) + |R_2|L(R_2)}{|R|}

A big value of :math:`AG` means that the split is good. If the error
:math:`L(R)` after the split is as good as before, :math:`AG` is
:math:`0`, and if the split introduced more error then :math:`AG` is
negative.

We defined a function to measure how good a split is, let’s look at
another possibility inspired by information theory.

Basic of information theory and entropy
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Which coin result is more uncertain between those two?

-  0001000000000000010001
-  0101100101010011101010101

Entropy is a measure of expected “surprise”. How uncertain are we of the
value of a draw from this distribution?

.. math:: H(X) = -\mathbb{E}_{X\sim p}[\log_2 p(X)] = -\sum_{x\in X} p(x)\log_2p(x)

-  the greater the entropy, the less certain we are. The more certain we
   are, the less entropy

   -  remember that entropy is the measure of disorder

Meaning: we are taking the probability of the “surprise” of an event
:math:`E` with the formula :math:`\log(\frac{1}{p(E)})` which can be
rewritten as :math:`-\log(p(E))`. This formula means that the more
likely the event, the closes it’s surprise will be 0. The opposite is
true: the less probable the event, the greater the value of the log
function. Since we are taking the expected value, the more unexpected is
the probability of the event, the higher the entropy. The formula with
the sum is derived by directly applying the definition of expected value
:math:`\mathbb{E}[x]=\sum_{i=1}x_i p_i`

On high entropy, the variable has a more uniform-like distribution,
meaning that It is more difficult to predict an event (so It surprises
us). On low entropy, the distribution has peaks and valleys were some
events are frequent and some are not (so some values are more probable
than others and do not surprise us).

Entropy can be a better option than accuracy gain to measure certainty.

Information Gain
~~~~~~~~~~~~~~~~

Information Gain measures the expected reduction in entropy. It is
defined as

-  Entropy of region :math:`R` or parent node before the split:
   :math:`H(R)`
-  entropy of region :math:`R_1` and :math:`R_2` or leaf nodes after the
   split: :math:`H(R_1)` and :math:`H(R2)`
-  Information gain is defined as

   .. math:: IG = H(R) - \frac{|R_1|H(R_1) + |R_2|H(R_2)}{|R|}

The feature and the corresponding value with the highest information
gain will be selected for splitting.

Gini index
~~~~~~~~~~

Gini Index is another widely used metric for choosing a good split in
decision trees. The Gini index measures the “impurity” (or
non-homoneneity) at a given modes as

.. math:: GINI(R)=1-\sum_j [p(j|R)]^2

where :math:`p(j|R)` is the class frequency of class j in region R

-  intuitively, it aims to measure the probability of misclassifying a
   randomly chosen element
-  greater the value of the Gini index, the greater the changes of
   having misclassificaiton
-  thus, we will look for greater gini values

Overfitting
^^^^^^^^^^^

-  decision trees have a structure that is determined by the data
-  as a result they are flexible and can easily fit the training set,
   with high risk of overfitting
-  what we can do is cut branches of the tree and replaceing it by a
   leath node (*pruning*)

Limitations
^^^^^^^^^^^

-  you have exponentially less data al lower levels
-  a large tree can overfit the data
-  decision trees do not necessarly reach the global minima
-  mistakes at top-level propagate down tree

Decision trees can also be used for regression on real-valued outputs by
choosing the squared error rather than maximizing the information gain.

Comparison to KNN
^^^^^^^^^^^^^^^^^

Advantages and Decision Trees over KNN

-  good with descrete attributes
-  easily deals with missing vales
-  robust to scale of inputs
-  good when there are lots of attributes, but only a few are important
-  fast at test time
-  more interpretable

If some features are more important than others, you may want to choose
a decision tree.

Strengths:

-  fast and simple to implement
-  can convert to rules
-  allows for batch training

Disadvantages:

-  univariate feature split
-  requires fixed-length feature vectors
-  non-incremental (batch method)

Improvement to decision trees: Random Forests
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

*Bootstrapping* is a resampling technique that involves repeatedly
drawing samples from the dataset with replacement (the same element can
be selected multiple times)

-  this creates multiple datasets that introduce variability, reducing
   overfitting in models

*Bagging* (or Bootstrap Aggregation) involves training multiple decision
trees on different bootstrapped samples and averaging their outputs (for
regression) or majority voting (for classification)

-  In addition to bootstrapping, Random Forests introduce feature
   randomness, this descreases the correlation between each DT and
   increases its predictive accuracy on average. In other words, avoid
   very strong predictive features that lead to similar split in trees

Algorithm:

1. Draw multiple bootstrapped datasets from the original data
2. Train a DT on each dataset using a random subset of :math:`sqrt(d)`
   features at each split
3. Aggregate predictions:

   1. classification: majority vote
   2. regression: average predictions

Gradient Descent
----------------

Model-Based Machine Learning
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

1. Pick a model (hyperplace, decision tree…)
2. Pick a criterion to optimize
3. Develop a learning algorithm

   -  this should try and minimize the criteria, sometimes in a
      heuristic way, sometimes exactly

Let’s look at linear binary classification

1. Pick a model

   .. math:: 0 = b + \sum_{j=1}^{m}w_jf_j
2. Pick a criteria to optimize (aka objective function)

   .. math:: \sum_{i-1}^{n}\mathbb{1}[y_i(w*x_i+b) \le 0]
3. Develop a learning algorithm

   .. math:: argmin_{w, b}\sum_{i-1}^{n}\mathbb{1}[y_i(w*x_i+b) \le 0]

   Find :math:`w` and :math:`b` that minimize the 0/1 loss
   (i.e. training error)

Loss Functions
^^^^^^^^^^^^^^

How do we minimize the 0/1 loss? Finding :math:`w` and :math:`b` that
optimize the 0/1 loss is hard (in fact, NP-hard).

We want a differentiable (continuous) loss function so we get an
indication of direction of minimization. This family of functions are
called convex functions: the line segment between any two points on the
function is above the function.

Therefore, we want to find one such function that represents the 0/1
loss function, which we call *surrogate loss function*. There are many
such functions, we use the notation :math:`y` as the correct value and
:math:`y'` as the predicted value:

-  0/1 loss: :math:`l(y, y')=\mathbb{1}[yy' \le 0]`
-  Hinge :math:`l(y, y')= max(0,1-yy')`
-  Exponential: :math:`l(y, y') = exp(-yy')`
-  Squared loss: :math:`l(y, y') = (y -y')^2`

.. _gradient-descent-1:

Gradient Descent
^^^^^^^^^^^^^^^^

Pick a starting point :math:`w`. Repeat until loss doesn’t decrease in
any dimension:

-  pick a dimension
-  move a small amount in that dimension towards decreasing loss

   .. math:: w_j = w_j - \mu \frac{d}{dw_j}loss
-  :math:`\mu` is the learning rate

For example, let’s calculate the derivative of the loss function for the
exponential:

.. math:: \frac{d}{dw_i} loss = \frac{d}{dw_j} \sum_{i=1}^{n}exp(-y_i(wx_i+b))

.. math::  = \sum_{i=1}^{n}exp(-y_i(wx_i+b))\frac{d}{dw_i}

.. math:: = \sum_{i=1}^n -y_ix_{ij}exp(-y_i(wx_i+b))

So with the exponential choice of loss function we have the following
update rule:

.. math:: w_j = w_j + \mu \sum_{i=1}^n -y_ix_{ij}exp(-y_i(wx_i+b))

-  this may descend to a *local minima*.
-  there may be *saddle points* where the gradient is 0 even if we are
   not in a minimum, where some directions curve upwards and some curve
   downwards.

There are two types of gradient descent:

-  *Batch Gradient Descent*: the estimates are stable however you need
   to compute gradients over the entire training for one update.
-  *Stochastic Gradient Descent*: we sample only one data point from the
   training set and compute the gradient. The learning rate changes at
   each step, It typically decays linearly. A problem arises with flat
   error surfaces where the error would jump vividly. We can introduce a
   variable called *velocity* to counteract this, where the gradient
   updates the velocity.

It is often useful to compute the gradient on set of samples.

Gradient
^^^^^^^^

The gradient is the vector of partial derivates w.r.t all the
coordinates of the weights. For
:math:`f: \mathbb{R}^n \rightarrow \mathbb{R}` its gradient
:math:`\nabla f:\mathbb{R}^n \rightarrow \mathbb{R}^n` is defined at the
point :math:`p=(x_1, ..., x_n)` in n-dimensional space as the vector:

.. math:: \nabla f(p) = [\frac{df}{dx_i}(p)\ ...\ \frac{df}{dx_n}(p) ]

Explained to a programmer, the gradient is defined for each dimension
and It is the vector where each element is the derivative with respect
to that dimension. Formally, the gradient of a scalar function
:math:`f(x_1, x_2, x_3, ..., x_n)` is denoted :math:`\nabla f` where
:math:`\nabla` is the vector differential operator (known as del or
nabla). The gradient of :math:`f` is defined as the unique vector filed
whose dot product with any vector :math:`v` at each point :math:`x` is
the directional derivative of :math:`f` along :math:`v`. That is,

.. math:: (\nabla f(x))*v = D_vf(x)

For example, the gradient of the function
:math:`f(x, y, z)=2x + 3y^2 - sin(z)` is
:math:`\nabla f(x, y, z)=[2, 6y, -cos(z)]` or
:math:`\nabla f(x, y, z)=2i+6yj-cos(z)k` where :math:`i`, :math:`j`,
:math:`k` are the standard unit vectors in the direction :math:`x`,
:math:`y`, :math:`z`.

-  Each partial derivative measures how fast the loss changes in one
   direction

Support Vector Machines
-----------------------

Linear classifiers assume the data can be linearly separable. If this
does not hold, the chosen hyperplane will keep adjusting at each
iteration without ever converging. Let’s now discuss a particular type
of classifier: support vector machines (SVM).

Large margin classifiers
^^^^^^^^^^^^^^^^^^^^^^^^

We define the *margin* of a classifier as the distance from the
classification hyperplane to the closest points of either class. We call
*large margin classifiers* the classifiers that attempt to maximize this
measure.

We call the sets of “closest points” from the hyperplane with *support
vectors*. Note that for n dimensions, there will be at least :math:`n+1`
support vectors; this is because a plane is identified by :math:`n+1`
points in :math:`n` dimensions.

Therefore, large margin classifiers only use support vectors and ignore
all other training data.

Let’s formalize the large margin classifier with algebra.

We uniquely identify the decision hyperplane by a normal vector w and a
scalar b which determines which of the planes perpendicular to w to
choose:

.. math:: \vec{w}\vec{x} + b = 0

We are interested in maximizing the distance from the hyperplane to the
support vectors. Let us first find the distance from the hyperplane to a
point p. We know that the distance vector must be perpendicular to the
hyperplane, therefore It is parallel to the normal vector w, which when
normalized is :math:`\frac{\vec{w}}{||\vec{w}||}`.

Therefore, the distance between the hyperplane and :math:`p_1`, referred
to as :math:`r`, is the difference between :math:`p_1` and the closest
point in the hyperplane :math:`p_2`, which is the intersection between
the line parallel to the normal and point :math:`p1`:

.. math:: (1)\ r\frac{\vec{w}}{||\vec{w}||} = \vec{p_1} - \vec{p_2}

Moreover, since :math:`p2` lies on the hyperplane, It is ture that:

.. math:: (2)\ \vec{w}\vec{p_2} + b = 0

We find :math:`p2` from :math:`(1)`,
:math:`p_2 = p_1 - r\frac{\vec{w}}{||w||}`. We substitute :math:`p_2` in
:math:`(2)` and solve for r, the distance, and we get

.. math:: r = \frac{(\vec{w}\vec{p_1} + b) ||\vec{w}||}{\vec{w}\vec{w}}

Since :math:`\vec{w}\vec{w}=||w||^2`, this can be easily demonstrated
because the modulo function uses the generalized pythagorean theorem, we
get:

.. math:: r = \frac{(\vec{w}\vec{p_1} + b)}{||\vec{w}||}

We just demonstrated the formula for finding the distance between a
point and a plane. We now define the *classification function* as
:math:`f(x)= sign(\vec{w}\vec{x} + b)`, It will be :math:`+1` or
:math:`-1` based on the sign of the equation. Intuitively, points on one
side of the plane should have a positive output and points on the other
side should have a negative one.

We want to maximize this distance, but the value is positive or negative
depending on where the point is, hence we multiply the hyperplane
equation times the expected classification in roder to make the distance
always positive (labels are either :math:`-1` or :math:`1`). Indeed, If
we assign the label :math:`y_i=-1` for the negative distance points, we
will always get a positive output (negative times negative is negative,
and positive times positive is positive). We define the *functional
margin* as double such quantity: this represents the distance between
the two closest points from the plane with different labels:

.. math:: margin = 2\frac{y_i(\vec{w}\vec{x_i}+b)}{||\vec{w}||}

For convenience, we require that the distance between the hyperplane and
the support vectors is 1, therefore
:math:`y_i(\vec{w}\vec{x_i}+b) \ge 2 \forall i` because negative
distances will be multiplied by :math:`y_i` which is also negative,
resulting in a positive value all the time, and a greater than :math:`1`
because of the requirement.

For the support vectors, the following holds:

.. math:: margin = \frac{1}{||\vec{w}||}

Maximizing the margin
^^^^^^^^^^^^^^^^^^^^^

We want to maximize this margin, therefore we need to minimize
:math:`\frac{1}{2}||\vec{w}||` with the constraint that
:math:`y_i(\vec{w}\vec{x_i}+b) \ge 1\ \forall i`. We may as well
minimize :math:`\frac{1}{2}||\vec{w}||^2` which is an example of a
*quadratic optimization problem*

.. math::  min_{w, b}\ \frac{1}{2} ||w||^2,\ y_i(\vec{w}\vec{x_i}) \ge 1 \forall i 

Soft margin classification
^^^^^^^^^^^^^^^^^^^^^^^^^^

We may have data that is not perfect, for example we may have some
values that lay on one side of the hyperplane but they are classified as
the other, so :math:`y_i(\vec{w}\vec{x_i}+b) \ge 1 \forall i` does not
hold since you may have :math:`\vec{w}\vec{x_i}+b \le 1` and
:math:`y_i \ge 1` or the opposite.

To address this cases, we introduce *slack variabes* which are scalar
values assigned for each :math:`x_i`, and the *regularizaion parameter*
:math:`C > 0`:

.. math::  min_{w, b} ||\vec{w}||^2 + C \sum_{i} \zeta_i 

subject to:

.. math:: y_i(\vec{w}\vec{x_i} + b) \ge 1 - \zeta_i \forall i, \zeta_i \ge 0

with this correction, the values are “allowed to have mistakes”, the
margin is reduced by :math:`\zeta` if :math:`\zeta < 1` or are moved to
the other side of the hyperplane if :math:`\zeta > 1`. :math:`C`
determines how strong are those corrections, that is the “trade off”
between the slack variable penalty and the margin.

-  small C allows constrains to be easily ignored in order to have a
   larger margin
-  large C makes constraints hard to ignore in order to get a narrow
   margin

   -  if C goes to infinity, we have hard margins.

We are now interested into calculating these slack variables. The first
observation we make is that if the constraint is already satisfied,
meaning that if :math:`y_i(\vec{w}\vec{x_i} + b) \ge 1` and the value
has not been misclassified, then we don’t need any correction and
:math:`\zeta = 0`. Otherwise, we want to correct the value by moving it
on the other side, plus the distance to the margin 1, so
:math:`1 - y_i(\vec{w}\vec{x_i}+b)`. We are subtracting because if the
value is misclassified, then It’s distance from the hyperplane times
It’s label is going to be a negative value (one of them nedds to be
positive and the other negative in order to have a misclassification).

Therefore:

.. math:: \zeta = 0\ if\ y_i(\vec{w}\vec{x_i}+b) \ge 1

.. math:: \zeta = 1 - y_i(\vec{w}\vec{x_i}+b)\ otherwise

which is the same as the following, using a notation introduced in
previous lessons:

.. math:: \zeta = max(0, 1-y_i(\vec{w}\vec{x_i}+b)) = max(0, 1-yy')

If you recall from the lesson of Gradiente Descent, this is the hinge
loss function.

With this result, the objective is now to minimize the following:

.. math:: min_{w, b} ||\vec{w}||^2 + C \sum_i max(0, 1 - y_i(\vec{w}\vec{x_i} +b))

.. _optimization-problems-1:

Optimization Problems
---------------------

Cases of optimization problems
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For future analisys, It is useful to discuss what are the main classes
of optimization problems:

-  \_linear programming) (LP): linear problem, linear constraints.

.. math:: min_{x} c^Tx\ s.t.\ Ax = b, x \ge 0

-  *quadratic programming* (QP): quadratic objective and linear
   constraints, it is convex if the matrix :math:`Q` is positive
   semidefinite, that is the real number :math:`x^TQx` is positive or
   zero for every nonzero real column vector :math:`x`, where
   :math:`x^T` is the row vector transpose of :math:`x`.

.. math:: min_{x} c^Tx + \frac{1}{2}x^TQx\ s.t\ Ax = b, Cx \ge d

-  *nonlinear programming* (NLP): in general non-convex.

Solving quadratic problems - Lagrange multipliers
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Quadratic optimization problems such as the one discussed above are a
well-known class of mathematical programming models with several
algorithms. We will now introduce a method so solve such problems using
the Lagrange multiplier, that is a strategy for finding the local maxima
and minima of a function subject to equation constraints.

Given a function to optimize :math:`f(x)`, a constraint :math:`g(x)` and
an optimal solution :math:`x_*` of the function that respects the
contraints, there exists a *lagrangian multiplier* :math:`\lambda` such
that:

.. math:: \frac{df(x_*)}{dx_*} = \lambda \frac{dg(x_*)}{dx_*},\ g(x) = 0

Or equivalently:

.. math:: \frac{df(x_*)}{dx_*} - \lambda \frac{dg(x_*)}{dx_*} = 0,\ g(x) = 0

We call this the lagrangian function or *Lagrangian*:

.. math:: L(x) = f(x) - \lambda g(x)

Let’s now apply this knowledge in our problem. Let
:math:`f(x)=||\vec{w}||^2` and
:math:`g(x, b, w)=y_i(\vec{w}\vec{x_i}+b)-1`, using :math:`a` as the
lagrangian multiplier:

.. math:: (a) L(x, \vec{w}, b, \vec{a}) = \frac{1}{2}||\vec{w}||^2 - \sum_i a_i (y_i(\vec{w}^T\vec{x_i} + b) - 1)

This is an example of Lagrangian dual problem, where we need to maximize
the Lagrangian multipliers to minimize :math:`w` and :math:`b`. We now
derivate with respect to :math:`w` and :math:`b` and set them equal to
:math:`0`:

.. math:: (b)\ \vec{w} - \sum_i a_i y_i x_i = 0

.. math:: (c)\ \sum_i a_i y_i = 0

From :math:`(b)` we get :math:`\vec{w} = \sum_i a_i y_i x_i`. We now
substitute the new :math:`(b)` in :math:`(a)`, observing that
:math:`||w||^2 = w^Tw`:

.. math:: L(x, \vec{a}, b) = \frac{1}{2}\sum_i \sum_j a_i a_j y_i y_j x_i x_j - (\sum_i \sum_j a_i a_j y_i y_j x_i x_j - b\sum_i a_i j_i - \sum_i a_i) 

.. math::  = -\frac{1}{2}\sum_i \sum_i \sum_j a_i a_j y_i y_j x_i x_j - (-b\sum_i a_i y_i - \sum_i a_i) 

The second term is :math:`0` because of :math:`(c)`, so It can be
eliminated, finally we have:

.. math::  L(x, \vec{a}) = \sum_i a_i -\frac{1}{2}\sum_i \sum_j \sum_j a_i a_j y_i y_j x_i x_j 

such that :math:`\sum_i a_i y_i = 0, 0 \le a_i \le C\ \forall i`.

This is the final equation that we need to maximize over :math:`a_i` to
minimize w and b. To recap, we turned the original optimization problem
:math:`min_{w, b} ||\vec{w}||^2` to a problem depending only on
lagrangian multipliers, which is faster to compute. We let the computer
solve this and get the :math:`a_i` values, after that we can find
:math:`w` using :math:`(b)` and b from :math:`y_k = wx_k + b` for any
:math:`k` and using again :math:`w` from :math:`(b)`.

Finally, to make predictions, we use the perceptron formula with
:math:`(b)`:

.. math:: (d)\ f(x) = \sum_i a_iy_i x_i x + b

-  each non-zero :math:`a_i` indicates that the corresponding
   :math:`x_i` is a support vector.

Non linear SVM - Kernel Trick
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

What if the data is not linearly separable? In such situation we can map
data to a higher-dimensional space where the training set is separable.

.. math:: \Phi: X \rightarrow H

.. math:: h=\phi(x)

We notice that the linear classifier (d) relies on the product between
:math:`x_i` and :math:`x`. We can abstract this product to happen in a
higher dimension using a function called Kernel which computes the dot
product over some higher-dimensional feature mapping function
:math:`\phi(x)`:

.. math:: K(x_i, x_j) = \phi(x_i)\cdot \phi(x_j)

Therefore :math:`(d)` becomes:

.. math::  f(x) = \sum_i a_iy_i K(x_i, x) + b 

Mercer’s Theorem: every positive semidefinite symmetric function is a
kernel

There are multiple types of kernels, such as

-  linear: :math:`K(x_i, x_j) = x_i^T x_j`
-  polinomial of power p: :math:`K(x_i, x_j) = (1+x_i^T x_j)^p`
-  gaussian: :math:`K(x_i, x_j) = e^{\frac{|x_i-x_j|^2}{2\sigma ^2}}`

To recap, kernels are generalization of dot products to arbitrary
domains.

Regularization
--------------

A recap on model based machine learning:

1. Pick a model

   .. math:: 0=b+\sum_{j=1}^mw_if_i
2. Pick a criteria to optimize

   .. math:: \sum_{i=1}^n\mathbb{1}[y_i(wx_i+b)\le 0]
3. Develop a learning algorithm

   .. math:: argmin_{w, b}\sum_{i=1}^n\mathbb{1}[y_i(wx_i+b)\le 0]

-  repeat: pick a dimension and move a small amount towards the opposite
   of the derivative

Regularizer
^^^^^^^^^^^

A *regularizer* is an additional criterion to the loss function to make
sure that we do not *overfit*

.. math:: argmin_{w, b}\sum_{i=1}^nloss(yy')+\lambda regularizer(w, b)

-  we want to bias the model so that it prefers certain types of weights
   over others
-  note that is I sum two convex functions, the result is also convex.
   We want a convex regularizer. If the function is convex, there is
   usually an easy solution.

Generally, we do not want huge weights: if weights are large, a small
change in a feature can result in a large change in the prediction

So, how do we encourage small weights or penalize large weights?

Common regularizers
^^^^^^^^^^^^^^^^^^^

Sum of the weights

.. math:: r(w, b)=\sum |w_j|

Sum of the squared weights

.. math:: r(w, b)=\sqrt{\sum |w_j|^2}

-  this penalizes large values more compared to sum of weights

In general, we can call this formula *p-norm* or
:math:`L_p (L_1, L_2, ....)`:

.. math:: r(w, b)=\sqrt[p]{\sum |w_j|^p}=||w||^p

Using Gradient Descent
^^^^^^^^^^^^^^^^^^^^^^

Example using 2-norm:

.. math:: argmin_{w, b}\sum_{i=1}^n exp(-y_i(wx_i+b))+\frac{\lambda}{2}||w||^2

.. math:: \frac{d}{dw_j}equation = -\sum_{i=1}^n y_ix_{ij}exp(-y_i(wx_i+b))+\lambda w_i

We can multiply all of this by a constant to control the learning rate.

Note that gradient descent is not the only minimization method.

Logistic Regression
^^^^^^^^^^^^^^^^^^^

Log loss or binary cross-entropy loss

.. math:: L(w) = -\sum_{i=1}^n [y_i\log(\hat{y_i})+(1-y_i)\log(1-\hat{y_i})]

where

.. math:: \hat{y_i} = \sigma (x_i^Tw)

and

.. math:: \sigma (z)=\frac{1}{1+e^{-z}}

.. _unsupervised-learning-1:

Unsupervised Learning
---------------------

In unsupervised learning we observe data from an unknown distribution
without class labels. It is quite useful for the following tasks:

-  *dimensionality reduction*: find :math:`f: x\rightarrow y` such that
   :math:`dim(x)<<dim(y)`
-  *clustering*: find :math:`f: x\rightarrow \mathbb{N}` that maps an
   input with a cluster index.
-  *density estimation*: find the probability distribution that best
   fits the data.

A technique that is widely used for dimensionality reduction, lossy data
compression, feature extraction and data visualization is called
Principal Component Analysis, which we will now discuss.

Principal Component Analysis
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In Principal Component Analysis, or PCA for short, the data is linearly
transformed onto a new coordinate system such that the directions
(principal components) capturing the largest variation in the data can
be easily identified. To reduce dimensionality, we consider :math:`k`
directions with largest variation and project the points onto those.

The idea of the algorithm is the following:

1. Find orthogonal directions of maximum variance (eigenvectors)
2. change coordinate system
3. drop dimensions of least variance

To understand this, first we need to revise some linear algebra theory.

Recap: Linear algebra
^^^^^^^^^^^^^^^^^^^^^

The *variance* is the measure of the deviation from the mean of a point,
and is calculated as:

.. math:: Var(X)= \mathbb{E}[(X-\mu)^2] =  \frac{1}{n}\sum_{i=1}^n (x_i - \mathbb{E}[t])^2

The *covariance* is the measure of the linear relationship between two
variables with respect to each other and is calculated as:

.. math:: Cov(X, Y) = \mathbb{E}[(X- \mathbb{E}[X])(Y - \mathbb{E}[Y])]= \frac{1}{n}\sum_{i=1}^n (x_i - \bar x)(y_i -\bar y)^T

You could think of variance as the covariance of a random variable with
itself:

.. math:: Var(X)=Cov(X, X)

An *eigenvector* or *characteristic vector* is a vector that has its
direction unchanged (or reversed) by a given linear transformation. More
precisely, an eigenvector :math:`v` of a linear transformation :math:`T`
is scaled by a constant factor :math:`\lambda` when the linear
transformation is applied to it: :math:`Tv = \lambda v`. The
corresponding *eigenvalue* or *characteristic value* is the multiplying
factor :math:`\lambda`. Eigenvalues can be found by solving:

.. math:: det(A-\lambda I) = 0

and eigenvectors by solving:

.. math:: (A-\lambda I)v =0

Now suppose you have a matrix :math:`A` with :math:`n` linearly
independent eigenvectors :math:`v_1, v_2, ..., v_n` which associated
eigenvalues :math:`\lambda _1, \lambda _2, ..., \lambda _n`. Define a
square matrix :math:`Q` whose columns are :math:`n` linearly independent
eigenvectors of :math:`A`, :math:`Q=[v_1 v_2 ... v_n]`. Since each
column of :math:`Q` is an eigenvector of :math:`A`, right multiplying
:math:`A` by :math:`Q` scaled each column of :math:`Q` by its associated
eigenvalue:
:math:`AQ = [\lambda_1 v_1\ \lambda_2 v_2\ ... \ \lambda _n v_n]`. We
define a diagonal matrix :math:`\Lambda` where each diagonal element
:math:`\Lambda _{ii}` is the eigenvalue associated with the i-th column
of :math:`Q`. Then:

.. math:: AQ=Q\Lambda

therefore:

.. math:: A = Q\Lambda Q^{-1}

moreover, if we assume that Q is a unit matrix, meaning
:math:`QQ^T = Q^T Q = I`, then :math:`A = Q\Lambda Q^T`. This is
referred to as *eigenvalue decomposition*.

Back to PCA
^^^^^^^^^^^

Armed with this knowledge, we can finally proceed to discuss principal
component analysis. The i-th principal component can be taken as a
direction orthogonal to the first :math:`i-1` principal components that
maximizes the variance of the projected data. They can also be thought
as a sequence of :math:`p` unit vectors, where the i-th vector is the
direction of a line that best fits the data while being orthogonal to
the first :math:`i-1` vectors. A best-fitting line is defined as the one
that minimized the average squared perpendicular distance from the
points to the line. We will use the first definition now.

Let’s take the projection :math:`t_i` of a point :math:`x_i` into the
unit vector :math:`w` centered in :math:`c`:

.. math:: t_i = (x_i-c)^Tw 

Noting that:

.. math:: \mathbb{E}(t)= \sum_{i=1}^nt_i = \frac{1}{2}\sum_{i=1}^n (x_i -c)^Tw = \bar{x}^Tw - c^Tw\ (1)

The variance of such points is then:

.. math:: Var(t)=\frac{1}{n}\sum_{i=1}^n (t_i - \mathbb{E}[t])^2 =^{(1)} \frac{1}{n}\sum_{i=1}^n [(x_i - \bar x )^T w]^2 = 

.. math::  =^{\bar x_i =^{def}x_i - \bar x} \frac{1}{n}\sum_{i=1}^n (\bar x_i^T w)^2 =  \frac{1}{n} \sum_{i=1}^n (w^T\bar{x}_i)^2 = 

.. math::  \frac{1}{n} \sum_{i=1}^n (w^T\bar{x}_i)(\bar{x}_i^Tw) = \frac{1}{n} \sum{w^T}{\bar{x}_i\bar{x}_i^T w} = w^T[\frac{1}{n}\bar X \bar X^T]w = w^TCw

Where :math:`C` is the covariance. We are trying to find the direction
:math:`w` that maximizes the variance along said direction:

.. math:: argmax\ w^T C w

Such that:

.. math:: \ w^Tw=1

Let’s try to solve this maximization problem using the Lagrangian
function:

.. math:: L(w, x)=w^TCw+\lambda (1-w^Tw)

Lets derivate with respect to :math:`w` and set the derivative equal to
:math:`0`, noting that
:math:`\frac{d}{dw}w^Tw=\frac{d}{dw}||w^2||=\frac{d}{dw}\sum_{i}w_i^2=\sum_{i}2w_i=2w`:

.. math:: \frac{d}{dw}L(w, x)=2Cw-2\lambda w=0

Then:

.. math:: Cw=\lambda w

We notice that the Lagrangian coefficients are eigenvalues, and
:math:`w` are eigenvectors of the covariance matrix (!!!) It is also
true that:

.. math:: w^TCw=\lambda

This means that the variance will be maximum then we set :math:`w` as
the eigenvector having the largest eigenvalue :math:`\lambda`. This
eigenvector is known as the *first principal component*.

-  this generalizes to :math:`i` dimensions

   .. math:: w_i \in argmax \{ w^T C w: w^T w =1, w \bot w_i\ for 1 \le j < i \}

Principal Component Analysis using eigenvalue decomposition
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Algorithm:

-  Input: Data points :math:`X=[x_1, ...., x_n]`
-  Centering: :math:`\bar X = X - \frac{1}{n}X1_n1_n^T`
-  Compute covariance matrix: :math:`C=\frac{1}{n}\bar X \bar X^T`
-  Eigenvalue decomposition: :math:`Q, \lambda = eig(C)`
-  output: Principal components :math:`W = Q = [q_1, ..., q_m]` and
   variances :math:`\lambda = (\lambda _1, ..., \lambda _m)`

Now that we can calculate the principal components of some data points,
we can take the first :math:`k` and project the data onto those, with
:math:`k` smaller than the original number of dimensions. We can treat
:math:`k` as a parameter in our training process to find the best value.
We could also compute the *cumulative proportion of explained variance*,
which is given by
:math:`\frac{\sum_{j=1}^k \lambda_j}{\sum_{j=1}^m C_{jj}}`, to estimate
the amount of information loss.

PCA using Singular Value Decomposition
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Here is presented an alternative solution to PCA. Singular Value
Decomposition is a factorization o a real or complex matrix into a
rotation, followed by a rescaling followed by another rotation.

.. math:: A = USV^T

It generalizes eigenvalue decomposition since SVD can be done on every
:math:`m\times n` matrix, whereas eigenvalue decomposition can be
applied to square diagonizable matrices. In fact:

.. math:: A^TA=(VS^TU^T)(USV^T)=V(S^TS)V^T=V\frac{C}{n}V^T

We have a similar function as before, the variance again, and :math:`V`
are the eigenvectors.

Algorithm:

-  Input: Data points :math:`X=[x_1, ..., x_n]`
-  Centering: :math:`\bar X = X - \frac{1}{n}X1_n1_n^T`
-  SVD decomposition: :math:`U, S, V = SVD(\bar X)`
-  Output: Principal components :math:`U = [u_1, ..., u_k]` and
   variances :math:`(\frac{s_i^2}{n}, ..., \frac{s_k^2}{n})` since
   :math:`C = \frac{1}{n} \bar X \bar X^T = \frac{1}{n}USV^TUSV^T= U\frac{S^2}{n}U^T`

Kernel PCA (KPCA)
^^^^^^^^^^^^^^^^^

By using the kernel trick one can apply PCA in a higher dimensional
space, yielding a non-linear transormation in the original space

Other dimensionality reduction techniques
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

-  PCA: find projection that maximize the variance
-  Multidimensional Scaling: find projection that best preserves
   inter-point distances
-  LDA (Linear Discriminan Analysis): Maximizing the component axes for
   class-separation.

.. _limitations-1:

Limitations
^^^^^^^^^^^

-  the data must be linearly separable (which is a strong assumption)

Clustering
----------

Given unlabeled data, we want to group them into clusters. The first
thing to think about is how should these clusters be represented. We may
want to model a cluster as a circumference where all the data inside It
belongs to the same cluster, or maybe an ellipse may be a better choice
for some problems. Some other data may need a completely another
structure. Ultmatively, how we represent the cluster will characterize
the algorithm that we will develop. In this chapter we will discuss four
techniques to achive this.

Some complications rise when discussing representation of data, how to
measure similarity or distance, is it a flat clustering or hierarchical
and is the number of clusters known a priori.

Let’s start by categorizing *hard clustering* where each example belongs
to exactly one cluster, and *soft clustering* where an example can
belong to more than one cluster (probabilistic).

K-means clustering
^^^^^^^^^^^^^^^^^^

First, we are assuming that we know the number of clusters. This is a
strong assumption to make and may be impossible for some problems. Our
goal is then to find an assignment of data points to clusters, as well
as a set of vectors :math:`\{u_k\}`, such that the sum of the squares of
the distances of each data point to its closest vector :math:`u_k`, is a
minimum. We can think of :math:`u_k` as the center of a cluster
:math:`C`.

.. math:: min_{C_1, ..., C_k}\sum_{j=1}^kV(C_j)

-  the variation is typically given by
   :math:`V(C_j) = \sum_{i\in C_j} ||x_i-u_j||^2` which is the euclidean
   distance squared.
-  the *centroid* is computed with
   :math:`u_j = \mathbb{E}_{c\in C}[x\in C] = \frac{1}{|C_j|}\sum_{i\in C_j} x_i`

The algorithm
~~~~~~~~~~~~~

::

   Initialization: Use some initialization strategy to get
   some initial cluster centroids u1,...,uk

   while clusters change, do
       Assign each datapoint to the closest centroid forming
       new clusters

           Cj = i in N such taht j = argmin_l(xi - ul)

       Compute cluster centroids u1,...,uk

The algorithm is guaranteed to converge, but not to find the global
minimum.

Initial Centroid Selection
~~~~~~~~~~~~~~~~~~~~~~~~~~

-  random selection
-  points least similar to any existing center
-  try multiple starting points

Running time
~~~~~~~~~~~~

-  assignment: :math:`O(kn)` time
-  centroid computation: :math:`O(n)` time

In this case, euclidian distance is not the best so we use *consine
similarity*

.. math:: sim(x, y)=\frac{x*y}{|x||y|}

Expectation Maximization
^^^^^^^^^^^^^^^^^^^^^^^^

If we restrain our problem by assuming that the clusters are formed as a
mixture of Gaussians (elliptical data) and we assign data to a cluster
with a certain probability (soft clustering) we can use the *Expectation
Maximization* (EM) algoritm. The algorithm proceeds as follows:

-  Start with some initial cluster centers
-  Iterate

   -  Soft assign points to each cluster by calculating the probability
      of each point belonging to each cluster :math:`p(\theta _c | x)`.
   -  Train: Recalculate the cluster centers by calculating the maximum
      likelihood cluster centers given the current soft clustering
      :math:`\theta _c`.

A Gaussian (ellipse) in 1 dimension is defined as:

.. math:: f(x)=\frac{1}{\sigma \sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma ^2}}

A Gaussian in :math:`n` dimensions is defined as:

.. math:: N[x;\mu , \Sigma] = \frac{1}{(2\pi)^{d/2}\sqrt{det(\Sigma)}}exp[-\frac{1}{2}(x-\mu)^T\Sigma ^{-1}(x-\mu)]

We learn the means of each cluster (i.e. the center) and the covariance
matrix (i.e. how spread out it is in any given direction).

Intuitively, each iteration of Expectation Maximization increases the
likelihood of the data and is guaranteed to converge (though to a local
optimum).

Spectral Clustering
^^^^^^^^^^^^^^^^^^^

In case of non-gaussian data, we can use a technique called *spectral
clustering* where we group points based on links in a graph.

We first create a fully connected graph or a k-nearest neighbor graph
(each node is only connected to its K closest neighbors). Alternatively,
we can create a graph with some notion of similarity among nodes, for
example using a gaussian kernel:
:math:`W(i, j)=exp[\frac{-|x_i-x_j|^2}{\sigma ^2}]`.

We then partition the graph by cutting the graph: we want to find a
partition of the graph into two parts :math:`A` and :math:`B` where we
minimize the sum of the weights of the set of edges that connect the two
groups, aka :math:`Cut(A, B)`. We observe that this problem can be
formalized as a discrete optimization problem and then relaxed in the
continuous domain and become a generalized eigenvalue problem.

Hierarchical Clustering
^^^^^^^^^^^^^^^^^^^^^^^

We are interested in producing a set of nested clusters organized as a
hierarchical tree, also called *dendrogram*.

The idea of the algorithm is to first mege very similar instances and
then incrementally build larger clusters out of smaller clusters. The
algorithm goes as follows:

-  Initially, each instance has its own cluster
-  Repeat

   -  Pick the two closest clusters
   -  Merge them into a new cluster
   -  Stop when there is only one cluster left

Neural Networks
---------------

Previously we have discussed perceptrons as a non-linear parameterized
function with restricted output range. It predicts the output by
learning the weights while considering a bias, more specifically it
associates one weight per input and multiplies them together.

.. math:: a=h(\sum_i w_ix_i+b)

Perceptrons are great and easy to understand, however they assume the
input data is linearly separable. Indeed, in 1969 Minsky and Papert
showed that an exclusive OR (XOR) cannot be solved with a perceptron.
This limitation seemd to halt the development of the field, and
commenced what is now known as the “AI Winter”. Only in 1986 progress
was made with a solution that would change the world: *multi-layer
perceptrons*.

In essence, multi-layer perceptrons are a set of densly connected
perceptrons (aka neurons) organized in layers. Input goes from the first
layer to the next until the last one where the output is collected, if
each neuron is connected to all the neurons in the previous layer then
we refer to the network as a *fully connected network*. This design was
inspired by neuroscience by how the brain manages to understand complex
input through billions and billions of connections between neurons.

Let’s now further formalize a multi-layer perceptron, aka a *neural
network*. Each neuron belongs to a layer :math:`l\in \{ 0, ..., L \}`
where :math:`0` is the *input* layer and :math:`L` is the *output*
layer. All the layers in between are called *hidden layers*. The symbol
:math:`z^{(l)}_i` indicates the output of the :math:`i`-th neuron in the
layer :math:`l`. A single neuron on layer :math:`l` takes the results
:math:`z_{i}^{(l-1)}` from the :math:`i` nodes of the :math:`(l-1)`
layer and sums them, multiplying them by the weights
:math:`w_{ij}^{(l)}`, and adds a bias :math:`b_l`. We call this value
:math:`a_i^{(l)}`:

.. math:: a_{i}^{(l)}(x, w)=\sum_j w_{ij}z_j^{(l-1)}(x, w)+b_l

The node then passes this result to a non-linear activation function
:math:`h(x)`, we call this number :math:`z_{i}^{(l)}`:

.. math:: z_i^{(l)}(x, w)=h(a_i^{(l)}(x, w))

There are many non-linear activation function, a popular one is called
*Rectified Linear Units* aka ReLU and It looks like this:

.. math:: ReLU(x)=max(0, x)

The output layer is usually multiplied by a :math:`\sigma` function that
transforms the outputs to a probability or smooth the value, such as the
*sigmoid* function:

.. math:: \sigma(x)= \frac{1}{1+exp(-x)}

or the *softmax* function:

.. math:: \sigma (z)_i = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}

For example, a multi layer perceptron with one input, one hidden and one
output layer takes the form:

.. math:: y_k(x, w)=\sigma (\sum_{j=2}^M w_{kj}^{(2)}h(\sum_{i=1}^D w_{ji}^{(1)}x_i + b_1) + b_{2}

The process of evaluating the previous formula can be interpreted as
*forward propagation* of information through the network, for this
reason we also call this types of networks a *feed forward* network.

We know how to find the output from the inputs, we will now discuss how
to train the network. We cannot train the multi player perceptron like
we have seen for a single perceptron because we do not know the desired
target output for the hidden layers. We will see how this is solved
through a technique called *backpropagation*.

Training with backpropagation
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Given training samples
:math:`T=\{ (x_1, y_1), (x_2, y_2), ..., (x_n, y_n) \}`, we want to
adjust all the weights of the network :math:`\Theta` such that an error
(also called loss) function :math:`E(\cdot)` is minimized.

.. math:: min_{\Theta} \sum _i E^{(L)}(y_i, f(x_i;\Theta))

Where :math:`y_i` is the expected output of the :math:`i`-th neuron.
There are many choices for an error function, such as square loss:

.. math:: E(x, w)^{(L)}=\frac{1}{2}\sum_i (y_i-z_i^{(L)}(x, w))^2

or cross entropy:

.. math:: E(x, w)^{(L)} = -\sum_i y_i \log(z_i^{(L)}(x, w))

For training will again use gradient descent, however we need a way to
propagate the error in order to compute the gradient of the hidden
layers. To do so we use an algorithm called backpropagation, which is
composed of the following steps:

1. *Feedforward propagation*: Accept input :math:`x_i`, then pass
   through the intermediate stages and obtain the output.
2. Use the computed output to compute a *scalar cost* depending on the
   loss function.

In order to update the weights based on the error, we want to find the
partial derivative of the error with respect to a weight :math:`w_{ij}`,
and we write :math:`\frac{\partial E(x, w)^{(l)}}{\partial w_{ij}}`. We
can apply the chain rule :math:`D(f(g(x)))=f'(g(x))g'(x)` which can be
rewritten as
:math:`\frac{\partial f}{\partial g}=\frac{\partial f}{\partial g}\frac{\partial g}{\partial x}`
to the error function:

.. math:: \frac{\partial E^{(L)}}{\partial w_{ij}}=\frac{\partial E^{(l)}}{\partial z_i^{(l)}}\frac{\partial z_i^{(l)}}{\partial a_i^{(l)}}\frac{\partial a_i^{(l)}}{\partial w_{ij}}

Let’s analyze all three of the factors:

.. math:: \frac{\partial E^{(L)}}{\partial z_i^{(l)}}=\frac{\partial}{\partial z_i^{(l)}}\frac{1}{2}\sum_i (y_i-z_i^{(l)}(x, w))^2=-(y_i-z_i^{(l)})

.. math:: \frac{\partial z_i^{(l)}}{\partial a_i^{(l)}}=\frac{\partial h}{\partial a_i^{(l)}}

.. math:: \frac{\partial a_i^{(l)}}{\partial w_{ij}}=\frac{\partial}{\partial w_{ij}}\sum_j w_{ij}z_j^{(l-1)}(x, w)=z_j^{(l-1)}

So overall, for the first layer you can use:

.. math:: \frac{\partial E^{(L)}}{\partial w_{ij}}=-\frac{\partial h}{\partial a_i^{(l)}}(y_i-z_i^{(l)})z_j^{(l-1)}

Where the derivate of the activation function depends on the function.
:math:`(y_i-z_i^{(l)})` is often referred to as :math:`\delta_i^{(l)}`.

For the hidden layers you do not know the expected output :math:`y_i`
directly, so you use the formula:

.. math:: \frac{\partial E^{(l)}}{\partial w_{ij}}=-\frac{\partial h}{\partial a_i^{(l)}}(\sum_j\delta^{(l+1)}_iw_{ij}^{(l+1)}) z_j^{(l-1)}

We can finally perform gradient descent like we discussed in Its own
chapter.

Example
^^^^^^^

We will relax the notation now. Consider a two-layer network (that does
not count the input layer). Given:

.. math:: h(a)\equiv tanh(a)

.. math:: tanh(a)=\frac{e^a-e^{-a}}{e^a+e^{-a}}

.. math:: h'(a)=1-h(a)^2

.. math:: E^{(L)} = \frac{1}{2}\sum_{i} (y_i - z_i^{(L)})^2

where :math:`z_i^{(L)}` is the activation of output unit :math:`i`, and
:math:`y_i` is the corresponding target, for a particular input pattern
:math:`x_n`.

For each pattern in the training set in turn, we first perform forward
propagation using:

.. math:: a_i^{(0)} = \sum_{i=1}^D w_{li}^{(0)}x_i

.. math:: z_i^{(0)} = tanh(a_i^{(0)})

.. math:: a_j^{(1)} = \sum_{j=1}^M w_{ij}z_i^{(0)}

Next we compute the :math:`\delta`\ ’s for each output unit using:

.. math:: \delta _i^{(1)} = y_i - z_i^{(1)}

Then we backpropagate there to obtain :math:`\delta`\ s for the hidden
units using:

.. math:: \delta_j^{(0)} = (1-(z_j^{(1)})^2)(\sum_{k=1}^K w_{kj}\delta_k^{(1)})z_k^{(0)}

Finally, the derivatives with respect to the first-layer and
second-layer weights are given by:

.. math:: \frac{\partial E_i^{(1)}}{\partial w_{ji}}=\delta_i^{(1)}z_j^{(0)},\ \frac{\partial E_j^{(0)}}{\partial w_{kj}}=\delta _k^{(0)}x_j

To summarize, with a simpler notation:

1. Apply an input vector :math:`x_n` to the network and forward
   propagate through the network using :math:`a_j=\sum_iw_{ji}z_i` and
   :math:`z_j=h(a_j)` to find the activations of all the hidden and
   output units
2. Evaluate the :math:`\delta_k` for all the output units using
   :math:`\delta_k=y_k-z_k`
3. Backpropagate the :math:`\delta`\ ’s using
   :math:`\delta_j=h'(a_j)\sum_k w_{kj}\delta_k` to obtain
   :math:`\delta_j` for each hidden unit in the network
4. Use :math:`\frac{\partial E_n}{\partial w_{ji}}=\delta_jz_i` to
   evaluate the required derivatives

Convolutional Neural Networks
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

In computer vision, we have a lot of important spacial information we
want to model, however this happens to be really difficult for neural
network as were described previously. The problem raises from the fact
that it is difficult to pass an image as input to a neural network. One
possibility would be to set an input node for each pixel, however this
has many problems primarily because the input layer would be huge (a 500
by 500 image will have 250000 inputs) and all the spacial information
would be lost, like being able to encode what is nearby a pixel. For
these reasons, a special solution was needed.

By the same time backpropagation was discovered, *convolutional neural
networks* were proposed as a solution to the problem inspired by the
mammalian visual cortex. This type of neural networks use convolution in
place of general matrix multiplication in at least one of their layers.
A convolution is a general purpose filter operation for image where a
kernel matrix is applied to an image and the central pixel is determined
by adding the weighted values of all its neighbors together, producing a
*feature map*.

.. math:: S(i, j) = (I*K)(i, j) = \sum_{m=-i}^i\sum_{n=-j}^jI(m, n)K(i-m,j-n)

These convolutions matrices are learned by the convolutional neural
network, this is how the It can understand spacial features such as
edges or certain arrangements of pixels on Its own. Suppose we are
training a CNN to classify human faces, the network may learn the
features of the eyes and their position with respect to the nose and the
mouth, It may catch the shape of the ears or the color of the skin, and
so on.

Convolutional neural networks are feedforward neural networks composed
of a set of filters that cover a spacially small portion of the input
data and that are convoluted over It. The network may have many
convolutions over the same input, and convolutions over convolutions.
For classification, It is common to have multiple convolutions chained
together while reducing the spacial size of the representation and
increasing Its depth with a process known as *spacial polling*, until
the size is :math:`1`. Then, all the data is fed to a traditional neural
network for classification.

Other neural networks
^^^^^^^^^^^^^^^^^^^^^

Many other types of neural networks were developed over time for domain
specific problems, some of the notable ones are:

-  *Recurrent network*: nodes on the same layer influence each other,
   used in video frame prediction.
-  *Autoencoders*: unsupervised approach for learning a
   lower-dimensional feature representation from unlabeled training
   data. Additionally, we can train a decoder to do the opposite. We
   will talk more about this in the following chapter.

Deep Generative Models
----------------------

Definitions
^^^^^^^^^^^

Generative Models
~~~~~~~~~~~~~~~~~

*Generative models* are statistical models of the data distribution
:math:`p_X` or :math:`p_{XY}`, depending on the availability of target
data, where :math:`Y` is the label variable.

Discriminative models
~~~~~~~~~~~~~~~~~~~~~

*Discriminative models* are statistical models of the conditional
distribution :math:`p_{Y|X}`.

Note that a discriminative models can be constructed from a generative
model via Bayes rule but not viceversa.

.. math:: p_{Y|X}(y|x)=\frac{p_{XY}(x, y)}{\sum_{y'}p_{XY}(x, y') = p_X(x)}

Density Estimation
^^^^^^^^^^^^^^^^^^

Explicit problem: Find a probability distribution
:math:`f\in \Delta (Z)` that fits the data, where :math:`z\in Z` is
sampled from an unknown data distribution
:math:`p_{data}\in \Delta (Z)`.

Implicit problem: Find a function :math:`f\in Z^{\Omega}` that generates
data :math:`f(\omega)\in Z` from an input :math:`w` sampled from some
predefined distribution :math:`p_\omega \in \Delta (\Omega)` in a way
that the distribution of generated samples fits the (unknown) data
distribution :math:`p_{data}\in \Delta (Z)`.

In the case of supervised learning, :math:`Z=X\times Y` while in the
case of unsupervised learning, :math:`Z=X`. We will discuss this last
case.

The objective is to define an hypothesis space
:math:`H\subset \Delta (Z)` of models that can represent probability
distributions and a divergence measure
:math:`d\in \mathbb{R}^{\Delta (z)\times \Delta (Z)}` between
probability distributions in :math:`\Delta (Z)`. Then find the
hypothesis :math:`q*\in H` that best fits the data distributed according
to :math:`p_{data}`:

.. math:: q*\in arg\ min\ d_{q\in H}(p_{data}, q)

KL-Divergence
~~~~~~~~~~~~~

Before continuing, It is worth taking some time to study KL-divergence
since we will use this later. The Kullback–Leibler divergence, denoted
as :math:`d_{kl}(P|Q)` is a type of statistical distance that measures
how much a model or theory probability distribution :math:`Q` is
different from a true probability distribution :math:`P`. It is defined
as:

.. math:: d_{kl}(P|Q)=\sum_{x\in X}P(x)\log \frac{P(x)}{Q(x)}=\mathbb{E}[\log \frac{P(x)}{Q(x)}]

A simple interpretation of the KL divergence of :math:`P` from :math:`Q`
is the expected excess surprise from using :math:`Q` as a model instead
of :math:`P` when the actual distribution is :math:`P`. If :math:`P` and
:math:`Q` are the same distribution, the KL-divergence is :math:`0`.

Jensen’s Inequality
~~~~~~~~~~~~~~~~~~~

Jensen’s inequality generalizes the definition of convex function as a
function that satisfies the following inequality:

.. math:: f(\theta x_i + (1-\theta)x_2) \le \theta f(x_i)+(1-\theta)f(x_2)

In the context of probability theory, this is stated as:

.. math:: \phi(\mathbb{E}[X])\le \mathbb{E}[\phi(X)]

where :math:`\phi` is a convex function.

Autoencoders
^^^^^^^^^^^^

The basic idea behind autoencoders is to encode information (as in
compress) automatically, hence the name. Autoencoders are neural network
with the smallest layer at the center, and are symmetrical on the left
and right. We call the part of the network from the input to the center
an *encoder*, we call the other part a *decoder*. The network can be
trained with backpropagation by feeding input and setting the error to
be the difference between the input and what came out.

The encoder can also be used for dimensionality reduction without the
encoder, or as a supervised model. It will reduce the input to a much
smaller latent space where another neural network can be connected to.

Variational AutoEncoders (VAE)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Variational Autoencoders add a “probabilistic spin” to traditional
Autoencoders by finding a probability distribution in the latent space
and using this to decode another probabilistic distribution that best
matches the input’s distribution.

Let :math:`\omega` be the distribution in the *latent space*,
:math:`q_\theta(\omega|x)` be an *encoder* distribution and
:math:`q_\theta(x|\omega)` be a *decoder* distribution. Then the
objective is:

.. math:: \theta^* \in arg\ min_{\theta \in \Theta}\ d(p_{data}, q_{\theta})

.. math:: (1)\ q_\theta (x)=\mathbb{E}_{\omega \sim p^{\omega}}[q_\theta (x|\omega)]

The two formulas above are really important. We want to find the best
parameters that minimize the distance between the predicted
:math:`q_\theta` distribution and the actual real distribution
:math:`p_{data}`. We find :math:`q_\theta(x)` by taking the expected
value of the decoder function :math:`q_\theta(x|\omega)` where
:math:`\omega` is the distribution in the latent space.

As the divergence measure we will use the KL-Divergence:

.. math:: d_{KL}(p_{data}, q_{\theta})=\mathbb{E}_{x\sim p_{data}}[\log \frac{p_{data}(x)}{q_{\theta (x)}}]=-\mathbb{E}_{x\sim p_{data}}[\log\ q_{\theta}(x)]+const

.. math:: =^{(1)} -\mathbb{E}_{x\sim p_{data}}[\log\ \mathbb{E}_{\omega \sim p_{\omega}}[q_{\theta (x|\omega)}]]+const

Let’s focus on the argument of the outer expected value. Let
:math:`q_\psi(\omega | x)\in \Delta (\Omega)` denote an encoding
probability distribution with parameters :math:`\psi`. We can change the
expected value measure to this probability like this:

.. math:: \log\ \mathbb{E}_{\omega \sim p_{\omega}}[q_{\theta} (x|\omega)]=\log\ \mathbb{E}_{\omega \sim q_\psi (\cdot|x)}[q_{\theta} (x|\omega)\frac{p_{\omega}(\omega)}{q_{\psi (\omega | x)}}]

Thanks to the Jensen’s inequality we can write:

.. math:: \ge \mathbb{E}_{\omega \sim q_\psi (\cdot|x)}[\log(q_{\theta}(x|\omega)\frac{p_{\omega}(\omega)}{q_{\psi (\omega | x)}})] =

.. math:: =  \mathbb{E}_{\omega \sim q_\psi (\cdot|x)}[\log\ q_\theta (x|\omega)]-d_{KL}(q_\psi (\cdot|x), p_\omega)

Those two last terms are the *Reconstruction* and the *Regularizer*. The
first is still NP-hard to compute but we can estimate the gradients of
the parameters, while the regularizer might have closed-form solution
(for example, using Gaussian distribution).

In practice training is divided into several steps: first data samples
are fed to an encoder which can be something like a normal neural
network or a convolutional one. This encoder will reduce the
dimensionality of the input into what’s called a “latent space” which is
composed of fewer nodes than the input layer. We are interested in the
distribution of this latent space, so we assume that Its distribution
follows a gaussian and we compute the mean and the covariance. We then
feed this statistical model to the decoder which generates again some
data. Finally, we compare the original samples with the generated data
via a loss function and update the weights of both the encoder and
decoder to minimize the difference.

Issues with VAE
^^^^^^^^^^^^^^^

The problem with this approach is underfitting, since at initial stages
the regularizer is too strong and tends to annihilate the model
capacity, and blurry output data.

A modern approach to image generation is Vector Quantized VAE (VQ-VAE-2)
which is a image synthesis model based on Variational Autoencoders. It
produces images that are high quality by leveraging a *discrete latent
space*.

Conditional VAE
~~~~~~~~~~~~~~~

Variatonal Auto Encoders do not need lables. Conditional VAE are a
variation of VAE that accept labels.

Assume we have side information :math:`y\in Y` (e.g. digit labels,
attributes, etc) and we want to generate new data conditioned on the
side information (e.g. generate digit 7, or generate a face with
glasses).

Modify the encoder and decoder to take the side information in input
obtaining :math:`q_{\psi}(\omega | x, y)` and
:math:`q_{\theta}(x|\omega, y)`.

Define priors conditioned on side information
:math:`p_{\omega}(\omega |y)`.

Generative Adversial Networks (GAN)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

VAE are able to find explicit densities, GAN enables the possibility to
find implicit ones.

GAN models are composed by two “adversarial” submodels: a *generator*
and a *discriminator*. The term adversarial means that the two submodels
are in competition and there is one winner (a zero sum game).

The generator is tasked to generate fake images, while the discriminator
is tasked to recognize if an image is fake or not. The generator
generates images for the discriminator to check, mixing real images with
generated ones. If the generator fools the discriminator, than the
latter needs to update Its weights, otherwise the opposite will happen.

GANs enable the possibility of estimating implicit densities. We assume
to have a prior density :math:`p_\omega \in \Delta (\Omega)` given and a
generator (or decoder) :math:`g_\theta \in X^{\Omega}` that generates
data points in :math:`X` given a random element from :math:`\Omega`.

The density induced by the prior :math:`p_{\omega}` and the generator
:math:`g_{\theta}` is given by
:math:`q_{\theta}(x)=\mathbb{E}_{\omega \sim p^{\omega}}\delta [g_\theta (\omega)-x]`,
where :math:`\delta` is the Dirac delta function. The Dirac function is
a generalized function on the real numbers, whose value is zero
everywhere except at zero, and whose integral over the entire real line
is equal to one.

The (original) GAN objective is to find :math:`\theta^*` such that
:math:`q_{\theta^*}` best fits the data distribution :math:`p_{data}`
under the Jensen-Shannon divergence:

.. math:: d_{JS}(P, Q)=\frac{1}{2}d_{kl}(P|M)+\frac{1}{2}d_{kl}(Q|M),\ M=\frac{1}{2}(P+Q)

.. math:: \theta^* \in arg\ min_{\theta}\ d_{JS}(p_{data}, q_{\theta})

where

.. math:: d_{JS}(p, q)=\frac{1}{2}d_{KL}(p, \frac{p+q}{2})+\frac{1}{2}d_{KL}(q, \frac{p+q}{2})

.. math:: =\frac{1}{2}\mathbb{E}_{x\sim p}[\log\frac{2p(x)}{p(x)+q(x)}]+\frac{1}{2}\mathbb{E}_{x\sim q}[\log\frac{2q(x)}{p(x)+q(x)}]

.. math:: =\frac{1}{2}\mathbb{E}_{x\sim p}[\log\frac{p(x)}{p(x)+q(x)}]+\frac{1}{2}\mathbb{E}_{x\sim q}[\log\frac{q(x)}{p(x)+q(x)}] + \log(2)

.. math:: =\log(2)+\frac{1}{2}max_t\ \{ \mathbb{E}_{x\sim p}[\log\ t(x)] + \mathbb{E}_{x\sim q}[\log(1-t(x))] \}

The interpretation of the :math:`JS` divergence is that this mixes how
the two distributions depend on one another, not just one over the
other; It is useful when there is not a true reference distribution.

Let :math:`t_\phi (x)` be a binary classifier (or discriminator) for
data point in the training set predicting whether :math:`x` came from
:math:`p` or :math:`q`, we get the following lower bound on our
objective:

.. math:: d_{JS}(p_{data}, q_\theta)=\log(2)+\frac{1}{2}max_t\ \{ \mathbb{E}_{x\sim p}[\log\ t(x)] + \mathbb{E}_{x\sim q}[\log(1-t(x))] \}

.. math:: \ge \log(2)+\frac{1}{2}max_\phi \ \{ \mathbb{E}_{x\sim p}[\log\ t_\phi(x)] + \mathbb{E}_{x\sim q}[\log(1-t_\phi(x))] \}

Which is minimized to obtain the generator’s parameters:

.. math:: \theta^* \in argmin_\theta\ max_\phi \{ \mathbb{E}_{x\sim p}[\log\ t_\phi(x)] + \mathbb{E}_{x\sim q}[\log(1-t_\phi(g_{\theta}(x)))] \}

In practice, during training both real data and generated data are
passed to a classifier that estimates if the data is real or generated
with the :math:`t\phi(x)` function. The generator and the discriminators
are opponents and this is modeled mathematically via the arg min-max
function: the generator tries to minimize the parameters :math:`\theta`
and the classifier tries to maximize the parameter :math:`\phi` to solve
the equation.

Diffusion models
----------------

To recap, generative models train a generator :math:`G` from latent
space to data space and approximate the real data distribution.
Variational Autoencoders have the ability to generate new samples to
regular Autoencoders and use a probabilistic latent space (assumed to be
a multivariate Gaussian), while GAN have a generator that starts from
Gaussian noise and generates a data point in order to fool the
discriminator.

Denoising diffusion
^^^^^^^^^^^^^^^^^^^

Denoising diffusion models consists of two processes:

-  forward process to add noise
-  reverse precess denoises to generate data

A *Markov chain* or Markov process is a stochastic model describing a
sequence of possible events in which the probability of each event
depends only on the state attained in the previous event.

.. math:: Pr(X_{n+1}=x|X_1=x_1, X_2 = x_2, ..., X_n = x_n)=Pr(X_{n+1}=x|X_{n}=x_n)

Forward Process
^^^^^^^^^^^^^^^

A forward process gradually adds noise to the images over :math:`T`
timesteps.

.. math:: x_0\rightarrow x_1 \rightarrow x_2 \rightarrow ... \rightarrow x_T

The model will also be tasked to undo this noise called the “reverse”
prorocess. Often the forward process is fixed and the reverse process
needs to be trained.

A forward process has the following formulation:

.. math:: q(x_t|x_{t-1})=N(x_t; \sqrt{1-\beta_t}x_{t-1},\beta_t I)\Rightarrow q(x_{1:T}|x_0)=\prod_{t=1}^Tq(x_t|x_{t-1})

Notice that we are multiplying the mean of the previous distribution
times :math:`\sqrt{1-\beta_t}` and the variance by :math:`\beta_t`, the
two transformations are related in order to keep the distribution
normalized. :math:`\beta` can be thought as the step size, It determins
how aggressively the noise build up. Additionally, we are using
:math:`I` as the base variance that is the identity matrix where all the
values are completely independent for eachother.

Let :math:`\alpha_t = (1-\beta_t)`, then

.. math:: \bar{\alpha}_t=\prod_{s=1}^t(1-\beta_s)\Rightarrow q(x_t|x_0)=N(\sqrt{\bar{\alpha_t}}x_0, (1-\bar{\alpha_t})I)

We can then sample directly at the desired timestep:

.. math:: x_t=\sqrt{\bar{\alpha}_t}x_0 + \sqrt{(1-\bar{\alpha}_t)}\epsilon,\ \epsilon \sim N(0, I)

Formally we are applying a Gaussian convolution to the data at each
timestep. Practically we are smoothening out the distribution to a
Gaussian one.

A backward (denoising) process has the form:

.. math:: p_\theta (x_{t-1}|x_t)=N(x_{t-1};\mu_\theta (x_t, t), \sigma_t^2I)

.. math:: p_\theta (x_{0:T})=p(x_T)\prod_{t=1}^Tp_\theta (x_{t-1}|x_t)

Generation Process
^^^^^^^^^^^^^^^^^^

Given that :math:`q(x_T)\approx N(0, I)`, a sample is
:math:`x_T\sim N(0, I)` and iteratively :math:`x_{t-1}=q(x_{t-1}|x_t)`.
Through Bayes theorem,
:math:`q(x_{i-1}|x+t) \propto q(x_{t-1})q(x_t|x_{t-1})` but we cannot
solve this since we don’t know :math:`q(x|x_{t-1})` . In other words,
:math:`p(x_{i-1}|x)` depends on the entire Markov chain which we do not
have. To solve this, we can approximate It by learning a Gaussian.

-  :math:`p(x_T)\sim N(0, I)`
-  :math:`p_{\theta}(x_{t-1}|x_t)\sim N(\mu_{\theta}(x_t, t), \sigma^2 I)`
-  then
   :math:`p_{\theta}(x_{0:T})=p(x_T)\prod_{t=1}^{T}p_{\theta}(x_{t-1}|x_t)`

Hence, we need to find the parameters :math:`\theta` that approximate
:math:`p(x_{t-1}|x_t)`.

Noising schedule
^^^^^^^^^^^^^^^^

We can control the variance of the forward diffusion and reverse
denoising processes respectively. Often a linear schedule is used for
:math:`\beta_t` and :math:`\sigma^2_t` is set equal to :math:`\beta_b`.

Kingma et al introduce a new parametrization of diffusion models using
signal-to-noise ratio (SNR), and show how to learn the noise schedule by
minimizing the variance of the training objective.

Connection to VAE, GANs
^^^^^^^^^^^^^^^^^^^^^^^

-  Latent variables have the same dimensionality of data.
-  The same model is applied across different timesteps.
-  The model is trained by revenging the variational bound.

Training Parametrisation
^^^^^^^^^^^^^^^^^^^^^^^^

We can train the model in a similar fashion as VAE, with a Variational
Upper Bound:

.. math:: L=\mathbb{E}_{q(x_0)}[-\log p_\theta (x_0)]\le \mathbb{E}_{q(x_0)q(x_{1:T}|x_0)}[-\log \frac{p_{\theta}(x_{0:T})}{q(x_{1:T}|x_0)}]

These can be divided into three terms:

.. math:: L=\mathbb{E}_q[D_{KL}(q(x_T|x_0)||p(x_T))

.. math:: +\sum_{t>1}D_{KL}(q(x_{t-1|x_t}, x_0)||p_{\theta}(x_{t-1}|x_t))-\log\ p_{\theta}(x_0|x_1)]

-  the first term is fixed
-  the second term is just summing gaussians

KL between Gaussians has a nice closed form, but Ho (with some math)
proves the training can be simplified to a noise prediction problem,
obraining a new loss:

.. math:: L_{simple}=\mathbb{E}_{x_0\sim q(x_0), \epsilon \sim N(0, I), t\sim U(1, T)}[||\epsilon - \epsilon_\theta(\sqrt{\bar{\alpha}_t}x_0+\sqrt{(1-\bar{\alpha}_t)}\epsilon, t)||]

Training Algorithm:

repeat

-  :math:`x_0 \sim q(x_0)`
-  :math:`t \sim Uniform(\{ 1, ..., T \})`
-  :math:`\epsilon \sim N(0, I)`
-  Take gradient descent step on
   :math:`\nabla_\theta || \epsilon - \epsilon_\theta(\sqrt{\bar{\alpha}_t}x_0+\sqrt{1-\bar{\alpha}_t}\epsilon, t)||^2`

until converged

Sampling algorithm:

-  :math:`x_T \sim N(0, 1)`
-  for :math:`t=T, ..., 1` do

   -  :math:`x\sim N(0, I)`
   -  :math:`x_{t-1}=\frac{1}{\sqrt{\alpha_t}}(x_t-\frac{1-\alpha_t}{\sqrt{1-\bar{\alpha}_t}}\epsilon_\theta (x_t, t))+\sigma_t z`

-  end for
-  return :math:`x_0`

The choice of the architecture is free. For images use U-NET.

U-NET
^^^^^

The U-NET architecture contains two paths.

-  The first path is the contraction path (also called as the encoder)
   which is used to capture the context in the image. The encoder is
   just a traditional stack of convolutional and max pooling layers. The
   encoder extracts increasingly abstract features by applying
   convolutions and downsampling. At each level the spatial size
   decreases while the number of feature channels increases and allow
   the model to capture higher-level patterns.
-  The second path is the symmetric expanding path (also called as the
   decoder) which is used to enable precise localization using
   transposed convolutions. The decoder begins to reconstruct the
   original image size through upsampling. At each level it combines
   decoder features with corresponding encoder features using skip
   connections to retain fine-grained spatial details.
-  It is an end-to-end fully convolutional network, i.e. It only
   contains Convolutional layers and does not contain any Dense layer,
   for this reason it can accept image of any size.

Generative Trilemma
^^^^^^^^^^^^^^^^^^^

Often fast sampling, mode coverage / diversity and high quality samples
are difficult to coexist together.

-  GAN have fast sampling with high quality samples but not mode
   coverage / diversity.
-  Likelihood-based models (Variational Autoencoders and Normalizing
   flows) offer fast sampling and mode coverage/diversity but not high
   quality samples.
-  Denoising diffusion models have mode coverage/diversity and high
   quality samples but not fast sampling.

Diffusion GANs
^^^^^^^^^^^^^^

Generative denoising diffusion models typically assume that the
denoising distribution can be modeled by a Gaussian distribution. This
assumption holds only for small denoising steps, which in practice
translates to thousands of denoising steps in the synthesis process. In
diffusion GANs, the denoising model is represented using multimodal and
complex conditional GANs, enabling to efficiently generate data in a few
steps. In other words, instead of working with Gaussians, we work with
more complicated functions.

Compared to a one-shot GAN generator:

-  Both generateor and discriminator are solving a much simpler problem
-  Stronger mode coverage
-  Better training stability

Distillation
~~~~~~~~~~~~

Distill a deterministic DDIM (Denoising Diffusion Implicit Model)
sampler to the same model architecture. At each stage, a *student* model
is learned to distill two adjacent sampling steps of the *teacher* model
to one sampling step. At next stage, the “student” model from previous
stage will serve as the new “teacher” model. This method allows to
“skip” some stages in order to speedup computation.

Latent-space diffusion models
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The distribution of latent embeddings is close to Normal distribution,
giving simpler denoising and faster synthesis. They allow augmented
latent space and tailored autoencoders (graphs, text. 3D data, etc).

Text-to-image: CLIP (OpenAI)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Jointly train a text encoder and an image encoder. Training by
maximising the similarity between embeddings of (text, image) pairs. The
resuling space has semantics for both images and text.

Diffusion usages
^^^^^^^^^^^^^^^^

-  super resolution
-  image-to-image (color a black and white image, extend and image’s
   borders)
-  semantic segmentation
-  image editing (add something to a portion of the image)
-  video generation
-  3d shape generation

.. _reinforcement-learning-1:

Reinforcement Learning
----------------------

Reinforcement learning in inspired by research on psychology and animal
learning. The problems involve an agent interacting with an environment,
which provides numeric reward signals.

The model is asked to take actions with an effect on the state of the
environment in order to maximize reward.

Markov Decision Process
^^^^^^^^^^^^^^^^^^^^^^^

*Markov Decision Process* (MDP) is a framework used to help to make
decisions on a stochastic environment. Our goal is to find a policy,
which is a map that gives us all optimal actions on each state on our
environment,

In order to solve MDP we use Bellam equation which divides a problem
into simpler sub-problems easier to solve (Dynamic Programming).

The components of MDP include:

-  *states* :math:`s`, beginning with initial state :math:`s_0`
-  *Actions* :math:`a`
-  *Transition model* :math:`P(s'|s, a)`
-  *Markov assumption*: the probability of going to :math:`s'` from
   :math:`s` depends only on :math:`s` and not on any other past actions
   or states
-  *Reward function* :math:`r(s)`
-  *Policy* :math:`\pi(s)`: the action that an agent takes in any given
   state

Therefore, MDP is defined by:

.. math:: (S, A, R, P, \gamma)

-  :math:`S` set of possible states
-  :math:`A` set of possible actions
-  :math:`R` distribution of reward given (state, action) pair
-  :math:`P` transition probability i.e. distribution over next state
   given (state, action) pair
-  :math:`\gamma` discount factor

In a loop, the agent selects an action :math:`a_t` and receives a reward
:math:`r_t` and the next state :math:`s_{t+1}`. A policy :math:`\pi(s)`
is a function from :math:`S` to :math:`A` that specifies what action to
take in each state. The objective is to find policy :math:`\pi^*` that
maximized cumulative discounted reward
:math:`\sum_{t\ge 0}\gamma^t r(s_t)` where :math:`\gamma` is the
discounting factor. This controls the importance of the future rewards
versus the immediate ones: It will make the agent optimize for short
term or long term actions.

Loop
^^^^

In Supervised learning: given an input :math:`x_i` sampled from data
distribution, we use the model with parameters :math:`w` to predict
output :math:`y`, then calculate the loss and update :math:`w` to reduce
loss with gradient descent :math:`w = w-\eta \nabla l(w, x_i, y_i)`.
Note that the next input does not depend on previous inputs or agent
prediction and loss is differentiable.

In Reinforcement Learning instead, given a state :math:`s`, we take an
action :math:`a` determined by policy :math:`\pi(s)`. The environment
selects next state :math:`s'` based on transition model
:math:`P(s'|s, a)` and gives a reward :math:`r(s)` while setting the new
state :math:`s'`. Rewards are not differentiable w.r.t. model parameters
and the agent’s actions affect the environment and help to determine
next observation.

There are two main approaches for Reinforcement Learning:

-  Value-based methods: the goal of the agent is to optimize the value
   function :math:`V(s)` where the value of each state is the total
   amount of the reward an RL agent can expect to collect over the
   future from a given state.
-  Policy-based approach: we define a policy which we need to optimize
   directly.

Value Based Methods
^^^^^^^^^^^^^^^^^^^

Value Function
~~~~~~~~~~~~~~

The *value function* gives the total amount of rewards the agent can
expect from a particular state to all possible states from that state.

.. math:: V^{\pi}(s)=\mathbb{E}[\sum_{t\ge 0}\gamma^t r(s_t)|s_0 = s, \pi]

The optimal value of a state is the value achievable by following the
best possible policy:

.. math:: V^*(s)=max_{\pi}\mathbb{E}[\sum_{t\ge 0}\gamma^t r(s_t)|s_0 = s, \pi]

It is more convenient to define the value of a state-action pair, called
*Q-value function*:

.. math:: Q^{\pi}(s, a)= \mathbb{E}[\sum_{t\ge 0}\gamma^t r(s_t)|s_0=s, a_0=a, \pi]

The optimal Q-value can be used to compute the optimal policy:

.. math:: \pi^*(s)=arg\ max_aQ^*(s, a)

Bellman Equation
~~~~~~~~~~~~~~~~

There is a recursive relationship between optimal values of succesive
states and actions:

.. math:: Q^*(s, a)=r(s)+\gamma \sum_{s'}P(s'|s, a)\max_{a'}Q^*(s', a')

.. math:: =\mathbb{E}_{s'\sim P(\cdot|s, a)}[r(s)+\gamma\ max_{a'}Q^*(s', a')|s, a]

if the optimal state-action values for the next time-step
:math:`Q^*(s', a')` are known, then the optimal strategy is to take the
action that maximizes the expected value.

Algorithm
~~~~~~~~~

-  Initialize the matrix :math:`Q` with zeros
-  Select a random initial state
-  For each episode (set of actions that starts on the initial state and
   ends on the goal state)
-  While state is not goal state

   -  Select a random possible action for the current state
   -  Using this possible action consider going to this next state
   -  Get maximum :math:`Q` value for this next state (All actions from
      this next state)
   -  :math:`Q^*(s, a)=r(s, a)+\gamma\ max_a[Q^*(s', a')]`

To find the optimal policy:

-  se current state to the initial state
-  from current state, find the action with the highest :math:`Q` value
-  set current state equal to the previously found state
-  repeat steps 2 and 3 until current state is the goal state.

The problem of this algorithm is that the state spaces are huge. To
help, we can approximate Q-values using a parametric function
:math:`Q^*(s, a)\approx Q_w(s, a)`: we train a deep neural network that
approximates :math:`Q^*`.

.. math:: Q^*(s,a)=\mathbb{E}_{s'\sim P(.|s, a)}[r(s)+\gamma\ max_{a'}Q^*(s', a')|s, a]

The target is:

.. math:: y_i(s, a)=\mathbb{E}_{s'\sim P(.|s, a)}[r(s)+\gamma\ max_{a'}Q_{w_{i-1}}(s', a')|s, a]

The loss function would change at each iteration:

.. math:: L_i(w_i)=\mathbb{E}_{s, a\sim \rho}[(y_i(s, a)-Q_{w_i}(s, a))^2]

where :math:`\rho` is a probability distribution over states :math:`s`
and actions :math:`a` that we refer to as the *behaviour distribution*.

The gradient update then is:

.. math:: \nabla_{w_i}L(w_i)=\mathbb{E}_{s, a\sim \rho }[(y_i(s, a)-Q_{w_i}(s, a))\nabla_{w_i}Q_{w_i}(s, a)]

.. math:: = \mathbb{E}_{s, a\sim \rho, s'}[(r(s)+\gamma\ max_{a'}Q_{w_{i-1}}(s', a')-Q_{w_i}(s,a))\nabla_{w_i}Q_{w_i}(s, a)]

Instead of having expecatations, we sample *experiences*
:math:`(s, a, s')` using behaviour distribution and transition model.

Policy Gradient Methods
^^^^^^^^^^^^^^^^^^^^^^^

We have seen that the space of the Q-value function can be very
complicated. Instead of indirectly representing the policy using
Q-values, it can be more efficient to parametrize :math:`\pi` and learn
it directly.

.. math:: \pi_{\theta}(s, a)\approx P(a|s)

The idea is to use a machine learning model that will learn a good
policy from playing the game and receiving rewards. In particular, we
need to find the best parameters :math:`\theta` of the policy to
maximize the expected reward:

.. math:: maximize\ J(\theta)=\mathbb{E}[\sum_{t\ge 0}\gamma^tr_t|\pi_{\theta}]=\mathbb{E}_\tau[r(\tau)],\ \tau=(s_0, a_0, r_0, s_1, a_1, r_1, ...)

.. math:: =\int_{\tau}r(\tau)p(\tau; \theta)d\tau

Where :math:`p(\tau; \theta)` is the probability of trajectory
:math:`\tau` under policy with parameters :math:`\theta`:

.. math:: p(\tau; \theta)=\prod_{t\ge 0}\pi_{\theta}(s_t, a_t)P(s_{t+1}|s_t, a_t)

We can then use gradient ascent:

.. math:: \nabla J(\theta)=\mathbb{E}_{\tau}[r(\tau)\nabla_{\theta}\ \log\ p(\tau; \theta)]

.. math:: \nabla_\theta\ log\ p(\tau; \theta)=\sum_{t\ge0}\nabla_{\theta}\log\ \pi_{\theta}(s_t, a_t)

Using a stochastic approximation by sampling :math:`n` trajectories:

.. math:: \nabla_{\theta}J(\theta)\approx\frac{1}{N}\sum_{1}^{N}(\sum_{t=1}^{T_i}\gamma^tr_{i, t})(\sum_{t=1}^{T_i}\nabla_{\theta} \log \pi_{\theta}(s_{i, t}, a_{i, t}))

Therefore the steps to perform in order to optimize are:

1. Sample :math:`N` trajectories :math:`\tau_i` using current policy
   :math:`\pi_{\theta}`
2. Estimate the policy gradient :math:`\nabla_{\theta}J(\theta)`
3. Update parameters by gradient ascent
   :math:`\theta \leftarrow \theta + \eta \nabla_{\theta}J(\theta)`

Intuitively, we want to go up the gradient to increase the total reward.
