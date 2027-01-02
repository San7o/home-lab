Rotations
=========

Notes from "A Student's Guide to Rotational Motion".

Summary
-------

.. list-table:: Comparison of Linear and Rotational Motion
   :header-rows: 1
   :widths: 25 37 38

   * - Physical quantity
     - Linear motion
     - Rotational motion
   * - Position
     - Linear position, :math:`x`
     - Angular position, :math:`\theta`
   * - Displacement
     - Linear displacement, :math:`\Delta x`
     - Angular displacement, :math:`\Delta \theta`
   * - Space
     - Distance, :math:`s` (m)
     - Angle, :math:`\theta` (rad)
   * - Velocity
     - Linear velocity, :math:`v = \frac{dx}{dt}` (m/s)
     - Angular velocity, :math:`\omega = \frac{d\theta}{dt}` (rad/s)
   * - Acceleration
     - Linear acceleration, :math:`a = \frac{dv}{dt}` (m/s²)
     - Angular acceleration, :math:`\alpha = \frac{d\omega}{dt}` (rad/s²)
   * - Constant acceleration equation
     - :math:`v = v_0 + at`
     - :math:`\omega = \omega_0 + \alpha t`
   * - Position equation
     - :math:`x = x_0 + v_0t + \frac{1}{2}at^2`
     - :math:`\theta = \theta_0 + \omega_0t + \frac{1}{2}\alpha t^2`
   * - Velocity-position equation
     - :math:`v^2 = v_0^2 + 2a(x-x_0)`
     - :math:`\omega^2 = \omega_0^2 + 2\alpha(\theta-\theta_0)`
   * - Mass / inertia
     - Inertial mass, :math:`m` (kg)
     - Moment of inertia, :math:`I` (kg·m²)
   * - Newton's second law
     - :math:`F = ma`
     - :math:`\tau = I\alpha`
   * - Force / torque
     - Force, :math:`F` (N)
     - Torque, :math:`\tau = rF\sin\phi` (N·m)
   * - Work
     - :math:`W = Fs\cos\phi` (J)
     - :math:`W = \tau\theta` (J), for constant torque
   * - Kinetic energy
     - :math:`E_k = \frac{1}{2}mv^2`
     - :math:`E_k = \frac{1}{2}I\omega^2`
   * - Potential energy
     - :math:`E_p = mgh` (gravitational)
     - :math:`E_p = \frac{1}{2}k_\theta\theta^2` (torsional spring)
   * - Total mechanical energy
     - :math:`E = \frac{1}{2}mv^2 + E_p`
     - :math:`E = \frac{1}{2}I\omega^2 + E_p`
   * - Power
     - :math:`P = Fv` (W)
     - :math:`P = \tau\omega` (W)
   * - Momentum
     - Linear momentum, :math:`p = mv` (kg·m/s)
     - Angular momentum, :math:`L = I\omega` (kg·m²/s)
   * - Impulse
     - :math:`J = F\Delta t = \Delta p` (N·s)
     - Angular impulse, :math:`J_\theta = \tau\Delta t = \Delta L` (N·m·s)
   * - Conservation of momentum
     - :math:`p = \text{constant}` (if net external force is zero)
     - :math:`L = \text{constant}` (if net external torque is zero)
   * - Equilibrium condition
     - :math:`\sum F = 0`
     - :math:`\sum \tau = 0`
   * - Friction
     - Linear friction force, :math:`F_f = \mu N`
     - Friction torque, :math:`\tau_f = rF_f`
   * - Spring force
     - Hooke's law, :math:`F = -kx`
     - Torsional spring, :math:`\tau = -k_\theta\theta`
   * - Frequency
     - :math:`f = \frac{1}{T}` (Hz)
     - :math:`f = \frac{1}{T}` (Hz)
   * - Period
     - :math:`T = \frac{1}{f}` (s)
     - :math:`T = \frac{1}{f} = \frac{2\pi}{\omega}` (s)
   * - Relation to radius
     - Tangential displacement, :math:`s`
     - :math:`s = r\theta`
   * - Tangential velocity
     - :math:`v`
     - :math:`v = r\omega`
   * - Tangential acceleration
     - :math:`a`
     - :math:`a_t = r\alpha`
   * - Centripetal acceleration
     - Not applicable to purely rectilinear motion
     - :math:`a_c = r\omega^2 = \frac{v^2}{r}`
   * - Centripetal force
     - Not applicable to purely rectilinear motion
     - :math:`F_c = \frac{mv^2}{r} = mr\omega^2`
   * - Radius of gyration
     - Not applicable
     - :math:`I = mk^2`
   * - Parallel-axis theorem
     - Not applicable
     - :math:`I = I_{\mathrm{cm}} + md^2`
   * - Angular frequency
     - Not applicable
     - :math:`\omega = 2\pi f`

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
a time interval :math:`\Delta t`, then the speed (average or instantaneous) will
be the arc length divided by the time interval:

