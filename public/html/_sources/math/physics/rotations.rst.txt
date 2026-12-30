Rotations
=========

Notes from "A Student's Guide to Rotational Motion".

Rotational Kinematics
----------------------

Rotational Motion with Constant Speed
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

First of all, some definitions.

* A `rigid body` is a solid object in which the intermolecular forces are so
  strong that when external forces are exerted, the deformation is small enough
  to be neglected. For a rigid body, therefore, the distance between any two
  points of the object will not change over time.

* `Rotational motion about a fixed axis of rotation`: This is a type of motion
  in which an object moves about an axis that does not change its orientation
  (direction) in space. Even if the axis of rotation moves linearly, it is
  considered fixed with respect to rotational motion as long as its orientation
  is not changing. There are two types of rotational motion:

  * Orbital rotational motion

  * Spin rotational motion

  It is possible for an object to exhibit both orbital and spin rotational
  motion as is the case of the Earth, for example, which executes orbital motion
  around the sun while also spinning about its own axis every 24 hours, on
  average.

Rotational motion cannot be quantified without specifying a rotation axis, as it
provides a reference for the physical quantities of rotational motion.

Let's consider a point mass that moves in a circle and travels equal arc lengths
at equal time intervals (i.e., the speed remains constant). In this motion, the
linear velocity :math:`\vec{v}` has constant magnitude, but its direction
changes. The velocity vector is always tangent to the trajectory and it points
in the direction of motion.

Since the particle is moving with constant speed, its average speed is the same
as its instantaneous speed. If the particle travels and arc length :math:`S` in
a time interval :math:`\delta t`, then the speed (average or instantaneous) will
be the arc length divided by the time interval:

.. math:: v = \frac{S}{\delta t} = \frac{S}{t_2 - t_1}

During one period :math:`T`:

.. math:: v = \frac{S}{\delta t} = \frac{2\pi r}{T} = 2 \pi r f

Notice that the speed depends on the radius :math:`r` which is the distance from
the center of the rotating mass. Considering this, how does one describe the
speed of the disk? Since it depends on a point, should we pick a point on the
rim of the disk? Or at the midpoint? Such a choice will imply that there is a
point on the disk that is special to us, and we will have to find such a
special point for all rotating objects of different shapes!

We observe that all points need to traverse through an angle :math:`\delta
\theta`, which represents a better way of describing the disk's displacement
during rotation than does the traversed arc length. If the disk is rigid, then
all its points will have the same angular displacement during the same time
interval, even though they did not travel equal arc lengths.

We can measure angular displacement in radians. The angle :math:`\theta` in
radians is given by the ratio:

.. math:: \theta = \frac{S}{r} \Rightarrow S = r\theta

The magnitude of the `average angular velocity` :math:`\omega_{avg}` is an
object's angular displacement :math:`\delta \theta` that occurs within a time
interval :math:`\delta t` divided by this time interval :math:`\delta t`:

.. maht:: \omega_{avg} = \frac{\delta \theta}{\delta t}

This is a vector quantity with the SI unit of radians per second [rad/s] and
direction pointing along the axis of rotation of the object. The direction at
any moment is given by the right-hand rule. The right-hand rule says that if we
grasp the axis of rotation with our right hand so that our four fingers curl the
direction of rotation of the object, then our extended thumb points in the
direction of the angular velocity vector.

By definition, we also see that if :math:`\delta t` is equal to 1 period (i.e.,
:math:`\delta t = T`), then :math:`\delta \theta` will be equal to :math:`2\pi`
[rad]. Thus,

.. math:: \omega_{avg} = \frac{\delta \theta}{\delta t} = \frac{2\pi}{T} = 2 \pi
   f

If :math:`\vec{\omega}_{avg}` is a vector, this may look like that also
:math:`\vec{\theta}` is a vector, whose magnitude is the angular position
:math":`\theta` and whose direction runs parallel to the axis of rotation.
However, just because a quantity has a defined magnitude and direction does not
mean it is a vector. For example, vectors obey the commutative property:
:math:`\vec{a} + \vec{b} = \vec{b} + \vec{a}` which does not hold for rotation
in general (unless they are about the same axis). However, if the rotation
angles are small (i.e., infinitesimal), the rotation is almost planar, and
planar displacements commute. Therefore, though :math:`\theta` is not a vector,
:math:`\delta \vec{\theta}` is! This allows us to define the concept of the
`instantaneous angular velocity` :math:`\vec{\omega}` in a way that does justice
to what we know about vectors and maintains the analogy with translational
motion:

