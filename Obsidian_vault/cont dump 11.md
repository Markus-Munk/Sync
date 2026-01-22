### Wave equation
We observe a gaussian function along the x-y plane, which is mirrored along the x axis. Within we contain a [[Trigonometric functions|sine function]]

$$
f(s)=A\cos(k(s-s_{0}))e^{-\frac{(s-s_{0})^{2}}{2\sigma^{2}}}
$$

$$
f(s)_{\Delta}=A\cos(k(s-s_{0}-\Delta s))e^{-\frac{(s-s_{0}-\Delta s)^{2}}{2\sigma^{2}}}
$$
Here we observe two [[Gaussian function]]s where the center of the two, are at $s_{0}$ and $s_{0}-\Delta s$

We then apply a velocity to let the wave move
$$
f_{(vt)}(s,t) =A\cos(k(s-s_{0}-vt))e^{-\frac{(s-s_{0}-vt)^{2}}{2\sigma^{2}}} 
$$
**We observe some wave of an abritrary function**
if $\stackrel{*}{f}(x,t)$ is a function where, $f(x-vt)$ is true then it is a wave function.
If the sign of v is negative in the above we move in the positive direction, if the sign is positive we move in the negative direction.

By double differentiating such a function via substitution we get that:
$$
\begin{align}
\partial_{t}^{2}f(s)=v^{2}\partial _{x}^{2}f(s) \\
\text{where }s=x-vt
\end{align}
$$
We now wish to generalize this relationship, both in dimensions and any coordinate system:
$$
\partial_{t}^{2}f=v^{2}\nabla^{2}f
$$
Where $f(\vec{s})$ with $\vec{s}=\vec{x}-\vec{v}t$

The solution to this equation is linear and therefore if we have two solutions, $f_{i}\land f_{r}$ we have that all solutions are contained within the linear combination of the two solutions. From this follows that $\partial_{t}^{2}(A_{r}f_{r}+B_{i}f_{i})=v^{2}\nabla^{2}(A_{r}f_{r}+B_{i}f_{i})$, where if $B=i=\sqrt{ -1 }$ and $A \in \mathbb{R}$ we get the complex wave equation. 


### Cosine waves
$$
f(x,t)=A\cos(kx-\omega t)
$$
Where $k=\frac{2\pi}{\lambda}$ where $\lambda$ is the wave length and $k$ is the "bølgetal", $\omega=\frac{2\pi}{T}=2\pi \mathrm{f}$ where $T$ is the period, $\omega$ is the angular frequency, $\mathrm{f}$ is the regular frequency. 
$v=\frac{\omega}{k}=\lambda f\implies \omega=vk$

We define:
$$
\begin{align}
\stackrel{*}{f}(x,t)=A\cos(kx-\omega t) \\
f(x,t)=Ae^{i(kx-\omega t)}
\end{align}
$$
Where $\mathrm{Re}(f)=\stackrel{*}{f}$.

### Perturbation theory 
**0, we assume the following:**
1. $p=p_{0}$
2. $\rho=\rho_{0}$
3. $\vec{v}=\vec{v}_{0}$
**1, we assume the following:**
$p=p_{0}+p_{1}(\vec{r},t)$ where $\lvert p_{1} \rvert\ll p_{0}$
$\rho=\rho_{0}+\rho_{1}$ where $\lvert \rho_{1} \rvert \ll \rho_{0}$
$\vec{v}=\vec{0}+\vec{v}_{1}$
Here all terms with $_{0}$ subscript is a scalar not a field, and $_{1}$ is a field.
Inserting this in [[Navier stokes]] we get:
$$
\rho_{0}\partial_{t} \vec{v}_{1}+0-\vec{\nabla} p_{1}+\eta \nabla^{2}\vec{v}_{1}+\left( \zeta+\frac{1}{3}\eta \right)\vec{\nabla} (\vec{\nabla} \cdot \vec{v}_{1})
$$
the pressure changes og an acustic wave cause temporal fluctuations, however they are so fast we approximate the process as adiabatic, therefore the entropy is constant.
Using a taylor expansion upon an unknown function of pressure we get:
$$
\begin{align}
\rho_{0}\partial_{t} \vec{v}_{1}+0-\vec{\nabla} p_{1}+\eta \nabla^{2}\vec{v}_{1}+\left( \zeta+\frac{1}{3}\eta \right)\vec{\nabla} (\vec{\nabla} \cdot \vec{v}_{1}) = \\
\rho_{0}\partial_{t} \vec{v}_{1}+0-c_{0}^{2}\vec{\nabla} \rho_{0}+\eta \nabla^{2}\vec{v}_{1}+\left( \zeta+\frac{1}{3}\eta \right)\vec{\nabla} (\vec{\nabla} \cdot \vec{v}_{1}) 
\end{align}
$$
where $c_{0}$ is some unknown constant velocity.