### Recap last time
Observe [[Navier stokes]], we defined $\eta,\zeta$ as $0$. We then used [[perturbation theory]] to further simplify the equation using:
$p=p_{0}+p_{1}(\vec{r},t)$ where $\lvert p_{1} \rvert\ll p_{0}$
$\rho=\rho_{0}+\rho_{1}$ where $\lvert \rho_{1} \rvert \ll \rho_{0}$
$\vec{v}=\vec{0}+\vec{v}_{1}$
which gave us:
$$
\begin{align}
\partial_{t}\rho=-\nabla \cdot(\rho \vec{v})\implies \partial_{t}=-\rho_{0} \nabla \cdot \vec{v}_{1} \\
\rho \partial_{t}\vec{v}=-\nabla p +\eta \nabla^{2}\vec{v}+\left( \zeta+\frac{1}{3}\eta \right)\nabla(\nabla \cdot \vec{v})
\end{align}
$$
We then used that $P(\rho,s)$, along with the fact that the process of an aduio wave is an adiabatic process, we get that $p(\rho,s_{0})\approx p_{0}+c_{0}^{2}\rho_{1}$, meaning we can reduce further.
This finally gave us that:
$$
\rho \partial_{t}\vec{v}=-c_{0}^{2}\nabla \rho_{1} +\eta \nabla^{2}\vec{v}+\left( \zeta+\frac{1}{3}\eta \right)\nabla(\nabla \cdot \vec{v})
$$
where the viscous terms were zero. We now wish to describe non zero viscosity. 



$$
\nabla^{2}\rho_{1}=-k^{2}\rho_{1}
$$
where $k=\frac{\omega^{2}}{c_{0}^{2}}\left( 1+i \frac{\Gamma}{2} \right)$ where $\Gamma=\frac{\left( \zeta+\frac{4}{3}\eta \right)\omega}{\rho_{0}c_{0}^{2}}$

The solution for such an eqation is:
$$
\rho(x,t)=Ae^{i(k_{0}x-\omega t)}e^{-\frac{\Gamma}{2}k_{0}x}
$$
Where $\mathrm{Re}(\rho)$ is
$$
\rho=A\cos(k_{0}x-\omega t)e^{-\frac{\Gamma}{2}k_{0}x}
$$
with $k_{0}=\frac{\omega}{c_{0}}$