.. math:: \vec{\omega} = \frac{d \vec{\theta}}{d t}

If the points of a rigid object execute circular motion about the axis of
rotation, :math:`d\vec{\theta}` is the same for all points, and this so is
:math:`\vec{\omega}`, and it does not depend on the radius :math:`r`.

If the instantaneous angular velocity :math:`\vec{\omega}` is constant, then it
will be equal to the average angular velocity :math:`\vec{\omega}_{avg}`:

.. math:: \omega_{avg} = omega \Rightarrow \frac{\delta \theta}{\delta t} =
   \frac{d \delta}{d t}

We choose the direction of :math:`d\vec{\theta}` to be long the axis of rotation
because, as any rotating point is moving in a plane, we can use the normal
vector of the plane to indicate that motion.

Now a bit more rigorously. Let's examine a point :math:`P` on a rotating disk.
We define the position vector :math:`\vec{r}` to be the vector that goes from
the axis or rotation to the point; then the magnitude of :math:`\vec{r}` is the
radius of the circle that this point transcribes. The angular velocity vector
can be defined as:

.. math:: \vec{v} = \vec{\omega} \times \vec{r}

Recall that the cross product is defined by the formula:

.. math:: a \times b = \| a \| \| b \| \sin(\theta) n

where :math:`n` is a unit vector perpendicular to the plane containing :math:`a`
and :math:`b` with the direction following the right-hand rule. The cross
product can also be expressed as the determinant of a special :math:`3\times 3`
matrix with rows :math:`(i, j, k), a, b`.

In addition, we can see that if we substitute the definition for :math:`\vec{v}
= \frac{d\vec{S}}{dt}` and :math:`\vec{\omega} = \frac{d\vec{\theta}}{dt}` and
cancel :math:`dt` from both sides of the equation, we get:

.. math:: \vec{v} = \vec{\omega} \times \vec{r}

.. math:: \Rightarrow \frac{d\vec{S}}{dt} = \frac{d\vec{\theta}}{dt} \times
   \vec{r}

.. math:: \Rightarrow d\vec{S} = d\vec{\theta} \times \vec{r}

Considering rotations about fixed axes, :math:`\vec{w}` is perpendicular to
:math:`\vec{r}`, and for the magnitude :math:`v` we get:

.. math:: v = \omega r \sin \phi = \omega r \sin (\frac{\pi}{2}) = \omega r

It is worth noting that this equation can also be obtained by combining the
relations :math:`v = \frac{2\pi r}{T}` and :math:`\frac{2\pi}{T}`. In a similar
way, :math:`d \vec{\theta}` is perpendicular to :math:`\vec{r}`. Then:

.. math:: dS = r d\theta \sin \phi = r d\theta \sin (\frac{\pi}{2}) = rd\theta

Acceleration in Rotational Motion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Centripetal Acceleration
~~~~~~~~~~~~~~~~~~~~~~~~

Consider a point mass moving around a circle with constant linear speed. In this
case, there is no linear acceleration, however, the linear velocity vector is
changing.

Average acceleration is defined as:

.. math:: \vec{a}_{avg} = \frac{\delta \vec{v}}{\delta t}

Let's assume that at time :math:`t_i` the particle is at point :math:`A` and has
velocity :math:`\vec{v}_{initial} = \vec{v}_A` while at time :math:`t_f` the
particle is at point :math:`B` and had velocity :math:`\vec{v}_{final} =
\vec{v}_B`. Then if we perform vector subtraction:

.. math:: \delta \vec{v} = \vec{v}_{final} - \vec{v}_{initial} = \vec{v}_B -
   \vec{v}_A

we will find that the resulting vector :math:`\delta \vec{v}` has a direction
that is pointing toward the center of the circle. Since :math:`\delta t` is a
positive scalar, the equation of the acceleration shows that the acceleration
will also be pointing towards the center of the circle. For this reason, this
acceleration is aclled `centripetal` acceleration. If we take the limit as
:math:`\delta t` goes to zero we obtain the instantaneous acceleration.
Naturally, if the velocity's direction is changing at a constant rate, the
magnitude of the average centripetal acceleration will be the same as the
magnitude of the instantaneous centripetal acceleration.

