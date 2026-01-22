---
alias: sine osscilation,
---

### Definition
A common and usefull wave function. Specifically a [[travelling wave]].
As it is a wave, it is a solution to the classical [[Wave Equation]].

### Formula
The sinusoidal wave can be written a few ways, here are the most common:
**The cartesian**
$$
f(x-vt)=A\cos(k(x-vt)+\delta)
$$
Where A is the amplitude, $\delta$ is the phase shift, $k=\frac{2\pi}{\lambda}$ is the wave number and $\lambda$ is the wave length.

**Angular frequency**

$$
f(x,t)=A\cos(kx-\omega t+\delta)
$$
*(note here that the notation can be rewritten such that f(x,t)=f(x-vt)*
here $\omega=\frac{2\pi}{T}=kv=\frac{2\pi v}{\lambda}$ is the angular frequency,  A is the amplitude, $\delta$ is the phase shift, $k=\frac{2\pi}{\lambda}$ is the wave number and $\lambda$ is the wave length.

**Complex notation**
Using Euler's formula we get:
$$
\begin{align} 
 \tilde{f}(x,t)=A\mathrm{e}^{ i(kz-\omega t+\delta) }\\ \\
\text{Where the actual wavefunction is} \\ \\
f(x,t)=\mathrm{Re}(\tilde{f}) \\
\end{align}
$$

In general space this becomes:
$$
\tilde{f}(\mathbf{r},t)=A\mathrm{e}^{ i(\mathbf{k}\cdot \mathbf{r}-\omega t) }\mathbf{\hat{n}}
$$
Where $\mathbf{k}$ is the propagation vector ($\mathbf{k}\cdot \mathbf{r}$ is the generalization of $kx$), $\mathbf{\hat{n}}$ is the polarization vector