.. math:: v = \frac{S}{\Delta t} = \frac{S}{t_2 - t_1}

During one period :math:`T`:

.. math:: v = \frac{S}{\Delta t} = \frac{2\pi r}{T} = 2 \pi r f

Notice that the speed depends on the radius :math:`r` which is the distance from
the center of the rotating mass. Considering this, how does one describe the
speed of the disk? Since it depends on a point, should we pick a point on the
rim of the disk? Or at the midpoint? Such a choice will imply that there is a
point on the disk that is special to us, and we will have to find such a
special point for all rotating objects of different shapes!

We observe that all points need to traverse through an angle :math:`\Delta
\theta`, which represents a better way of describing the disk's displacement
during rotation than does the traversed arc length. If the disk is rigid, then
all its points will have the same angular displacement during the same time
interval, even though they did not travel equal arc lengths.

We can measure angular displacement in radians. The angle :math:`\theta` in
radians is given by the ratio:

.. math:: \theta = \frac{S}{r} \Rightarrow S = r\theta

The magnitude of the `average angular velocity` :math:`\omega_{avg}` is an
object's angular displacement :math:`\Delta \theta` that occurs within a time
interval :math:`\Delta t` divided by this time interval :math:`\Delta t`:

.. maht:: \omega_{avg} = \frac{\Delta \theta}{\Delta t}

This is a vector quantity with the SI unit of radians per second [rad/s] and
direction pointing along the axis of rotation of the object. The direction at
any moment is given by the right-hand rule. The right-hand rule says that if we
grasp the axis of rotation with our right hand so that our four fingers curl the
direction of rotation of the object, then our extended thumb points in the
direction of the angular velocity vector.

By definition, we also see that if :math:`\Delta t` is equal to 1 period (i.e.,
:math:`\Delta t = T`), then :math:`\Delta \theta` will be equal to :math:`2\pi`
[rad]. Thus,

.. math:: \omega_{avg} = \frac{\Delta \theta}{\Delta t} = \frac{2\pi}{T} = 2 \pi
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
:math:`\Delta \vec{\theta}` is! This allows us to define the concept of the
`instantaneous angular velocity` :math:`\vec{\omega}` in a way that does justice
to what we know about vectors and maintains the analogy with translational
motion:

.. math:: \vec{\omega} = \frac{d \vec{\theta}}{d t}

If the points of a rigid object execute circular motion about the axis of
rotation, :math:`d\vec{\theta}` is the same for all points, and this so is
:math:`\vec{\omega}`, and it does not depend on the radius :math:`r`.

If the instantaneous angular velocity :math:`\vec{\omega}` is constant, then it
will be equal to the average angular velocity :math:`\vec{\omega}_{avg}`:

.. math:: \omega_{avg} = omega \Rightarrow \frac{\Delta \theta}{\Delta t} =
   \frac{d \Delta}{d t}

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

.. math:: \vec{a}_{avg} = \frac{\Delta \vec{v}}{\Delta t}

Let's assume that at time :math:`t_i` the particle is at point :math:`A` and has
velocity :math:`\vec{v}_{initial} = \vec{v}_A` while at time :math:`t_f` the
particle is at point :math:`B` and had velocity :math:`\vec{v}_{final} =
\vec{v}_B`. Then if we perform vector subtraction:

