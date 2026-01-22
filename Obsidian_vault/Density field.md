---
aliases:
  - mass field
  - conservation of mass
---

### Definition
A model of the density in a given area, relying upon the [[Continuum hypothesis]] to make it continuous. This equation also gives us the conservation of mass. The method for derivation follows that of the other [[Governing equations of continuum physics]]

### Formula
$$
\partial_{t}\rho(\vec{r},t)=-\nabla \cdot(\rho \vec{v}(\vec{r},t))
$$
### Derivation
We observe the chosen area $\Omega$ and wish to describe the mass field, which must have:
$$
\partial_{t}M_{\Omega} = \int\partial_{t} \rho(r,t)\mathrm{d\tau}
$$

We observe a small area within $\Omega$ known as $\Delta \Omega$ with volume $\Delta \tau$
$$
\frac{\text{mass}}{Volume}=\frac{\sum_{i \in \Delta \Omega}m_{i}}{\Delta \tau_{\Omega}} 
$$
We then use the [[Continuum hypothesis]] to go from the small area $\Delta \Omega$ to an infinitesimal volume $\mathrm{d}\tau$ which will allow us to describe density as a [[Classic field theory|Classical field]]. 

*([[Diffusion]] can't be used to describe the change in the amount of mass/particles, as diffusion only describes the solvant, and not the solute)*

We therefore observe [[Advection]], and therefore the velocity field. For this we observe the velocity of the [[Center of Mass]] for the small area $\Delta \Omega$:
$$
\vec{v}(\vec{r},t) = \frac{\sum_{i\in \Delta \Omega}m_{i}v_{i}}{\sum_{i \in \Omega}m_i} = \frac{\vec{P_{\Delta\Omega}}}{M_{\Delta\Omega}}
$$
We then let the volume of $\Delta \Omega$ approach zero.

We now look at the cause for a change in mass which can only be [[Advection]].
$$
J_\rho^{\text{adv}}= \rho \vec{v}
$$
We know due to the conservation of mass that the change must be caused by flux, and so:
$$
\partial_{t}M_{\Omega}=\oint_{\partial \Omega}\vec{J}(r,t)\cdot(- \vec{n})\mathrm{d}a = -\oint_{\partial \Omega}\rho \vec{v}\cdot \vec{n}\mathrm{d}a \stackrel{Gauss}{=}-\int_{\Omega}\nabla \cdot \rho \vec{v}\mathrm{d}\tau
$$
We now have that:
$$
\begin{align}
\partial_{t}M_{\Omega}=-\int_{\Omega}\nabla \cdot \rho \vec{v}\mathrm{d}\tau \\
\partial_{t}M_{\Omega}=\int_\Omega \partial_{t}\rho(r,t)\mathrm{d}\tau  \\
\int_\Omega \partial_{t}\rho(r,t)\mathrm{d}\tau=-\int_{\Omega}\nabla \cdot \rho \vec{v}\mathrm{d}\tau 
\end{align}
$$
As $\Omega$ is any chosen area, the above equation actually contains an infinite amount of equations. This means they all hold if and only if:
$$
\partial_{t}\rho(\vec{r},t)=-\nabla \cdot(\rho \vec{v}(\vec{r},t))
$$

