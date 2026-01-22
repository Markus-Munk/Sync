---
aliases: Taylor approksimation
---
```table-of-contents
```
## Definition
A method which calculates a function value in a given point, using a starting point and differentiation.

## Derivations

### For scalar functions
#### $\mathbb{R} \to \mathbb{R}$:
$$
\begin{align}
P_{K}(x)=&\sum_{k=0}^{K} \frac{f^{(k)}(x_{0})}{k!}(x-x_{0})^{k} \\
\end{align}
$$
Alternative notation ($\Delta$ notation):
$$
P_{K}(x_{0}+\Delta x)=\sum_{k=0}^{K} \frac{f^{(k)}(x_{0})}{k!}(\Delta x)^{k}
$$
#### $\mathbb{R}^{n}\to \mathbb{R}$ (2nd degree): 
$$
P_{2}(\vec{x})=f(\vec{x}_{0}) + \langle (\vec{x}-\vec{x}_{0}),\nabla f(\vec{x}_{0}) \rangle + \frac{1}{2}\langle (\vec{x}-\vec{x}_{0}),\mathbf{H}_{f}(\vec{x}_{0})(\vec{x}-\vec{x}_{0}) \rangle 
$$
Alternative notation (operator & $\Delta$ notation):
$$
P_{2}(\vec{x}_{0}+\Delta\vec{x}) =  f(\vec{x}_{0}) + (\Delta \vec{x} \cdot \vec{\nabla}) f(\vec{x}_{0}) 
+ \frac{1}{2!} (\Delta \vec{x} \cdot \vec{\nabla})^{2} f(\vec{x}_{0})
$$

Using $\vec{r} = \begin{bmatrix}x \\ y \\ z\end{bmatrix}$ instead of $\vec{x}=\begin{bmatrix}x_{1} \\ x_{2} \\ x_{3}\end{bmatrix}$ for function domain: 
$$
\begin{align}
P_{2}(\vec{r}) = f(\vec{r}_{0}) 
+ \langle (\vec{r} - \vec{r}_{0}), \nabla f(\vec{r}_{0}) \rangle 
+ \frac{1}{2} \langle (\vec{r} - \vec{r}_{0}), \mathbf{H}_{f}(\vec{r}_{0})(\vec{r} - \vec{r}_{0}) \rangle \\
P_{2}(\vec{r}_{0} + \Delta \vec{r}) = f(\vec{r}_{0}) 
+ (\Delta \vec{r} \cdot \vec{\nabla}) f(\vec{r}_{0}) 
+ \frac{1}{2!} (\Delta \vec{r} \cdot \vec{\nabla})^{2} f(\vec{r}_{0})
\end{align}
$$
ith index notation:

$$
f(x_i) \approx f(\vec{x}_0) + h_j \frac{\partial f(\vec{x}_0)}{\partial x_j} + \frac{1}{2} h_j h_k \frac{\partial^2 f(\vec{x}_0)}{\partial x_j \partial x_k}
$$
Where $i,j \in$ {$1,2,3$}
For simplicity we defined that: $\Delta\vec{x}=\begin{bmatrix}h_{1} \\ h_{2} \\ h_{3}\end{bmatrix}$. 

## Common functions

|Function|Maclaurin Expansion (about $0$)|Taylor Expansion (about $x_0$)|
|---|---|---|
|$\sin x$|$\sin x \approx x - \dfrac{x^3}{3!} + \ldots$|$\sin x \approx \sin x_0 + \cos x_0 (x - x_0) - \dfrac{\sin x_0}{2!}(x - x_0)^2 - \dfrac{\cos x_0}{3!}(x - x_0)^3 + \ldots$|
|$\cos x$|$\cos x \approx 1 - \dfrac{x^2}{2!} + \ldots$|$\cos x \approx \cos x_0 - \sin x_0 (x - x_0) - \dfrac{\cos x_0}{2!}(x - x_0)^2 + \dfrac{\sin x_0}{3!}(x - x_0)^3 + \ldots$|
|$e^x$|$e^x \approx 1 + x + \dfrac{x^2}{2!} + \dfrac{x^3}{3!} + \ldots$|$e^x \approx e^{x_0}!\left[1 + (x - x_0) + \dfrac{(x - x_0)^2}{2!} + \dfrac{(x - x_0)^3}{3!} + \ldots\right]$|
|$\ln(1+x)$|$\ln(1+x) \approx x - \dfrac{x^2}{2} + \dfrac{x^3}{3} + \ldots$|$\ln(1+x) \approx \ln(1+x_0) + \dfrac{1}{1+x_0}(x - x_0) - \dfrac{1}{2(1+x_0)^2}(x - x_0)^2 + \dfrac{1}{3(1+x_0)^3}(x - x_0)^3 + \ldots$|
|$(1+x)^n$|$(1+x)^n \approx 1 + nx + \dfrac{n(n-1)}{2!}x^2 + \dfrac{n(n-1)(n-2)}{3!}x^3 + \ldots$|$(1+x)^n \approx (1+x_0)^n + n(1+x_0)^{n-1}(x - x_0) + \dfrac{n(n-1)}{2!}(1+x_0)^{n-2}(x - x_0)^2 + \dfrac{n(n-1)(n-2)}{3!}(1+x_0)^{n-3}(x - x_0)^3 + \ldots$|
|$\tan x$|$\tan x \approx x + \dfrac{x^3}{3} + \ldots$|$\tan x \approx \tan x_0 + (1+\tan^2 x_0)(x - x_0) + \tan x_0(1+\tan^2 x_0)(x - x_0)^2 + \dfrac{1}{3}(2\tan^3 x_0 + 3\tan x_0)(x - x_0)^3 + \ldots$|
|$\dfrac{1}{1-x}$|$\dfrac{1}{1-x} \approx 1 + x + x^2 + x^3 + \ldots$|$\dfrac{1}{1-x} \approx \dfrac{1}{1-x_0} + \dfrac{1}{(1-x_0)^2}(x - x_0) + \dfrac{1}{(1-x_0)^3}(x - x_0)^2 + \dfrac{1}{(1-x_0)^4}(x - x_0)^3 + \ldots$|
