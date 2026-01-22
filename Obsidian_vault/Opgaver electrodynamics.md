## 2.3
$$
\vec{B}(x)=Gx \hat{z}
$$
Hvilket felter $\vec{A}$ opfylder $B=\nabla \times \vec{A}$

a)
$$
\begin{align}

\nabla \times \vec{A}=\nabla \times \frac{1}{2}Gx^{2} \hat{y} \\
=Gx\hat{z}
\end{align}
$$
Therefore it is true

b)
$$
\begin{align}
\text{z komposant }G( 2x -x)\hat{z} = Gx\hat{z} \\
\text{x: }G(y-y) = 0 \\
\text{y: } G(0-0)=0
\end{align}
$$
Therefore it is true

c)
$$
\begin{align}
\text{z: }\frac{3}{2}Gs^{2}\cos \phi  -0\neq \vec{B}_{z}
\end{align}
$$

d)
$$
\begin{align}
\text{z: } \frac{1}{s}(\partial_{s} \left( Gs^{3} \frac{2}{3}\cos \phi \right)-(Gs^{2}\cos \phi) )=2Gs^{2}\cos \phi-(Gs^{2}\cos \phi)=Gs\cos \phi=Gx \\
\text{phi: }0 \\
\text{s: } 0
\end{align}
$$
Therefore it is true

## 2.4
a)
$$
\begin{align}

\oint \vec{E}\cdot \mathrm{d}\vec{a}=\frac{Q_{encl}}{\epsilon_{0}} \\

\end{align}
$$
As the structure of the particle has rotational symmetry for both types of rotation, the field constructed must therefore follow the same structure. Therefore the field will only have a radial component. This means:
$$
\vec{E}(\vec{r})\cdot \mathrm{d}\vec{a}=E_{radial}(\vec{r})\cdot \mathrm{d}\vec{a}=\lvert E_{radial} \rvert \lvert \mathrm{d}a \rvert 
$$
Therefore
$$
\oint \vec{E}\cdot \vec{n} \mathrm{d}a=\oint E_{rad}\mathrm{d}a=E_{rad}\oint \mathrm{d}a=E_{rad}4\pi r^{2}
$$

we have:
$$
\frac{Q_{encl}}{\epsilon_{0}}=\rho\frac{ 4}{3\epsilon_{0}}\pi r^{3}
$$
Therefore:
$$
E_{rad}=\frac{\rho}{3\epsilon_{0}}r
$$
b)
We use the same methodology:
$$
\frac{Q_{encl}}{\epsilon_{0}}=\frac{1}{\epsilon_{0}} \frac{4}{3}\pi R^{3} \rho
$$

$$
\oint \vec{E}\cdot \vec{n} \mathrm{d}a=E_{rad}4\pi r^{2}
$$
$$
E_{rad}=\frac{1}{3\epsilon_{0}} \frac{R^{3}}{r^{2}}\rho
$$
## 2.5

We construct a gaussian surface as a cylinder sorrounding the wire, with radius s.
We can deduct rotational and translational symmetry for the field, and therefore:
$$
\vec{E}(\vec{r})=E_{rad}\hat{r}
$$
We use the [[Divergence of the electric field|Gauss's law]]:
$$
\oint \vec{E} \cdot \vec{n} \mathrm{d}a = 2\pi slE_{r}
$$

