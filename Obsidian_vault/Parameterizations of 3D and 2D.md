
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
