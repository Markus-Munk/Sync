---
aliases:
 - Physical electric dipole moment
 - idealised electric dipole moment
---

### Definition
We broadly define the electric dipoles in two categories, [[Electric dipole moment|physical dipole]]s and [[Electric dipole moment|perfect dipole]]s.

[[Electric dipole moment|physical dipole]]s are two physical point charges of opposite signage and equal charge seperated by some distance.

A [[Electric dipole moment|perfect dipole]] or [[Electric dipole moment|idealised dipole]] is an approximation of a [[Electric dipole moment|physical dipole]] where we assume that:
$$d\to0 \hspace{1cm} q\to \infty$$
This means that we can treat the dipole as a point dipole.


### Formulae
#### Physical dipole
 For a [[Electric dipole|physical dipole]] where two particles $q_{+},q_{-}$, distance $d$ apart, where their midpoint, is in origo, we define:
$$
\vec{p}=q \vec{d}
$$
where $\vec{d}$ is the vector from one charge to the other.


#### For a sum of point charges
$$
\vec{p}=\sum_{i=1}^{n}\vec{r}_{i}q_{i}
$$
where $\vec{r}_{i}$ is the vector from origo to out point source.

#### Perfect dipole
we can't calculate the dipole moment as it is an approximation, that is valid for large distances to a [[Electric dipole|physical dipole]], but if given, the dipole moment, or if calculated for a physical one, and then approximated as a perfect dipole we can find the [[Electric field]] as:
$$
\vec{E}_{dip}= \frac{p}{4\pi\epsilon_{0}r^{3}}(2\cos (\theta) \hat{r}+\sin (\theta) \hat{\theta}) =\frac{1}{4\pi\epsilon_{0}r^{3}}(3(\vec{p}\cdot \hat{r})\hat{r}-\vec{p})
$$
For this we define that $\theta$ is the same angle as above, ignoring that $\vec{d}$ is now the zero vector.

#### Continuous charge distribution
For a continuous charge distribution we define:
$$
\begin{align}

\vec{p}=\int \vec{r}_{i}\rho(\vec{r}_{i})\mathrm{d}\tau_{i} \\
\vec{p}=\int \vec{r}_{i}\sigma(\vec{r}_{i})\mathrm{d}a \\
\vec{p}=\int \vec{r}_{i}\lambda(\vec{r}_{i})\mathrm{dl}
\end{align}
$$
