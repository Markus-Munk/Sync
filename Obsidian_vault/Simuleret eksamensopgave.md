## Opgave 1
#### 1.1
For at tjekke for konvergensradiussen anvendes sætning 4.30, kvotient kriteriet:
$$
\begin{align}
\left\lvert  \frac{a_{n+1}}{a_{n}}  \right\rvert =\left\lvert\frac{x^{n+1}}{x^{n}} \frac{e^{3n}}{e^{3(n+1)}} \frac{\sin\left( \frac{4^{n+1}}{4^{n+1}+4} \right)}{\sin\left( \frac{4^{n}}{4^{n}+1} \right)}\right\lvert  \\
= \left\lvert  x \frac{1}{e^{3}} \frac{\sin\left( \frac{1}{1+4^{-n-1}} \right)}{\sin\left( \frac{1}{1+4^{-n}} \right)}  \right\rvert  \\
\end{align}
$$
dermed for $n\to \infty$
$$
\left\lvert  x \frac{1}{e^{3}} \frac{\sin\left( \frac{1}{1+4^{-n-1}} \right)}{\sin\left( \frac{1}{1+4^{-n}} \right)}  \right\rvert \to \left\lvert  \frac{x}{e^{3}}  \right\rvert 
$$
hvor følgende skal være opfyldt for at serien er konvergent:
$$
\begin{align}

\left\lvert  x  \right\rvert <e^{3} \\
\end{align}
$$
Dermed er konvergensradiussen $\rho=e^{3}$.

### 1.2
Vi indsætter og observerer følgen:
$$
\frac{(\pm e^{3n})}{e^{3n}} \sin\left( \frac{4^{n}}{4^{n}+4} \right) =\pm  \sin\left( \frac{4^{n}}{4^{n}+4} \right)
$$
det ses dermed at følgen i potensrækken ikke vil opfylde, n'te leds kriteriet, i begge endepunkter, og den vil dermed være divergent i begge endepunkter.

### 1.3
fra sætning 5.20 fås:
$$
S^{(2)}(0)=c_{2}\cdot2! =e^{-6} \cdot2\sin\left( \frac{4^{2}}{4^{2}-4} \right)=\frac{2}{e^{6}} \sin\left( \frac{1}{2} \right) \approx 0.00238
$$
hvor udregning fås af numpy:
![[Pasted image 20250813110801.png]]
## Opgave 2
### 2.1
Det observeres at $\cos(t)-\sin(nt)$ aldrig vil overstige $2$. Ligeså vil  $\sin(n^{3})$ svinge mellem $-1$ og $1$. Dermed vil:
$$
\begin{align}
\frac{1-10\sin(n^{3})}{(n+1)^{3}}(\cos t-\sin nt)\leq 2\frac{1-10\sin(n^{3})}{(n+1)^{3}} \leq2\frac{1+10}{(n+1)^{3}} =\frac{22}{(n+1)^{3}}  \\
= \frac{22}{n^{3}+3n^{2}+3n+1} \leq \frac{22}{n^{3}}
\end{align}
$$
Her ses det dermed at tallet $k=22$, samt at ovenstående række er en konvergent majorant række (som fremgår af sammenligningskriteriet, eksempel 4.34, samt definition 5.31).
### 2.2
Det ses at $f_{n}(t)$ er et produkt af kontinuerte og differentiable funktioner for $t \in\mathbb{R}$ og $n\in \mathbb{N}$, og den er dermed ligeså kontinuert og differentiabel for $t \in \mathbb{R}$ og $n\in \mathbb{N}$. 
Af sætning 5.35 samt ovenstående konklusion er sumfunktionen $f$ dermed kontinuert.

### 2.3
Af ovenstående samt sætning 5.37 er funktionen $f$ dermed også differentiabel, hvor kravet om ledvis differentiation dermed er opfyldt.