.. math:: \Delta \vec{v} = \vec{v}_{final} - \vec{v}_{initial} = \vec{v}_B -
   \vec{v}_A

we will find that the resulting vector :math:`\Delta \vec{v}` has a direction
that is pointing toward the center of the circle. Since :math:`\Delta t` is a
positive scalar, the equation of the acceleration shows that the acceleration
will also be pointing towards the center of the circle. For this reason, this
acceleration is aclled `centripetal` acceleration. If we take the limit as
:math:`\Delta t` goes to zero we obtain the instantaneous acceleration.
Naturally, if the velocity's direction is changing at a constant rate, the
magnitude of the average centripetal acceleration will be the same as the
magnitude of the instantaneous centripetal acceleration.

We now study the magnitude of the centripetal acceleration. If we have two
velocity vectors :math:`\vec{v}_A` and :math:`\vec{v}_B` of equal magnitude, and
their difference :math:`\Delta v`, it forms a triangle with two equal sides.
This is similar to the triangle `OAB` where `O` is the center of the circle,
since they have two similar edges and the same angle in between. So:

.. math:: \frac{\Delta v}{v} = \frac{AB}{r}

At the limit as :math:`\Delta t` goes to zero, the arc length :math:`S` and the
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
change in an object's angular velocity :math:`\Delta \vec{\omega}` over a time
interval :math:`\Delta t` divided by the time interval :math:`\Delta t` measured
in [:math:`rad/s^2`]:

.. math:: \vec{\alpha}_{avg} = \frac{\vec{\omega}_{final} -
   \vec{\omega}_{initial}}{t_{final} - t_{initial}} = \frac{\Delta \vec{\omega}}{\Delta t}

The `instantaneous angular acceleration` can be found by taking the limit as
:math:`\Delta t` goes to 0:

.. math:: \vec{\alpha} = \lim_{\Delta t \rightarrow 0} \vec{\alpha}_{avg} =
   \lim_{\Delta t \rightarrow 0} \frac{\Delta \vec{\omega}}{\Delta t} =
   \frac{d\vec{\omega}}{dt}

Similarly with velocity, if :math:`\vec{\alpha}` and :math:`\vec{\omega}` have
the same direction then the object is speeding up rotationally, but if they have
opposite directions, the object is slowing down rotationally. In addition, if
the angular acceleration is constant, then the instantaneous angular
acceleration is equal to the average angular acceleration:

.. math:: \vec{\alpha}_{avg} = \vec{\alpha}

.. math:: \Rightarrow \frac{\Delta \vec{v}}{\Delta t} = \frac{d \vec{v}}{d t}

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

We know from linear motion and Newton's Second Law that to get an object to
accelerate we have to apply a force. Now we seek the equivalent of force in
rotational motion, which we will call `torque`. Picture a mass at rest connected
to a point with a rod; intuitively, if we apply a force to an object at an
angle, then the object will start rotating because of the perpendicular force to
the plane :math:`F\sin \phi`. We also observe that where the force is exerted
does matter: the further away the same force is exerted from the axis of
rotation, the easier it is to rotate the system. This is why the door handle is
places the farthest possible distance from the axis of rotation.

In general, the torque :math:`\vec{\tau}` due to a force is the physical
quantity that describes the ability a force has to rotate an object. Just like
forces cause accelerations, torques cause angular acceleration. We saw that the
torque is related to the applied force :math:`\vec{F}`, the position vector
pointing from the axis of rotation to the point of application of this force
:math:`\vec{r}`, and the sine of the angle between these two vectors. We know
that when a physical quantity is the result of two vectors which are related
through the sine of the angle between them, the cross product is usually
involved. Indeed, the torque due to a force is defined as:

.. math:: \vec{\tau} = \vec{r} \times \vec{F}

and has SI units of [Nm]. The magnitude is given by:

.. math:: |\vec{\tau}| = | \vec{r} | | \vec{F} | \sin \phi

