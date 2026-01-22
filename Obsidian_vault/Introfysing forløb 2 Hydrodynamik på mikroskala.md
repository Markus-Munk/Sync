#### Biofysik eksempler, med hydrodynamik
Vand:
$$
\rho g=\frac{\gamma}{\mathcal{l}}
$$

Træer:
$$
H=\frac{2\gamma \cos(\theta)}{\rho ga}
$$
hvor $a$ er radius af et kapilarrør af et træ, højden er kapilærrøret, og gammer er overfladespændingen


kaktus
$$
\frac{\mathrm{d}p}{\mathrm{d}z}\approx- \frac{2\gamma}{(r+R_{0})^{2}}\alpha
$$

Thorny devil
$$
L(t)=\sqrt{ \frac{2\Delta P}{\pi a^{2}R_{H}'}t }
$$

##  Teori
### Bullet point overblik
- der arbejdes med kontinuums hypotesen
- Dette tillader kraftfelter og væske partikler
- Fænomenet overfladespænding leder til kontaktvinklen af en væske samt overflade<


[[Surface tension]]
[[Molecular forces]]
[[Capillary length]]
[[Youngs Equation]]
[[Young Laplace equation]]


## Opgaver
### 1
![[Pasted image 20251006095927.png|400]]

### 2
#### c


# Forsøg
$$
\begin{align}
\text{Fejlophobningsloven: }
\delta f = \sqrt{ \left(\partial_{x}f(x)\delta x\right)^{2} }=\partial_{x}f(x)\delta x \\
< = > \\
\delta x=\delta f \frac{1}{\partial_{x}f}
\end{align}
$$
.
.
Af regneopgave 1 findes formlen (når dråben antages sfærisk):
$$
\begin{align}
V=&\frac{\pi}{24} \frac{2-3\cos \theta+\cos ^{3}\theta}{\sin ^{3}\theta}\ d^{3} \\ \\
\text{Vi definerer: }  \\
g(\theta)= \frac{\pi}{24} \frac{2-3\cos \theta+\cos ^{3}\theta}{\sin ^{3}\theta}\\
\text{Hvilket giver :}& \\
V=&g(\theta)d^{3}
\end{align}
$$
Af data fås dermed $g(\theta)$ og $\delta g$. 
herefter kan fejlophobningsloven give: $\delta \theta=\delta g(\theta) \frac{1}{\partial_{\theta}g(\theta)}$

# Data behandling
### Usikkerhedsvuurdering

**Forsøg 1**
 - For måling af vægt antages en uniform fordeling for værdien inden for afrundingsintervallet. 
 - For målingen af volumenet antages en uniform fordeling for værdien inden for afrundingsintervallet, men denne gang adderes varians rekursivt for hver stigning i volumen. 

**Forsøg 2**
 - For målingen af vægt gentages teknikken
 - For målingen af diameteren af dråben foretages to målinger per dråbe. Dette producerer to arealer, hvor det reelle areal antages trekants fordelt mellem de to værdier.

Therefore we get with $f(A)=8\left( \frac{A}{\pi} \right)^{3/2}=d^{3}$ that $\delta f = \partial_{A}f(A)\delta A$ which becomes:
$$
\begin{align}
\partial _{A}f(A)=8 \pi^{-3/2} \frac{3}{2} A^{1/2}=\frac{12}{\pi^{3/2}} \sqrt{ A } \\  
\delta d^{3} = \frac{12}{\pi^{3/2}} \sqrt{ A }  \delta A \hspace{0.5cm}\land \hspace{0.5cm} d^{3}=\frac{8}{\pi^{3/2}}A^{3/2}\\
\end{align}
$$

$$
\begin{align}
\sigma_{tot}= \sqrt{ \sigma_{sys}^{2}+\sigma_{rand }^{2} } \\
\sigma_{2\upmu \text{L}}=\sigma_{1\upmu\text{L}}=\sqrt{ 0.1^{2}+0.03^{2} }=\sqrt{ 0.0109 }=0.104403065 \\
\end{align}
$$


