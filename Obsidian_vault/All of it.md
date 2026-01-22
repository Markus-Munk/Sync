
# Differentiation
|**Before Differentiation**|**After Differentiation**|
|---|---|
|$c$|$0$|
|$x^n$|$nx^{n-1}$|
|$c \cdot f(x)$|$c \cdot f'(x)$|
|$f(x) + g(x)$|$f'(x) + g'(x)$|
|$f(x) - g(x)$|$f'(x) - g'(x)$|
|$f(x)g(x)$|$f'(x)g(x) + f(x)g'(x)$|
|$\frac{f(x)}{g(x)}$|$\frac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}$|
|$f(g(x))$|$f'(g(x)) \cdot g'(x)$|


|**Function**|**Derivative**|
|---|---|
|$e^x$|$e^x$|
|$\ln x$|$\frac{1}{x}$|
|$\sin x$|$\cos x$|
|$\cos x$|$-\sin x$|
|$\tan x$|$\sec^2 x$|
|$x \cdot e^x$|$e^x + x \cdot e^x$|
|$\ln(x^2)$|$\frac{2}{x}$|
|$\sin(x^2)$|$2x \cdot \cos(x^2)$|
|$\frac{x^2}{\sin x}$|$\frac{2x \sin x - x^2 \cos x}{\sin^2 x}$|

<div style="page-break-after: always; visibility: hidden"> \pagebreak </div>

# Differentiation in multiple dimensions

### Scalar functions
**$\underline{Gradient}$**
Given a [[scalar function]] the gradient defines the different partial derivatives into a vector. 
$$
\nabla f(\mathbf{x})=\begin{pmatrix}
\partial_{x_{1}}f(\mathbf{x}) \\
\dots \\ 
\dots\\
\partial_{x_{n}}f(\mathbf{x})
\end{pmatrix}
$$

**$\underline{Hessian}$**
For a [[scalar function]] the hessian using the [[gradient]] is defined as:
$$
\mathbf{H}_{f}=\begin{bmatrix}
\partial _{x_{1}}\nabla f(\mathbf{x})^T \\
\dots \\
\partial_{x_{n}}\nabla f(\mathbf{x})^T
\end{bmatrix} = \begin{bmatrix}
\partial_{x_{1}} \partial_{x_{1}}f(\mathbf{x})  & \dots & \partial_{x_{1}}\partial_{x_{n}}f(\mathbf{x}) \\
\dots  &  &\dots \\
 \partial_{x_{n}}\partial_{x_{1}}f(\mathbf{x})& \dots & \partial_{x_{n}}\partial_{x_{n}}f(\mathbf{x})
\end{bmatrix}
$$

### Vector functions
**$\underline{Jacobian}$**
Given a vector function, the jabocobian is the matrix containing all partial derivatives for each coordinate function in every row:
$$
\mathrm{J}_{f}=\begin{bmatrix}
\nabla f_{1}^T \\
\dots \\
\nabla f_{n}^T
\end{bmatrix} =
\begin{bmatrix}
 \frac{\partial f_{1}}{\partial x_{1}}  & \dots & \partial \frac{f_{1}}{\partial x_{2}} \\
\dots & \ddots  & \dots \\
 \frac{\partial f_{n}}{\partial x_{1}} & \dots &  \frac{\partial f_{n}}{\partial x_{n}}
\end{bmatrix}
$$


<div style="page-break-after: always; visibility: hidden"> \pagebreak </div>


# integration

A mathematical method used to derive anti-derivatives and "areas/volumes" "under" functions in $\mathbb{R}^n$. The usage sometimes results in [[Multiple integrals]]

### techniques for integration
There are some basic rules for integration:

