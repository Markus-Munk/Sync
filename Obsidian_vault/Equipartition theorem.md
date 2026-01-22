### Setup

### Uses
Energy of a system can often be described as a sum of some quadratic equations on the form:
$$
E = \alpha x^{2}
$$
Ex: 
$E_{kin}=\frac{1}{2}mv^{2}$
$E_{rot}=\frac{l_{1}^{2}}{2I}+\frac{l_{2}^2}{2I}+\dots$ where we sum to the amount of rotation axis and L is the angular momentum of the axis,
NOT SURE SE CHP. 19$E_{vib}=\frac{1}{2}k(\lvert 1-\bar{r}_{1}-\bar{r}_{2} \rvert-l_{0})^{2} + \frac{(\dot{\bar{r}_{1}} -\dot{\bar{r}}_{2})}{2} \frac{m_{1}m_{2}}{m_{1}+m_{2}}$

### Formulaic representation
The theory using [[Boltzmann distrobution]] allows us to derive certain sizes:
**Average energy:**
$$
\langle E \rangle =f\frac{k_{B}T}{2}
$$
where f is the degrees of freedom (amount of rotational, and translational axis)
**Energy**
$$
U = N\langle E \rangle =f\cdot\frac{Nk_{B}T}{2}
$$
**Heatcapacity**
$$
C_{V}=\frac{f}{2}R
$$
$$
C_{p}=R+C_{v}=R\left( 1+\frac{f}{2} \right)
$$
Where R is the [[ideal gas constant]] and f is the degrees of freedom.

#### Derivation
We take the [[Boltzmann distrobution]]s for any given quadratic energy, for both a continuous and discrete encounter. 
$$
\begin{align}
p(x_{i})=\frac{e^{-\alpha x_{i}^{2}\beta}}{Z} \\
\tilde{p}(x) = \frac{e^{-\alpha x_{i}^{2}\beta}}{\int_{-\infty}^{\infty} e^{-\alpha x^{2}\beta}}\mathrm{d}x 
\end{align}
$$
The average energies then become:
$$
\begin{align}

\langle E_{discrete} \rangle = \sum_{i}E_{i}p(E_{i})=\sum_{i}\alpha x_{i}^{2}\frac{e^{-\alpha x_{i}^{2}\beta}}{Z} \\
\langle E_{cont} \rangle =\int E(x)\tilde{p}(x)dx =\frac{\int_{-\infty}^{\infty}\alpha x^{2} e^{-\alpha x_{i}^{2}\beta}}{\int_{-\infty}^{\infty} e^{-\alpha x^{2}\beta}}\mathrm{d}x 
\end{align}
$$
Where we approximate:
$$
\langle E_{disc} \rangle \approx \langle E_{cont} \rangle
$$

The integrals for continous energy is solved as follows:
$$
\begin{align}
s=\sqrt{ \alpha \beta }x \\
\mathrm{d}s=\sqrt{ \alpha \beta }x \mathrm{d}x \\
\frac{\mathrm{d}s}{\sqrt{ \alpha \beta }x }=\mathrm{d}x
\end{align}
$$
$$
\begin{align}
I_{1}=\int_{-\infty}^{\infty} e^{-\alpha x^{2}\beta} = \frac{1}{\sqrt{ \alpha \beta }}\int_{-\infty}^{\infty}e^{-s ^{2}}
\mathrm{d}s =\frac{\sqrt{ \pi }}{\sqrt{ \alpha \beta }}\\
 \\ 
I_{2}= \frac{1}{\sqrt{ \alpha \beta }} \frac{1}{\beta}\int s ^{2}e^{-s ^{2}}\mathrm{d}s =\frac{1}{\sqrt{ \alpha \beta }} \frac{1}{\beta} \frac{\sqrt{ \pi }}{2} \\
 \\
\langle E_{disc} \rangle =\langle E_{cont} \rangle =\frac{I_{2}}{I_{1}}= \frac{\frac{1}{\sqrt{ \alpha \beta }} \frac{1}{\beta} \frac{\sqrt{ \pi }}{2}}{\frac{\sqrt{ \pi }}{\sqrt{ \alpha \beta }}} =\frac{1}{2\beta}=\frac{k_{b}T}{2}
\end{align}
$$
we therefore get:
$$
\langle E \rangle =\frac{k_{B}T}{2}
$$
which for a generalized system becomes:
$$
\langle E \rangle =f\frac{k_{B}T}{2}
$$
where f is the degrees of freedom (amount of rotation, and translational axis)