Because torque is a cross product between the two vectors :math:`\vec{r}` and
:math:`\vec{F}`, it is also a vector whose direction is given by the right-hand
rule. We can write:

.. math:: |\vec{r}| \sin \phi = d

where :math:`d` corresponds to the perpendicular distance from the line of
action of the force (i.e., the line that contains the vector :math:`\vec{F}`) to
the axis of rotation. :math:`d` is called the moment arm (or lever arm) and
allows us to write the magnitude of the torque as:

.. math:: | \vec{tau} | = | \vec{r} | | \vec{F} | \sin \phi = | \vec{F} | d

Note that when we calculate the torque, we always need to specify the axis of
rotation. If :math:`\vec{F}` is not located in the plane perpendicular to the
axis of rotation, then the torque about the axis of rotation is given by the
component of the force which is perpendicular to the axis. In summary, only the
component of the force that is perpendicular to both the axis or rotation and
:math:`\vec{r}` can produce a torque about that axis. Since rotational motion
can be fully described by vectors normal to the plane of rotation, we are
reducing the two-dimensional rotational motion to a one-dimensional problem. If
we have multiple forces, we can consider the net torque :math:`\sum \vec{\tau}`
that is the vector sum of all the torques.

When finding the torque of a force about an axis (let's assume the :math:`z`
axis), we can either work with the force :math:`\vec{F}` directly or with the
components :math:`\vec{F}_x` and :math:`\vec{F}_y` of the force:

.. math:: \vec{\tau} = \vec{r} \times \vec{F} = \vec{r} \times (\vec{F}_x +
   \vec{F}_y) = \vec{r} \times \vec{F}_x + \vec{r} \times \vec{F}_y =
   \vec{\tau}_x + \vec{\tau}_y

This is useful because it simplifies finding the angles with respect to the
coordinate system.

Static equilibrium of a Rigid Body
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Since we now have two types of motion to consider, translational and rotational,
we have two types of equilibrium. In the case of translational motion, we recall
that an object is in translational equilibrium when the net force on that object
is equal to zero. We define rotational equilibrium in a similar way, namely,
when the net torque on an object is zero. When the net torque on an object is
zero, the angular acceleration of the object is zero, which means the object is
either not rotating or rotating with constant angular velocity.

For an object to be in `static equilibrium`, therefore, it has to be both in
translational and rotational equilibrium:

.. math:: \sum \vec{F} = 0

.. math:: \sum \vec{\tau} = 0

It is important to note that the rotational equilibrium needs to hold no matter
the particular axis of acceleration we choose.

Rotational Dynamics
-------------------

Suppose we have a mass :math:`m` attached to a road at position :math:`\vec{r}`
from the origin origin `O`, and we apply a force :math:`\vec{F}` at an angle
:math:`\vec{\phi}` with the position vector :math:`\vec{r}`. As discussed
before, only the component of :math:`\vec{F}` that is perpendicular to
:math:`\vec{r}` causes mass :math:`m` to start rotating:

.. math:: \sum \vec{F} = m \vec{a} \Rightarrow | \vec{F} | \sin \phi = m |
   \vec{a} |

We can rewrite this in terms of the rotational quantities, using :math:`a = r
\alpha`, where :math:`\alpha` is the angular acceleration:

.. math:: | \vec{F} | \sin \phi = m | \vec{a} | = m | \vec{r} | | \vec{\alpha} |

Multiplying both sides of this equation by :math:`| \vec{r} |`, we find that the
left side simply becomes the magnitude of the torque due to :math:`\vec{F}`. The
right side becomes a product of a constant, which we will call the moment of
inertia :math:`I` of this point mass about an axis:

.. math:: | \vec{F} | \sin \phi = m | \vec{r} | | \vec{\alpha} |

.. math:: \Rightarrow | \vec{r} | | \vec{F} | \sin \phi = m r^2 \alpha

.. math:: \Rightarrow | \vec{\tau} | = I | \vec{\alpha} |

In the case of multiple forces, there could in principle be multiple torques on
the mass about the same axis of rotation:

