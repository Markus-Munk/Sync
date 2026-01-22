### Formula
$$
\partial_{t}C=D\nabla^{2}C
$$
This requires [[Diffusivity]] $D$ to be constant across the spatial dimension within $\nabla$. 
For non-constant [[Diffusivity]] we have:
$$
\partial_{t}c(\vec{r},t)=\nabla\cdot[D(\vec{r},t)\nabla c(\vec{r},t)]
$$

### Solutions to the equation for constant D

**1D:**
For the diffusion of a point source, we have:
$$
c(x,t) = N_{0}P\left( \frac{x^{2}}{2Dt} \right)=\frac{N_{0}}{\sqrt{ 4\pi Dt }}e^{\frac{-x^{2}}{4Dt}}
$$
Where $P$ is the [[normal distribution]]. 
This can be generalized to 2-D and 3-D as, the randomness which induces the diffusion, makes the different dimensions independent of each other, which gives us the following equations.
The [[Diffusivity]] changes with dimensions: 
$$

$$
**2D:**
$$
c(x,y,t)=N_{0}P\left( \frac{x^{2}}{2Dt} \right)P\left( \frac{y^{2}}{2Dt} \right) = \frac{N_{0}}{4\pi Dt}e^{-\frac{x^{2}+y^{2}}{4Dt}}
$$
**3D:**
$$
c(x,y,z,t)=N_{0}P\left( \frac{x^{2}}{2Dt} \right)P\left( \frac{y^{2}}{2Dt} \right)P\left( \frac{z^{2}}{2Dt} \right) = \frac{N_{0}}{(4Dt)^{3/2}}e^{- \frac{x^{2}+y^{2}+z^{2}}{4Dt}}
$$




### Derivation
We start with a [[Matter particle]] $\Omega$. We observe the flux:
$$
\oint_{\delta \Omega}\vec{J}\cdot(- \vec{n})\mathrm{d}a = \int_{\Omega}\partial_{t}C(r)\mathrm{d}\tau
$$
We know from the [[Divergence theorem]] that
$$
\oint_{\delta \Omega}\vec{J}\cdot(- \vec{n})\mathrm{d}a =-\int_{\Omega}\nabla \cdot \vec{J}_{c}\mathrm{d}\tau 
$$
which gives us:
$$
 \int_{\Omega}\partial_{t}C(r)\mathrm{d}\tau =-\int_{\Omega}\nabla \cdot \vec{J}_{c}\mathrm{d}\tau 
$$
We have from [[Fick's law]] that:
$$
\vec{J}(r)=-D\nabla C(r)
$$
which then gives us:
$$
 \int_{\Omega}\partial_{t}C(r)\mathrm{d}\tau =-\int_{\Omega}D\nabla^{2}C(r)
$$
As this equation holds for any $\Omega$ we get that the integrands must be equal to one another. Therefore:
$$
\partial_{t}C(r)=-D\nabla C(r)
$$
Which we recongnize as the equation of diffusion.



