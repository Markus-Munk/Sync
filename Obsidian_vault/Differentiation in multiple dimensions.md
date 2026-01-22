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
