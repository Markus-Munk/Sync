## Teori
### Definition
Using magnetic fields we cause oscillation which emits radiation, that can then be analyzed.

We measure the strength of an MR-scanner using the unit$\frac{\text{ppm}}{\text{T}}$ where the unit describes the amount of atomic nuclei that align themselves with the magnetic field.

The primary particle for this function is water, as hydrogen is magnetic due to spin, and water consists of two hydrogen molecules while humans consist primarily of water.

#### Observing the image
The amount of water is a factor however the mobility of the water is also a factor in allowing the molecules to rotate. Temperature creates more chaos and so can diminish the detail.

#### Spin basics
Spin is **not** an actual rotation (as no variation in $\omega$ is observed). However it acts **as if** the particles are spinning. 

#### How are radiowaves emitted
A given magnetic dipole (particle with spin) aligns with the external magnetic field. If another varying external field is applied we can cause an oscillation of the dipoles. If the varying field is in sync with the natural frequency of the dipoles we can take advantage of resonance.

The natural frequency of the dipoles is:
$$
F_{0}=\tilde{\gamma}B_{0}
$$
Where $B_{0}$ is the non varying external field $[B_{0}]=\text{T}$, $F_{0}$ is the natural frequency $\text{Hz}$ and $\tilde{\gamma}$ is the vibromagnetic ratio, which is a *constant* of proportionality. The above only applies to small angles of oscillation as it is an approximation.
The angular frequency is:
$$
\omega=\lvert \gamma \mathbf{B} \rvert 
$$

As the protons are not actual dipoles but modelled as spherical shell, charge distributions, we get a two dimensional "rotation" around the external magnetic field, which is called a pressesion.
![[Pasted image 20251110092100.png|100]]
This allows for not just small angle osscilations but actually for flipping the polarisation (i.e. 180$\degree$ angle from alignment)

There are however most often other particles, which will dampen the oscillations.


#### Math in this course
$$
\begin{align}

\vec{\mu}=\gamma \vec{J} \\
\mathrm{d}_{t}\vec{J}=\vec{\tau} \\
\mathrm{d}_{t}\vec{J}=\vec{\mu}\times \vec{B} \\
\mathrm{d}_{t}\vec{\mu}=\gamma \vec{\mu}\times \vec{B} \\
\gamma\vec{B}=\vec{\omega}
\end{align}
$$

Where $\vec{\mu}$ is the magnetic dipole moment, $\vec{J}$ is the standard [[Angular momentum]], $\vec{\tau}$ is the [[Torque (Kraftmoment)]], $\gamma$ is the 

## Exercises
### 1
Check that 
$$
\frac{d\mathbf{m}}{dt}=\gamma \mathbf{m}\times \mathbf{B}
$$
Holds true for $\mathbf{M}=\sum_{i}^{}\mathbf{m_{i}}$
Assuming homogeneous $\mathbf{B}$ and $\gamma$ we get that:
$$
\begin{align} 
\frac{\mathrm{d}\mathbf{m}}{\mathrm{d}t}&=\gamma \mathbf{m}\times \mathbf{B}\\
\sum_{_{i}}^{}\frac{\mathrm{d}\mathbf{m}_{i}}{\mathrm{d}t}&=\sum_{i}^{}(\gamma \mathbf{m}_{i}\times \mathbf{B})\\
\frac{\mathrm{d}\sum_{i}^{}\mathbf{m}_{i}}{\mathrm{d}t}&=\gamma \left( \sum_{i}^{}\mathbf{m}_{i} \right)\times \mathbf{B} \\
\frac{\mathrm{d}\mathbf{M}}{\mathrm{d}t}&=\gamma \mathbf{M}\times \mathbf{B}
\end{align}
$$

### Lecture 1
We place z-axis along the $\vec{B}$ field
$\gamma \mathbf{M}\times \mathbf{B}=\gamma(M_{x}\mathbf{\hat{x}}+M_{y}\mathbf{\hat{y}}+M_{z}\mathbf{\hat{z}})\times B_{z}\mathbf{\hat{z}}=\gamma[-M_{x}B_{0}\mathbf{\hat{y}}+M_{y}B_{0}\mathbf{\hat{x}}]=\mathrm{d}_{t}\mathbf{M}$
As $\omega=\lvert \gamma \mathbf{B} \rvert$ we get:
$$
\begin{align}
\frac{\mathrm{d}}{\mathrm{d}t} M_{x} =\gamma M_{y}B_{0}=\omega M_{y}  \\

\frac{\mathrm{d}}{\mathrm{d}t} M_{y}=-\gamma M_{x}B_{0}=-\omega M_{x} \\

\frac{\mathrm{d}}{\mathrm{d}t} M_{z}= 0
\end{align}
$$
b)
$$
\frac{\mathrm{d}^{2}M_{x}}{\mathrm{d}t^{2}}=\frac{\mathrm{d}}{\mathrm{d}t}(\omega M_{y}(t))=\omega \frac{\mathrm{d}M_{y}}{\mathrm{d}t}
$$


c)
$$
M_{xy} \equiv M_{x}+iM_{y}
$$
This combines the vector equation to a complex scalar differential equation.
$$
\begin{align}
M_{xy} = M_{x}+iM_{y}\\
\frac{\mathrm{d}M_{xy}}{\mathrm{d}t}=\omega( M_{y}-i M_{x})=-\omega i(M_{x}+iM_{y}) =-\omega iM_{xy}\\
\end{align}
$$
This gives the solution: $M_{xy}=\mathrm{e}^{-\omega it}$


$$
\begin{align}
\frac{\mathrm{d}m_{xy}}{\mathrm{d}t}=\frac{\mathrm{d}}{\mathrm{d}t}(m_{x}+im_{y})=\omega m_{y}-i\omega m_{x}=-\omega i(m_{x}+im_{y}) \\
\frac{\mathrm{d}m_{xy}}{\mathrm{d}t}=-\omega i m_{xy}
\end{align}
$$

### 3

$$
\begin{align}
M_{z}(t)-M_{0}=&M_{z}^{\text{t=0}}\mathrm{e}^{-t/T_{1}}+M_{0}(1-\mathrm{e}^{-t/T_{1}})-M_{0}  \\
=&M_{z}^{\text{t=0}}\mathrm{e}^{-t/T_{1}} +M_{0}(1-\mathrm{e}^{-t/T_{1}}-1) \\
=&M_{z}^{\text{t=0}}\mathrm{e}^{-t/T_{1}}+M_{0}\mathrm{e}^{-t/T_{1}} \\
=&\mathrm{e}^{-t/T_{1}}(M_{z}^{\text{t=0}}+M_{0})
\end{align}
$$

### 4
For the given homogeneous linear differential equation:
$$
\begin{align}
\frac{\mathrm{d}M_{xy}}{\mathrm{d}t}+\left( i\omega+\frac{1}{T_{2}} \right)M_{xy}=0
\end{align}
$$
We derive the characterstic equation:
$$
\lambda+\left( i\omega+\frac{1}{T_{2}} \right)=0
$$Which gives the root:
$$
\lambda=-\frac{1}{T_{2}}-i\omega
$$and therefore the solution:
$$
M_{xy}=M_{xy}^{\text{t=0}}\mathrm{e}^{(-1/T_{2}-i\omega)t}=\mathrm{e}^{-i\omega t}\mathrm{e}^{-t/T_{2}}
$$