We now study the magnitude of the centripetal acceleration. If we have two
velocity vectors :math:`\vec{v}_A` and :math:`\vec{v}_B` of equal magnitude, and
their difference :math:`\delta v`, it forms a triangle with two equal sides.
This is similar to the triangle `OAB` where `O` is the center of the circle,
since they have two similar edges and the same angle in between. So:

.. math:: \frac{\delta v}{v} = \frac{AB}{r}

At the limit as :math:`\delta t` goes to zero, the arc length :math:`S` and the
chord length :math:`AB` are equal, and the equation becomes:

.. math:: \frac{dv}{v} = \frac{S}{r}

Dividing both sides by :math:`dt` and using the relations :math:`a =
\frac{dv}{dt}` and :math:`v = \frac{S}{dt}`, we obtain the magnitude of the
centripetal acceleration :math:`a_c`:

.. math:: \frac{dv}{dt \cdot v} = \frac{S}{dt \cdot r} \Rightarrow \frac{a}{v} =
   \frac{v}{r}

.. math:: \Rightarrow a \rightarrow a_c = \frac{v^2}{r}

The centripetal acceleration vector is always directed radially inward toward
the center of the circle. If an object is moving in a circular trajectory, the
centripetal acceleration is `always` present, even if the mass is moving at
constant speed. The centripetal acceleration is due to the change in the
`direction` of the linear velocity vector.

Because of Newton's Second Law, the centripetal acceleration is the result of
some net forces :math:`\sum \vec{F}`, in particular the magnitude of the
centripetal force :math:`\sum \vec{F}_c` is given by:

.. math:: \sum F_c = ma_c = m \frac{v^2}{r}

Angular Acceleration
~~~~~~~~~~~~~~~~~~~~

If there is also a component of the net force on the object in the direction
tangent to the circle, then based on Newton's Second Law, this component will
provide a tangential acceleration :math:`\vec{\alpha}_t`.

We define `average angular acceleration` :math:`\vec{\alpha}_{avg}` to be the
change in an object's angular velocity :math:`\delta \vec{\omega}` over a time
interval :math:`\delta t` divided by the time interval :math:`\delta t` measured
in [:math:`rad/s^2`]:

.. math:: \vec{\alpha}_{avg} = \frac{\vec{\omega}_{final} -
   \vec{\omega}_{initial}}{t_{final} - t_{initial}} = \frac{\delta \vec{\omega}}{\delta t}

The `instantaneous angular acceleration` can be found by taking the limit as
:math:`\delta t` goes to 0:

.. math:: \vec{\alpha} = \lim_{\delta t \rightarrow 0} \vec{\alpha}_{avg} =
   \lim_{\delta t \rightarrow 0} \frac{\delta \vec{\omega}}{\delta t} =
   \frac{d\vec{\omega}}{dt}

Similarly with velocity, if :math:`\vec{\alpha}` and :math:`\vec{\omega}` have
the same direction then the object is speeding up rotationally, but if they have
opposite directions, the object is slowing down rotationally. In addition, if
the angular acceleration is constant, then the instantaneous angular
acceleration is equal to the average angular acceleration:

.. math:: \vec{\alpha}_{avg} = \vec{\alpha}

.. math:: \Rightarrow \frac{\delta \vec{v}}{\delta t} = \frac{d \vec{v}}{d t}

Additionally, we can find the relationship between angular acceleration
:math:`\alpha` and tangential acceleration :math:`a_t` with:

.. math:: a_t = \frac{dv}{dt} = \frac{d(\omega r)}{dt} = \frac{d\omega}{dt}r +
   \omega \frac{dr}{dt} = \alpha r

Total Acceleration
~~~~~~~~~~~~~~~~~~

If a rotating object speeds up or slows down, it has a tangential acceleration.
However, since it is also moving in a circle, it has a centripetal acceleration.
They have the same units and can be added as vectors to obtain the total
acceleration of the object. They are perpendicular to each other, and the
magnitude will be given by the Pythagorean theorem:

.. math:: a_{tot} = \sqrt{a_t^2 + a_c^2}

while the direction can be found via the equation:

.. math:: \tan \theta = \frac{a_t}{a_c}

Torque and Static Equilibrium
-----------------------------

TODO
