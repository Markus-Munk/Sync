
## Taylor

|Function|Maclaurin Expansion (about $0$)|
|---|---|
|$\sin x$|$\sin x \approx x - \dfrac{x^3}{3!} + \ldots$|
|$\cos x$|$\cos x \approx 1 - \dfrac{x^2}{2!} + \ldots$|
|$e^x$|$e^x \approx 1 + x + \dfrac{x^2}{2!} + \dfrac{x^3}{3!} + \ldots$|
|$\ln(1+x)$|$\ln(1+x) \approx x - \dfrac{x^2}{2} + \dfrac{x^3}{3} + \ldots$|
|$\tan x$|$\tan x \approx x + \dfrac{x^3}{3} + \ldots$|
|$\dfrac{1}{1-x}$|$\dfrac{1}{1-x} \approx 1 + x + x^2 + x^3 + \ldots$|


|Function|Taylor Expansion (about $x_0$)|
|---|---|
|$\sin x$|$\sin x_0 + \cos x_0 (x - x_0) - \dfrac{\sin x_0}{2!}(x - x_0)^2$|
|$\cos x$|$\cos x_0 - \sin x_0 (x - x_0) - \dfrac{\cos x_0}{2!}(x - x_0)^2$|
|$e^x$|$e^{x_0} + e^{x_0}(x - x_0) + \dfrac{e^{x_0}}{2!}(x - x_0)^2$|
|$\ln(1+x)$|$\ln(1+x_0) + \dfrac{1}{1+x_0}(x - x_0) - \dfrac{1}{2(1+x_0)^2}(x - x_0)^2$|
|$(1+x)^n$|$(1+x_0)^n + n(1+x_0)^{,n-1}(x - x_0) + \dfrac{n(n-1)}{2!}(1+x_0)^{,n-2}(x - x_0)^2$|
|$\tan x$|$\tan x_0 + (1+\tan^2 x_0)(x - x_0) + \tan x_0(1+\tan^2 x_0)(x - x_0)^2$|
|$\dfrac{1}{1-x}$|$\dfrac{1}{1-x_0} + \dfrac{1}{(1-x_0)^2}(x - x_0) + \dfrac{1}{(1-x_0)^3}(x - x_0)^2$|


<div style="page-break-after: always;"></div>

## Integration
### techniques for integration
There are some basic rules for integration:

| **Before Integration**              | **After Integration**                              |
| ----------------------------------- | -------------------------------------------------- |
| $c$                                 | $c \cdot x$                                        |
| $x^n$                               | $\frac{x^{n+1}}{n+1}$, for $n \neq -1$             |
| $a^x$                               | $\frac{a^x}{\ln a} + C$                            |
| $e^x$                               | $e^x + C$                                          |
| $e^{ax}$                            | $\frac{e^{ax}}{a} + C$                             |
| $\frac{1}{x}$                       | $\ln \lvert x \rvert$                              |
| $\ln(x)$                            | $x\ln(x)-x+C$                                                   |
| $x^{\frac{1}{2}}$ or $\sqrt{x}$     | $\frac{2}{3} x^{\frac{3}{2}} + C$                  |
| $\sin x$                            | $-\cos x + C$                                      |
| $\cos x$                            | $\sin x + C$                                       |
| $\frac{1}{\sqrt{1-x^2}}$            | $\arcsin x + C$                                    |
| $\int \frac{1}{\sqrt{a - bx}}\, dx$ | $\frac{2}{b} \sqrt{a - bx} + C$                    |
| $\frac{1}{1+x^2}$                   | $\arctan x + C$                                    |
| $\sin(ax)$                          | $-\frac{\cos(ax)}{a} + C$                          |
| $\cos(ax)$                          | $\frac{\sin(ax)}{a} + C$                           |
| $\frac{1}{x^2 + a^2}$               | $\frac{1}{a} \arctan \left(\frac{x}{a}\right) + C$ |

### Definite integrals:
$$
\int_{a}^{b}f(x)\mathrm{d}x=-\int _{b}^{a}f(x)\mathrm{d}x
$$
![[Pasted image 20250424134639.png|300]]
### Handeling of product integrals
There are two main methods for handeling products, integration via substitution, and integration by parts (partial integration).