.. math:: \sum \vec{\tau} = I \vec{\alpha}

for constant :math:`I`.

Just as we know that forces cause linear accelerations with the net force and
the linear acceleration having the same direction, in rotational motion we see
that torques cause angular accelerations with the net torque and angular
acceleration having the same direction. `This is Newton's Second Law for
rotational motion`.

From the definition of torque :math:`\sum \tau = r \sum F \sin \phi`, if
:math:`\sum F`, :math:`r` and :math:`\phi` are constant, then :math:`\sum \tau`
is constant, and :math:`\vec{\alpha}` is also constant. Thus, we can write the
equations:

.. math:: \omega = \omega_0 + \alpha \Delta t

.. math:: \Delta \theta = \omega_0 \Delta t + \frac{1}{2} \alpha \Delta t^2


Moment of Inertia
-----------------

Let's consider an arbitrary shaped rigid body. Imagine we apply a force that
causes it to rotate with some angular acceleration about an axis that remains
fixed. We can consider this solid object as a collection of :math:`n` small
masses :math:`m_1, m_2, ..., m_n`, which are at distances :math:`r_1, r_2, ...,
r_n`, respectively, from the axis of rotation. Each small mass will experience a
torque :math:`\tau_1, \tau_2, ... ,\tau_n`. Then, for the object as a whole, we
will have:

.. math:: \sum \vec{\tau}_z = \vec{\tau}_1 + \vec{\tau}_2 + ... + \vec{\tau}_n

.. math:: = I_1 \vec{\alpha}_1 + I_2 \vec{\alpha}_2 + ... + I_n \vec{\alpha}_n

.. math:: = (m_1 r_1^2 \vec{\alpha}_1 + m_2 r_2^2 \vec{\alpha}_2 + ... + m_n
   r_n^2 \vec{\alpha}_n)

Since this is a rigid body, all the small masses will rotate with the same
angular acceleration :math:`\vec{\alpha}`:

.. math:: \sum \vec{\tau} = (m_1r_1^2 + m_2 r_2^2 + ... + m_n r_n^2) \vec{\alpha} = (\sum_{i=1}^n m_i r_i^2) \vec{\alpha}

From this equation, we see that the moment of inertia of this arbitrarily shaped
extended rigid body is:

.. math:: I = \sum_{i=1}^n m_i r_i^2

By considering the limit where the masses become infinitesimal:

.. math:: I = \int r^2 dm

To calculate the moment of inertia of a continuous object, such as an uniform
disk, we need to exploit some symmetries. In this particular example, we can
consider the disk as made up of infinitely many rings of different radius. Since
we are integrating on :math:`dm`, we need a way to express the mass in term of
the radius. We can use the surface density :math:`\sigma` defined as mass per
area:

.. math:: \sigma = \frac{dm}{dA} = \frac{dm}{2\pi r dr} \Rightarrow dm =
   \sigma^2 \pi r dr

Therefore:

.. math:: I_O = \int r^2 dm = \int_0^R r^2 \sigma^2 \pi r dr = 2 \pi \sigma
   \frac{R^4}{4}

However, because the disk is uniform of mass :math:`M` and area :math:`A = \pi
R^2`, we can also say that :math:`\sigma = M / A = M / (\pi R^2)`:

.. math:: I_O = 2 \pi \frac{M}{\pi R^2} \frac{R^4}{4} = \frac{1}{2} M R^2

To find the moment of inertia of composite areas, which are areas made by
combining simple-shaped areas like squares or circles, we can algebraically sum
all these moments. If there are any holes in the area, then the momentum of
inertia associated with the missing mass should be subtracted, since it does not
contribute to the moment of inertia of the composite object.

Perpendicular Axis Theorem for 3D Objects
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For a 3D object, given three orthogonal axes :math:`x, y` and :math:`z` and the
moments of inertia of the object about the three axes :math:`I_x, I_y` and
:math:`I_z`, respectively, then:

.. math:: I_x + I_y + I_z = 2 \int (x^2 + y^2 + z^2)^2 dm

In the special case of a planar object:

.. math:: I_z = I_x + I_y