|**Before Integration**|**After Integration**|
|---|---|
|$c$|$c \cdot x$|
|$x^n$|$\frac{x^{n+1}}{n+1}$, for $n \neq -1$|
|$a^x$|$\frac{a^x}{\ln a} + C$|
|$e^x$|$e^x + C$|
|$e^{ax}$|$\frac{e^{ax}}{a} + C$|
|$\frac{1}{x}$|$\ln \lvert x \rvert$|
|$x^{\frac{1}{2}}$ or $\sqrt{x}$|$\frac{2}{3} x^{\frac{3}{2}} + C$|
|$\sin x$|$-\cos x + C$|
|$\cos x$|$\sin x + C$|
|$\frac{1}{\sqrt{1-x^2}}$|$\arcsin x + C$|
|$\frac{1}{1+x^2}$|$\arctan x + C$|
|$\sin(ax)$|$-\frac{\cos(ax)}{a} + C$|
|$\cos(ax)$|$\frac{\sin(ax)}{a} + C$|
|$\frac{1}{x^2 + a^2}$|$\frac{1}{a} \arctan \left(\frac{x}{a}\right) + C$|

![[Pasted image 20250424134639.png|300]]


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


<div style="page-break-after: always; visibility: hidden"> \pagebreak </div>

# Paramereterization
### Polar Coordinates (2D)
**Explanation:**  
Used to convert 2D Cartesian coordinates to radius and angle.

**Parameterization Function:**
$$
\mathbf{s}(r, \theta) =
\begin{bmatrix}
x \\
y
\end{bmatrix}
=
\begin{bmatrix}
r \cos\theta \\
r \sin\theta
\end{bmatrix}
$$

**Domain:**  
$r \ge 0$, $\theta \in [0, 2\pi[$

**Jacobian Matrix:**

$$
J =
\frac{\partial (x, y)}{\partial (r, \theta)} =
\begin{bmatrix}
\cos\theta & -r\sin\theta \\
\sin\theta & r\cos\theta
\end{bmatrix}
$$

**Absolute Value of the Determinant:**

$$
\left| \det(J) \right| = r
$$

---

### Cylindrical Coordinates (3D)

**Explanation:**  
Extends polar coordinates into 3D by adding vertical height $z$.

**Parameterization Function:**

$$
\mathbf{s}(r, \theta, z) =
\begin{bmatrix}
x \\
y \\
z
\end{bmatrix}
=
\begin{bmatrix}
r \cos\theta \\
r \sin\theta \\
z
\end{bmatrix}
$$

**Domain:**  
$r \ge 0$, $\theta \in [0, 2\pi[$, $z \in \mathbb{R}$

**Jacobian Matrix:**

$$
J =
\frac{\partial (x, y, z)}{\partial (r, \theta, z)} =
\begin{bmatrix}
\cos\theta & -r\sin\theta & 0 \\
\sin\theta & r\cos\theta & 0 \\
0 & 0 & 1
\end{bmatrix}
$$

**Absolute Value of the Determinant:**

$$
\left| \det(J) \right| = r
$$

---

<div style="page-break-after: always; visibility: hidden"> \pagebreak </div>


### Spherical Coordinates (3D)

**Explanation:**  
Describes 3D points using radius $\rho$, inclination $\phi$, and azimuth $\theta$.

**Parameterization Function:**

$$
\mathbf{s}(\rho, \theta, \phi) =
\begin{bmatrix}
x \\
y \\
z
\end{bmatrix}
=
\begin{bmatrix}
\rho \sin\phi \cos\theta \\
\rho \sin\phi \sin\theta \\
\rho \cos\phi
\end{bmatrix}
$$

**Domain:**  
$\rho \ge 0$, $\theta \in [0, 2\pi[$, $\phi \in [0, \pi]$

**Absolute Value of the Determinant:**

$$
\left| \det(J) \right| = \rho^2 \sin\phi
$$

<div style="page-break-after: always; visibility: hidden"> \pagebreak </div>

# cross product

The cross produt is only defined in 3D (and 7D in advanced math)
### Method
![[Pasted image 20250511162329.png|400]]

### Magnitude method
Magnitude is:
$$
\lvert \vec{a} \times \vec{b} \rvert= \lvert \vec{a} \rvert \cdot \lvert \vec{b} \rvert \cos \theta
$$
Direction is then:
![[eng130C2_26-e1593706081742.jpg|600]]