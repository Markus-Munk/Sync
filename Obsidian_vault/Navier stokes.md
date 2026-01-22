

### Formula
From [[Newtons Laws of Motion]] we introduce the Navier Stokes equation as Newtons second law applied to a fluid particle instead of a particle, meaning it now describes a continuous force field, instead of just the force on a particle.
This becomes:
$$
\rho [\partial_{t}\vec{v}+(\vec{v}\cdot \vec{\nabla})\vec{v}]=\sum_{}^{}\vec{f}
$$
Depending on which forces we allow the equation there changes on the right-hand-side.

.
.
.
.
.
.
.
.
.

$$
\rho[\partial_{t}\vec{v}+(\vec{v}\cdot\vec{\nabla})\vec{v}]=-\vec{\nabla}\rho + \eta \nabla^{2}\vec{v}+\left( \zeta + \frac{1}{3}\eta \right) \vec{\nabla}(\vec{\nabla}\cdot \vec{v})+\vec{f}
$$
Where $\zeta$ is the bulk viscosity, $\vec{f}$ is the resulting volume force (any force acting over the entire volume), 

Using the [[Stress tensor]] we differentiate with the j'th element of the stress tensor:
$$
\begin{align}
\partial_{j}\sigma_{ij} = \partial_{j}\left[ \eta(\partial_{i}v_{j}+\partial_{j}v_{i})+\left( \zeta- \frac{2}{3}\eta  \right)(\partial_{k}v_{k}\delta _{ij})\right]\\
=\eta \nabla^{2}v_{i}+\left( \zeta+\frac{1}{3}\eta \right)\partial_{i}(\nabla \cdot \vec{v})
\end{align}
$$

### solutions
The equation can be very hard to solve analytically, and there are only a few scenarios where a analytical solution is even possible.
