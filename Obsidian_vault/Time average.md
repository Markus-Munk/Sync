### Definition
Use case for functions. A generalized average value for a function within a given time interval
**Standard functoins**
$$
\langle f\rangle = \frac{1}{T}\int_{t_{0}}^{t_{0}+T}f(t)\mathrm{d}t
$$
**Periodic functions**
One averages over one period
$$
\langle f\rangle = \int_{0}^{T}f(t)\mathrm{d}t
$$
**Common functions**
$$
\begin{aligned}
\langle \sin(\omega t) \rangle 
&= 0,
\qquad
\langle \cos(\omega t) \rangle 
= 0
\\[6pt]
\langle \sin^2(\omega t) \rangle 
&= \frac{1}{2},
\qquad
\langle \cos^2(\omega t) \rangle 
= \frac{1}{2}
\\[6pt]
\langle \sin(\omega t)\cos(\omega t) \rangle 
&= 0
\\[6pt]
\langle \sin(\omega t)\sin(\omega t+\phi) \rangle 
&= \frac{1}{2}\cos\phi
\\[6pt]
\langle \cos(\omega t)\cos(\omega t+\phi) \rangle 
&= \frac{1}{2}\cos\phi
\\[6pt]
\langle \sin(\omega t)\cos(\omega t+\phi) \rangle 
&= \frac{1}{2}\sin\phi
\\[6pt]
f_{\mathrm{rms}}
&= \sqrt{\langle f^2(t) \rangle}
\\[6pt]
\left(f_0\sin\omega t\right)_{\mathrm{rms}}
&= \frac{f_0}{\sqrt{2}}
\end{aligned}
$$
