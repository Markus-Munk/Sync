### Definition
From the formulae in the [[Electrostatic Triangle]] we notice a [[Poisson equation]] on the form:
$$
\nabla^{2}V=-\frac{\rho}{\epsilon_{0}}
$$
When we apply that for some point $r_{0}$ that $\rho=0$, we get the form:
$$
\nabla^{2}V|_{r_{0}}=0
$$
Which is a [[Laplace equation]].

### Solving the equation
We have two conditions which must apply to the solution:

 - $$V|_{r_{0}}=\frac{1}{4\pi R^{2}}\oint_{\text{sphere}} V\mathrm{d}a$$
 - $V$ can have no local extrema, and therefore all extrema must lie upon the border. 
We see here that the formula given requires knowledge of the $V$ field, upon the spherical shell with radius R surrounding the point $r_{0}$. 

### Uniqueness theorems
To solve the equation we are given two uniqueness theorems:
 **1:**
 For some volume $\Omega$ with some [[Electric potential]] $V_{\partial \Omega}$ upon the border $\partial \Omega$ we have that the potential within the volume must satisfy the [[Poisson equation]] $\nabla^{2}V=-\frac{\rho}{\epsilon_{0}}$. 
The above situation leads to:
 - any solution to the [[Laplace equation]] within the volume is uniquely defined if $V_{\partial \Omega}$ is defined.
 - The [[Electric potential]] is uniquely defined within $\Omega$ if the charge density throughout $\Omega$, and $V$ upon $\partial \Omega$ are defined at all possible points.

**2:**




### Image method
**Basic idea:**
We build some construction which fits the conditions specified by the uniqueness theorems along with the original situations boundary conditions. 
We then find a solution for the simpler created situation along with the uniqueness of the solution to find some potential which must be true for both.


### Separation of variables

$$
\begin{align}

\nabla\cdot \vec{E}=\frac{\rho}{\epsilon_{0}} \\
\nabla \times \vec{E}=0 \\
\vec{E}=\nabla V \\
\nabla^{2}V=\frac{\rho}{\epsilon_{0}} \text{ if no charge } \implies \nabla^{2}V=0 
\end{align}
$$

We wish to solve for $V$.
**In Cartesian coordinates:**
$$
\begin{align}
V(x,y,z) \\
\nabla^{2}V=\partial_{x}^{2}V+\partial_{y}^{2}V+\partial_{z}^{2}V
\end{align}
$$

#### General 2D solution
Assume first that $V(x,y,z)=V(x,y)$ and thereafter that: $V(x,y)=X(x)Y(y)$
This gives us:
$$
\begin{align}
\partial_{x}^{2}(XY)+\partial_{y}^{2}(XY)=Y\partial _{x}^{2}X+X\partial_{y}^{2}Y=0 \\
\frac{1}{X}\partial_{x}^{2}X+\frac{1}{Y}\partial_{y}^{2}Y=0 \\
\end{align}
$$
we then argue that $C_{1}+C_{2}=0$ where:
$$
\frac{1}{X}\partial_{x}^{2}X=C_{1} \hspace{0.5cm}\text{and}\hspace{0.5cm} \frac{1}{Y}\partial_{y}^{2}Y=C_{2}
$$
This follows from the fact that the two terms must equal zero **for all combinations of x and y**, and they must therefore be constants of opposite signage.
From the above therefore follows that:
$$
\partial_{x}^{2}X=k^{2}X \hspace{0.5cm}\text{and}\hspace{0.5cm}\partial_{y}^{2}Y=-k^{2}Y
$$
as $C_{1}=k^{2} \hspace{0.5cm}\text{and}\hspace{0.5cm}C_{2}=-C_{1}=-k^{2}$
The solution for such a system gives us:
$$
\begin{align}
X(x)=A\mathrm{e}^{kx}+B\mathrm{e}^{-kx} \\
Y(y)=C\sin ky+D\cos ky
\end{align}
$$
The constants for such a system can then be derived using the boundary conditions/symmetry of the given 2D-system.


### Spherical coordinates
$$
V(r,\theta ,\phi)
$$
We assume azimuthal symmetry, meaning the potential doesn't depend upon the angle $\phi$.
therefore $V(r,\theta)$.