#### Integration by parts
$$
\begin{align}

\int f(x)g(x)\mathrm{d}x=F(x)g(x)-\int F(x)g'(x)\mathrm{d}x \\
\text{Which for bounded integration becomes:} \\
\int_{a}^{b}f(x)g(x)\mathrm{d}x=F(b)g(b)-F(a)g(a)-\int_{a}^{b}F(x)g'(x)\mathrm{d}x
\end{align}
$$


#### Substitution
Steps:
- Identify inner function
- identify new differential i.e. $\mathrm{d} u$
- substitute limits and function
- solve integral if the substitution allows for solvable integral
##### Eksempel
$$\int_{4}^{16}2x \cos (x^2) \mathrm{d}x$$   where $u= x^2$
$$\frac{du}{dx}=u' = 2x \leftrightarrow dx=\frac{du}{2x}$$ 
$$\int_{16}^{256} 2x\cos(u)\frac{du}{2x} \leftrightarrow \int_{16}^{256} \cos(u)du$$
$$ \left[\sin(u) \right]_{16}^{256}$$


<div style="page-break-after: always;"></div>

## Differentiation

|**Before Differentiation**|**After Differentiation**|
|---|---|
|$c$|$0$|
|$x^n$|$nx^{n-1}$|
|$c \cdot f(x)$|$c \cdot f'(x)$|
|$f(x) + g(x)$|$f'(x) + g'(x)$|
|$f(x) - g(x)$|$f'(x) - g'(x)$|
|$f(x)g(x)$|$f'(x)g(x) + f(x)g'(x)$|
|$\frac{f(x)}{g(x)}$|$\frac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}$|
|$f(g(x))$|$f'(g(x))\  g'(x)$|


| **Function**         | **Derivative**                            |
| -------------------- | ----------------------------------------- |
| $e^x$                | $e^x$                                     |
| $e^{ax}$             | $ae^{ax}$                                 |
| $\ln x$              | $\frac{1}{x}$                             |
| $\sin x$             | $\cos x$                                  |
| $\cos x$             | $-\sin x$                                 |
| $\tan x$             | $\sec^2 x$                                |
| $x \cdot e^x$        | $e^x + x \cdot e^x$                       |
| $\ln(x^2)$           | $\frac{2}{x}$                             |
| $\sin(x^2)$          | $2x \cdot \cos(x^2)$                      |
| $\frac{x^2}{\sin x}$ | $\frac{2x \sin x - x^2 \cos x}{\sin^2 x}$ |

### Trigonmetric functions

|Function|Definition (in terms of sin/cos)|Derivative|
|---|---|---|
|$\sin(x)$|$\sin(x)$|$\cos(x)$|
|$\cos(x)$|$\cos(x)$|$-\sin(x)$|
|$\tan(x)$|$\frac{\sin(x)}{\cos(x)}$|$\sec^2(x)$|
|$\cot(x)$|$\frac{\cos(x)}{\sin(x)}$|$-\csc^2(x)$|
|$\sec(x)$|$\frac{1}{\cos(x)}$|$\sec(x)\tan(x)$|
|$\csc(x)$|$\frac{1}{\sin(x)}$|$-\csc(x)\cot(x)$|
<div style="page-break-after: always;"></div>
## Spherical coordinates

|Spherical unit vector|Expression in Cartesian unit vectors|
|---|---|
|$\vec{e}_r$|$\sin\theta \cos\phi \vec{e}_x + \sin\theta \sin\phi \vec{e}_y + \cos\theta \vec{e}_z$|
|$\vec{e}_\theta$|$\cos\theta \cos\phi \vec{e}_x + \cos\theta \sin\phi \vec{e}_y - \sin\theta \vec{e}_z$|
|$\vec{e}_\phi$|$-\sin\phi \vec{e}_x + \cos\phi \vec{e}_y$|