Angular Momentum
----------------

Recall that the linear momentum :math:`\vec{p}` is a property of all moving
masses and is defined as the product of an object's mass :math:`m` and velocity
:math:`\vec{v}`:

.. math:: \vec{p} = m \vec{v}

We can use the change in an object's momentum to determine the net force
:math:`\sum \vec{F}` exerted on it:

.. math:: \sum \vec{F} = \frac{d\vec{p}}{dt}

We see that the momentum of an object changes only when a net force is exerted
on it by another object. It is possible to speak in a similar way about bodies
in rotational motion and the effect they have on objects with which they come
into contact using the `angular momentum` :math:`\vec{L}`:

.. math:: \sum \vec{\tau} = \frac{d \vec{L}}{dt}

Consider a mass rotating over an axis with a force:

.. math:: \sum \vec{\tau} = \vec{r} \times \sum \vec{F} = \vec{r} \times
   \frac{d \vec{p}}{dt}

Now let's make some clever substitutions. Since the definition of linear
momentum has the same direction as :math:`\vec{v} = \frac{d\vec{r}}{dt}`, then:

.. math:: \vec{v} \times \vec{p} = \frac{d\vec{r}}{dt} \times \vec{p } =0

Because this is equal to `0`, we can write:

.. math:: \sum \vec{\tau} = \vec{r} \times \frac{d\vec{p}}{dt} + 0

.. math:: \vec{r} \times \frac{d\vec{p}}{dt} + \frac{d\vec{r}}{dt} \times \vec{p}

.. math:: \frac{d(\vec{r} \times \vec{p})}{dt}

Thus, we see that angular momentum is defined as:

.. math:: \vec{L} = \vec{r} \times \vec{p}

For the point mass:

.. math:: | \vec{L} | = | \vec{r} \times \vec{p} | = r p \sin \phi = r m v \sin
   \phi

The direction of :math:`\vec{L}` follows the right hand rule, with the fingers
in the direction of :math:`\vec{p}`.

In systems of discrete masses:

.. math:: \vec{L}_{tot} = (\sum_{i=1}^n m_i r_i^2) \vec{\omega}

If the system is continuous:

.. math:: \vec{L} = (\int r^2 dm) \vec{\omega} = I \vec{\omega}

Change in Angular Momentum
^^^^^^^^^^^^^^^^^^^^^^^^^^

We can classify forces on objects in a system based on whether or not the source
of the force is within the system (internal force) or outside the system
(external force). The net force on the system can then be written as the sum of
all the internal and external forces:

.. math:: \sum \vec{F} = \vec{F}_{int, 1} + \vec{F}_{int, 2} + ... +
   \vec{F}_{ext, 1} + \vec{F}_{ext, 2} + ... = \sum \vec{F}_{int} + \sum
   \vec{F}_ext

Because of Newton's Third law, :math:`\sum \vec{F}_{int} = 0`, so:

.. math:: \sum \vec{\tau} = \sum \vec{\tau}_{int} + \sum \vec{\tau}_{ext} =
   \vec{r} \times \sum \vec{F}_{int} + \vec{r} \times \sum \vec{F}_ext = \vec{r}
   \times \sum \vec{F}_{ext} = \sum \vec{\tau}_{ext}

.. math:: \Rightarrow \sum \vec{\tau} = \sum \vec{\tau}_{ext}

So, for a system of point masses or a rigid body, Newton's second Law for
rotational motion becomes:

.. math:: \sum \vec{\tau} = \sum \vec{\tau}_{ext} = \frac{d \vec{L}_{tot}}{dt}

Indeed, for constant :math:`I` we get:

.. math:: \sum \vec{\tau} = \frac{d \vec{L}}{dt} = \frac{d (I \vec{\omega})}{dt}
   = \frac{dI}{t} \vec{\omega} + I \frac{d \vec{\omega}}{dt}

If :math:`I` is constant, then :math:`\frac{dI}{dt} = 0`, so the first term
disappears, and using :math:`\frac{d\vec{\omega}}{dt} = \vec{\alpha}` we are
left with:

.. math:: \sum \vec{\tau} = I \vec{\alpha}

Conservation of Angular Momentum
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Let's write the most general expression of Newton's Second Law for rotational
motion to describe a system of objects:

.. math:: \sum \vec{\tau}_{ext} = \frac{d \vec{L}_{tot}}{dt}

If we multiply both sides with :math:`dt` and take the integral of the equation:

.. math:: \int_{t_i}^{t_f} \sum \vec{\tau} dt = \int_{\vec{L}_{tot, i}}^{\vec{L}_{tot, f}} d\vec{L}_{tot}

We now define the left-hand side of the equation to be equal to the rotational
impulse:

.. math:: \vec{\textit{I}}_{ext, r} := \int_{t_i}^{t_f} \sum \vec{\tau}_{ext} dt

So:

.. math:: \vec{\textit{I}}_{ext, r} = \int_{\vec{L}_{tot, i}}^{\vec{L}_{tot, f}} d\vec{L}_{tot} = \vec{L}_{tot, f} - \vec{L}_{tot, i} = \Delta \vec{L}_{tot}

or:

.. math:: \vec{L}_{tot, i} + \vec{\textit{I}}_{ext, r} = \vec{L}_{tot, f}

This is the Angular Momentum-Impulse Theorem, which is really Newton's Second
Law for rotational motion written in a different form. Therefore, it is always
true.

If the rotational impulse :math:`\vec{\textit{I}}_{ext, r}` is zero, then the
total angular momentum remains constant in both magnitude and direction:

.. math:: \vec{L}_{tot, i} = \vec{L}_{tot, f}

Work and Energy
---------------

Recall the definition of work:

.. math:: W = \int dW = \int_{S_i}^{S_f} \vec{F} \cdot d\vec{S} =
   \int_{S_i}^{S_f} F dS \cos \phi

where :math:`\vec{F}` is the force exerted on the object, :math:`d\vec{S}` is
the infinitesimal displacement of the object, and :math:`\phi` is the angle
between these two vectors. Since we are computing the scalar product between
force and displacement, only the component of the force that is parallel to the
displacement does work. Work expresses how much energy is transformed from one
form to another. Then, using the concept of work and Newton's Second Law, we can
define kinetic energy and derive the Work-Kinetic Energy theorem. We will follow
a similar trajectory for rotational motion.

Since :math:`d\vec{S} = d \vec{\theta} \times \vec{r}`, the work :math:`dW` done
by the force :math:`\vec{F}` during the interval :math:`dt` is given by:

.. math:: dW = \vec{F} \cdot d\vec{S} = \vec{F} \cdot (d\vec{\theta} \times
   \vec{r})

We can now use the identity that :math:`\vec{A} \cdot (\vec{B}\times \vec{C}) =
\vec{B} \cdot (\vec{C}\times \vec{A})` so the equation becomes:

.. math:: dW = d\vec{\theta} \cdot (\vec{r} \times \vec{F}) = d \vec{\theta}
   \times \vec{\tau} = \vec{\tau} \cdot d \vec{\theta}

Therefore:

.. math:: W = \int dW = \int_{\theta_i}^{\theta_f} \vec{\tau} \cdot d\vec{\theta} = \int_{\theta_i}^{\theta_f} \tau d\theta \cos \phi

Now, we know that the total work is given by the formula (I will not demonstrate
it here), also known as `Kinetic Energy`:

.. math:: W_{net} = \int_{S_i}^{S_f} \sum \vec{F} \cdot d\vec{S} =
   \frac{1}{2}mv^2

In a similar way, we can derive the net torque:

.. math:: W_{net, torque} = \int_{\theta_i}^{\theta_f} \sum \vec{\tau} \cdot d
   \vec{\theta}

If the moment of inertia is constant, then :math:`\sum \vec{\tau} = I
\vec{\alpha}`:

