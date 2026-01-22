## Solving [[Navier stokes]] analytically
### No slip boundary, Coutte flow
fluid between two parallel, horizontal, infinite surfaces, where the top surface has constant velocity $\vec{v}_{topwall}=v_{0} \vec{e}_{x}$.
We observe the system after some time, meaning that the "terminal velocity" of the velocity field has been reached, and the velocity field is therefore now constant in time. 

The above assumptions give us that, $\vec{v}(x,y,z,t)$ becomes $\vec{v}(z)$ as there is no translational dependence nor time dependence. We can also conclude that the velocity must be **only** in the x direction as there are no forces in the other directions. Therefore, we know that $\vec{v}(z)=v_{x}(z)\vec{e}_{x}$

This means:
- $\nabla \cdot \vec{v}=0$
- $\partial_{t}\vec{v}=0$
- $(\vec{v}\cdot \vec{\nabla})\vec{v}$

We also know that the pressure must be only dependent upon the z position as the bounderys of the system in the x and y direction are infinitely far away.

This means $-\nabla p(z)=-(\partial_{z}p(z))\vec{e}_{z}$

Substituting the above into the [[Navier stokes]] we get:
$$
\begin{align}
\rho[\partial_{t}\vec{v}+(\vec{v}\cdot\vec{\nabla})\vec{v}]=-\vec{\nabla}\rho + \eta \nabla^{2}\vec{v}+\left( \zeta + \frac{1}{3}\eta \right) \vec{\nabla}(\vec{\nabla}\cdot \vec{v})+\vec{f} \\
\vec{0}=-\partial_{z}p(z)\vec{e}_{z} +\eta \nabla^{2}\vec{v}_{x}(z)\vec{e}_{x}+\vec{0}-\rho g \vec{e}_{z}
\end{align}
$$
The above equation can then be observed compenent wise giving us two equations:
For the z direction:
$$
\begin{align}
0=-\vec{e}_{z}\partial_{z}p(z)-\vec{e}_{z}\rho g \\
\partial_{z}p(z)=-\rho g \\
 \text{ (we integrate)}\\
p(z)=-\rho gz+p_{0}
\end{align}
$$
For the x direction:
$$
0=\eta \partial_{z}^{2}v_{x}(z)
$$
Where the solution for the x direction is to observe that the solution must be linear, and using the boundary condition of [[No slip boundary]], meaning we have $v=0$ at the bottom and $v=v_{0}$ at the top, we get that the solution is: $v_{x}(z)=\frac{v_{0}}{h}z$


### Reynolds number
$$\mathrm{Re}=\frac{\lvert \rho(\vec{v}\cdot \vec{\nabla})\vec{v} \rvert}{\lvert \eta \nabla^{2}\vec{v} \rvert} =\frac{\text{advective acceleration}}{\text{Vicous term}}$$
Can be approximated
$$
\approx \frac{\rho L u}{\eta} =\frac{Lu}{\nu}
$$


### Poiseuille flow
Setup:
WE observe a liquid between two fixed surfaces where the is a pressure gradient, which is constant but nonzero at all points in the liquid.

As the pressure gradient is constant, and that there is [[No slip boundary]], we get that: $v(x,y,z,t)=v_{x}(z)\vec{e}_{x}$