|Cartesian unit vector|Expression in spherical unit vectors|
|---|---|
|$\vec{e}_x$|$\sin\theta \cos\phi \vec{e}_r + \cos\theta \cos\phi \vec{e}_\theta - \sin\phi \vec{e}_\phi$|
|$\vec{e}_y$|$\sin\theta \sin\phi \vec{e}_r + \cos\theta \sin\phi \vec{e}_\theta + \cos\phi \vec{e}_\phi$|
|$\vec{e}_z$|$\cos\theta \vec{e}_r - \sin\theta \vec{e}_\theta$|

### Cross products of unit vectors
|×|**$\hat{r}$**|**$\hat{\theta}$**|**$\hat{\phi}$**|
|---|---|---|---|
|**$\hat{r}$**|$0$|$\hat{\phi}$|$-\hat{\theta}$|
|**$\hat{\theta}$**|$-\hat{\phi}$|$0$|$\hat{r}$|
|**$\hat{\phi}$**|$\hat{\theta}$|$-\hat{r}$|$0$|
<div style="page-break-after: always;"></div>

## Trigonometric functions
### Cosine relations
For sides:
![[Pasted image 20250919094710.png]]
for angles:
![[Pasted image 20250919094721.png]]
$$
\cos(-x)=\cos(x)
$$
### Sine relations

$$
\begin{align}
\frac{\sin A}{a} = \frac{\sin B}{b} = \frac{\sin C}{c} \\ \\
\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C} \\ \\
\end{align}
$$
**Sign relations**
$$
\sin(-x)=-\sin(x)
$$
### Double angle Identities
See [[Double angle identities]] for more info
$$
\begin{align}
\sin(2\alpha)&=2\sin\alpha \cos\alpha  \\
&=\frac{2\tan\alpha}{1+\tan ^{2}\alpha} \\ \\

\cos(2\alpha)&=\cos ^{2}\alpha-\sin ^{2}\alpha \\
&=2\cos ^{2}\alpha-1 \\
&=1-2\sin ^{2}\alpha \\
&=\frac{1-\tan ^{2}\alpha}{1+\tan ^{2}\alpha} \\ \\

\tan(2\alpha)&=\frac{2\tan\alpha}{1-\tan ^{2}\alpha}
\end{align}
$$
### Summation
$$
\sin\alpha+\sin \beta=2\sin\left( \frac{\alpha+\beta}{2} \right)\cdot \cos\left( \frac{\alpha-\beta}{2} \right)
$$

### Idiot formlen
$$
\cos ^{2}(a)+\sin ^{2}(a)=1
$$
<div style="page-break-after: always;"></div>

## Maxwell equations


| **Law**                                    | **Differential Form**                                                                                       | **Integral Form**                                                                                                                                   |
|:------------------------------------------ |:----------------------------------------------------------------------------------------------------------- |:--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Gauss’s Law (Electricity)**              | $\nabla \cdot \mathbf{E} = \dfrac{\rho}{\varepsilon_0}$                                                     | $\displaystyle \oint_S \mathbf{E} \cdot d\mathbf{A} = \dfrac{Q_{\text{enc}}}{\varepsilon_0}$                                                        |
| **Gauss’s Law (Magnetism)**                | $\nabla \cdot \mathbf{B} = 0$                                                                               | $\displaystyle \oint_S \mathbf{B} \cdot d\mathbf{A} = 0$                                                                                            |
| **Faraday’s Law of Induction**             | $\nabla \times \mathbf{E} = -\dfrac{\partial \mathbf{B}}{\partial t}$                                       | $\displaystyle \oint_C \mathbf{E} \cdot d\mathbf{l} = -\dfrac{d}{dt} \int_S \mathbf{B} \cdot d\mathbf{A}$                                           |
| **Ampère–Maxwell Law**                     | $\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0 \varepsilon_0 \dfrac{\partial \mathbf{E}}{\partial t}$ | $\displaystyle \oint_C \mathbf{B} \cdot d\mathbf{l} = \mu_0 I_{\text{enc}} + \mu_0 \varepsilon_0 \dfrac{d}{dt} \int_S \mathbf{E} \cdot d\mathbf{A}$ |
|  In materials                                          |                                                                                                             |                                                                                                                                                     |
| **Gauss’s Law (Electric Displacement)**    | $\nabla \cdot \mathbf{D} = \rho_{\text{free}}$                                                              | $\displaystyle \oint_S \mathbf{D} \cdot d\mathbf{A} = Q_{\text{free, enc}}$                                                                         |
| **Gauss’s Law (Magnetism)**                | $\nabla \cdot \mathbf{B} = 0$                                                                               | $\displaystyle \oint_S \mathbf{B} \cdot d\mathbf{A} = 0$                                                                                            |
| **Faraday’s Law of Induction**             | $\nabla \times \mathbf{E} = -\dfrac{\partial \mathbf{B}}{\partial t}$                                       | $\displaystyle \oint_C \mathbf{E} \cdot d\mathbf{l} = -\dfrac{d}{dt} \int_S \mathbf{B} \cdot d\mathbf{A}$                                           |
| **Ampère–Maxwell Law (with $\mathbf{H}$)** | $\nabla \times \mathbf{H} = \mathbf{J}_{\text{free}} + \dfrac{\partial \mathbf{D}}{\partial t}$             | $\displaystyle \oint_C \mathbf{H} \cdot d\mathbf{l} = I_{\text{free, enc}} + \dfrac{d}{dt} \int_S \mathbf{D} \cdot d\mathbf{A}$                     |

