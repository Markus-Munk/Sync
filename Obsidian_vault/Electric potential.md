### Definition
A scalar quantity derived from the [[Electric field]], which describes how much energy per charge, is exerted when moving a charge from the point $\mathcal{O}$ to the arbitrary point $\vec{r}$
### Formula
#### General formula
$$
V(\vec{r}) \equiv -\int_{\mathcal{O}}^{\vec{r}}\vec{E}\cdot \vec{n}\mathrm{d}l
$$
where $\mathcal{O}$ is some fixed reference point (often $\infty$), $\vec{r}$ is the vector from $\mathcal{O}$ to any given point in space, and $\vec{E}$ is the [[Electric field]], where $V(\vec{r})$ is the scalar Electric potential field.
Alternate form(s):
$$
\int_{a}^{b}\vec{E}\cdot \vec{n} \mathrm{d}l=V(b)-V(a)
$$
$$
\vec{E}=-\nabla V
$$

#### For distributions
For any continuous distribution we get:
$$
V(\vec{r})=\frac{1}{4\pi\epsilon_{0}}\int \frac{1}{r_{i_{0}}}\mathrm{d}q
$$
So for specific shapes we get:
$$
\begin{align}
V(\vec{r})=\frac{1}{4\pi\epsilon_{0}}\int \frac{\rho(\vec{r}_{i})}{r_{io}}\mathrm{d}\tau \hspace{1cm}\text{(3D)}\\
V(\vec{r})= \frac{1}{4\pi\epsilon_{0}}\int \frac{\sigma(\vec{r}_{i})}{r_{oi}}\mathrm{d}a \hspace{1cm}\text{(2D)}\\
V(\vec{r})=\frac{1}{4\pi\epsilon_{0}}\int \frac{\lambda(\vec{r}_{i})}{r_{oi}}\mathrm{d}l\hspace{1cm}\text{(1D)}
\end{align}
$$



### Work from potential fields
Note as we are working with only static forces, the below situation(s) is a quasi static environment. 
When moving a particle through an electric field (and therefore an electric potential)from $a$ to $b$ we observe the following:
$$
W=\int_{a}^{b}\vec{F}\cdot \mathrm{d}l=-Q \int_{a}^{b} \vec{E}\cdot \mathrm{d}l=-Q[V(b)-V(a)]
$$
**For N point charges:**

$$
W_{tot}=\frac{1}{2}\sum_{J=1}^{N}\sum_{i=i}^{N} \frac{1}{4\pi\epsilon_{0}} \frac{q_{i}q_{j}}{r_{ji}} \hspace{0.5cm}\text{ where }j \neq i
$$
**Using a continuous charge distribution**
Note here we apply both quasi static, and the [[Continuum hypothesis]].
$$
\begin{align}
W_{tot}=\frac{1}{2}\int_{\Omega}\rho V\mathrm{d}\tau \\
W_{tot}=\frac{\epsilon_{0}}{2}\oint_{\partial \Omega}(\vec{E}V)\cdot \vec{n}\mathrm{d}a+\int_{\Omega} \frac{\epsilon_{0}}{2}E^{2}\mathrm{d}\tau \\ \\
\text{In the extreme case of }\Omega: \\ \\
W_{tot}=\int_{\text{entire space}} \frac{\epsilon_{0}}{2}E^{2}\mathrm{d}\tau
\end{align}
$$
### List of known potentials

| type        | potential                                           | notes                                            |
| ----------- | --------------------------------------------------- | ------------------------------------------------ |
| Point sorce | $V(\vec{r})=\frac{1}{4\pi\epsilon_{0}} \frac{q}{r}$ | where $r$ is the distance to the point $\vec{r}$ |
| Di-pole     | $V(\vec{r})=\frac{1}{4\pi\epsilon_{0}} \frac{\vec{p}\cdot \hat{r}_{oi}}{r_{oi}^{2}}$                                                    |                                                  |