.. math:: W_{net, torque} = \int_{\theta_i}^{\theta_f} I \vec{\alpha} \cdot d
   \vec{\theta} = \int_{\theta_i}^{\theta_f} I \frac{d\vec{\omega}}{dt} \cdot
   d\vec{\theta} = \int_{\theta_i}^{\theta_f} I d\vec{\omega} \cdot
   \frac{d\vec{\theta}}{dt} = \int_{\omega_i}^{\omega_f} I \vec{\omega} \cdot
   d\vec{\omega}

Now using :math:`d \vec{\omega} \cdot \vec{\omega} = \frac{1}{2} d(\omega^2)`,
then:

.. math:: W_{net, torque} = \frac{I}{2} \int_{\omega_i}^{\omega_f} d(\omega^2) =
   \frac{1}{2} I \omega^2_f - \frac{1}{2} I \omega^2_i

And we define:

.. math:: K_{rot} = \frac{1}{2} I \omega^2

In this form, this equation says that the net work done by all torques results
in the change in the rotational kinetic energy of the object. We can easily
extend these equations and apply them to a system of objects, where we could
have multiple forces or torques on different objects in the system:

.. math:: K_{rot, tot} = K_{rot, 1} + K_{rot, 2} + ... + K_{rot, n}

For a system of masses, or a continuous rigid body:

.. math:: K_{rot} = \frac{1}{2}m_1 \omega^2 r_1^2 + \frac{1}{2}m_2 \omega^2
   r_2^2 + ... + \frac{1}{2} m_n \omega^2 r_n^2 = \frac{1}{2} \omega^2 (m_1
   r_1^2 + m_2r_2^2 + ... + m_n r_n^2) = \frac{1}{2} \omega^2 (\int_{i=1}^n m_i
   r_i^2)

.. math:: K_{rot} = \frac{1}{2} \omega^2 (\int r^2 dm)

Power due to a Torque
^^^^^^^^^^^^^^^^^^^^^

In linear motion, we defined the instantaneous power :math:`P` of a force the be
the rate at which a force does work:

.. math:: \frac{dW}{dt} = \frac{\vec{F} \cdot d\vec{S}}{dt} = \vec{F} \cdot
   \vec{v}

If we are looking at the power due to the net force:

.. mah:: P_{net} = \sum \vec{F} \cdot \vec{v}

In a similar way, we can find the power delivered by a torque in rotational
motion:

.. math:: P_{rot} = \frac{dW}{dt} = \frac{\vec{\tau} \cdot d\vec{\theta}}{dt} =
   \vec{\tau} \cdot \vec{\omega}

.. math:: P_{net, torque} = \sum \vec{\tau} \cdot \vec{\omega}

Conservation of Energy and Mechanical Energy
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Like for linear motion:

.. math:: W_{net, torque} = W_{\tau, CF} + W_{\tau, NCF}

.. math:: K_{rot, i} + W_{\tau, CF} + W_{\tau, NFC} = K_{rot, f}

.. math:: K_{rot, i} + U_i + W_{\tau, NCF} = K_{rot, f} + U_f

If :math:`W_{\tau NCF} = 0` then:

.. math:: K_{rot, i} + U_i = K_{rot, f} + U_f

Combining Translation and Rotation
----------------------------------

Chasles's Theorem
^^^^^^^^^^^^^^^^^

Chasles' theorem tells us that we can study the general motion of any rigid body
by combining two independent motions: one is the translational motion of the
center of mass, and the second is the rotation of all points of the body about
the axis through the center of mass.

Energy of Objection in both Translational and Rotational Motion
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Studying the energy, a system that combines both translational motion and
rotational motion will yield the total kinetic energy:

.. math:: K_{tot} = K_{cm} + K_{rot} = \frac{1}{2}m v_{cm}^2 + \frac{1}{2} I
   \omega^2

An interesting property is the ration of energy:

.. math:: \frac{K_{cm}}{K_{rot}} = \frac{\frac{1}{2}M v_{cm}^2}{\frac{1}{2} I
   \omega^2} = \frac{M \omega^2 R^2}{I \omega^2} = \frac{M R^2}{I}

This tells us what percentage of he work done on a rolling object results in a
change in the translational kinetic energy vs the rotational kinetic energy.
