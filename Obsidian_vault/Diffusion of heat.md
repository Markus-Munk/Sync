---
alias: Fourier's law,
---

### Definition
Using the [[Continuum model of diffusion]] we can describe the transfer of heat. This gives us [[Diffusion of heat|Fourier's law]]. 

### Formulae
$$
\text{Fouriers law: }\vec{J}_{u}=-\kappa_{th} \nabla T
$$
Where $\kappa_{th}$ is a material constant much like the [[Diffusivity]] but for heat, $\vec{J}_{u}$ is the heat flux, and $\nabla T$ is the gradient of the scalar temperature field. 

If we define $D_{th}=\frac{\kappa_{th}}{\rho c_{P}}$ we get the [[Equation of diffusion]] for the heat:
$$
\partial_{t}T(\vec{r},t)=D_{th}\nabla^{2}T(\vec{r},t)
$$
If we have a heat source the equation then becomes:
$$
\partial_{t}T(\vec{r},t)=D_{th}\nabla^{2}T(\vec{r},t)+D_{th} \frac{q(\vec{r},t)}{\kappa_{th}}
$$