Where the auxiliary fields are defined as follows:
$$
\begin{align}
\mathbf{D}&\equiv\epsilon_{0}\mathbf{E}+\mathbf{P} \\
\mathbf{H}&\equiv \frac{1}{\mu_{0}}\mathbf{B}-\mathbf{M}
\end{align}
$$
#### Linear materials
For linear materials we define:
$$
\begin{align}
\mathbf{P}=\epsilon_{0}\chi_{e}\mathbf{E} \\
\mathbf{M}=\chi_{m}\mathbf{H}
\end{align}
$$
This changes nothing of the equations themselves, it meerely simplifies the definitions of the auxiliary fields to:
$$
\begin{align}
\mathbf{D}&=\epsilon \mathbf{E} \\
\mathbf{H}&= \frac{1}{\mu}\mathbf{B}
\end{align}
$$
where $\boxed{\epsilon=\epsilon_{0}(1+\chi_{e})}$ and $\boxed{\mu=\mu_{0}(1+\chi_{m})}$

### Boundary conditions
For a boundary between two different media, or  a surface that carries the charge density $\sigma$ the fields stated above will be **discontinuous**. This is described by:
$$
\begin{align}
D_{1}^{\perp}-D_{2}^{\perp}&=\sigma_{f} \\
B_{1}^{\perp}-B_{2}^{\perp}&=0 \\
\mathbf{E}_{1}^{||}-\mathbf{E}^{||}_{2}&=\mathbf{0} \\
\mathbf{H}_{1}^{||}-\mathbf{H}_{2}^{||}&=\mathbf{K}_{f}\times \mathbf{\hat{n}} \\
\end{align}
$$
For **linear materials** these simplify (with the given definitions above) to:
$$
\begin{align}
\epsilon_{1}E_{1}^{\perp}-\epsilon_{2}E_{2}^{\perp}=&\sigma_{f} \\
B_{1}^{\perp}-B_{2}^{\perp}=&0 \\
\mathbf{E}_{1}^{||}-\mathbf{E}_{2}^{||}=&\mathbf{0} \\
\mu_{1}^{-1}\mathbf{B}_{1}^{||}-\mu_{2}^{-1}\mathbf{B}_{2}^{||}=&\mathbf{K}_{f}\times \mathbf{\hat{n}}
\end{align}
$$
<div style="page-break-after: always;"></div>

## Spheres
### Volume
$$ V = \frac{4}{3} \pi r^3 $$
### Surface area
$$ A = 4 \pi r^2 $$
## Cylinder
### Volume
$$ V = \pi r^2 h $$
### Surface area
$$ A = 2\pi r h + 2\pi r^2 $$

