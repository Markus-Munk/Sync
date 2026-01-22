### Opgave 1
**a)**
![[Termo2017 2025-05-23 11.17.01.excalidraw]]

Følgende værdier vides på forhånd:
$V_{1},V_{2},V_{3},V_{4},n,R,T_{1},T_{2}$ 

Fra undervisningens tavle noter fås følgende for de isoterme og adiabatiske processer:
Isoterm 1 ($1 \to 2$):
$$
Q_{12} = nRT_{1}\ln\left( \frac{V_{2}}{V_{1}} \right)
$$
Adiabat 1 ($2 \to 3$) & adiabat 2 ($4 \to 1$):

$$
\Delta Q=0
$$

Isoterm 2 ($3 \to 4$):
$$
Q_{34} = nRT_{2}\ln\left( \frac{V_{4}}{V_{3}} \right)
$$
**b)**
De vides fra opgaven at:
$$
(V_{1}<V_{2} )\land (V_{4}<V_{3})
$$
Af dettte kan vi konkludere at $Q_{12}$ vil være større end nul idet indholdet af ln funktionen vil være større end 1. 

omvendt findes det at $Q_{34}$ vil være minde end nul idet indholdet af ln funktionen er mindre end 1. 

Dette giver os at: $Q_{34} = Q_{ud}$ og $Q_{12} = Q_{ind}$. Vi kan derme benytte følgende formel for effektiviteten af maskinen fra tavlenoterne:
$$
\eta = 1- \frac{Q_{ud}}{Q_{ind}}
$$
Hvilket giver:
$$
\eta = 1- \frac{nRT_{2}\ln\left( \frac{V_{4}}{V_{3}} \right)}{nRT_{1}\ln\left( \frac{V_{2}}{V_{1}} \right)} = 1-\frac{T_{2}}{T_{1}}\ln\left( \frac{V_{4}}{V_{3}}-\frac{V_{2}}{V_{1}} \right)
$$
Idet alle størrelser udover $\eta$ i ovenstående er kendte, har vi fundet et udtryk for effektiviteten eta.

**c)**
De nye antagelser indsættes i ovenstående formel:
$$
\eta= 1-\frac{T_{2}}{T_{1}}\ln\left( \frac{V_{4}}{2V_{4}}-\frac{3V_{1}}{V_{1}} \right)=1-\frac{T_{2}}{T_{1}}\ln\left(\frac{1}{2}-\frac{6}{2}\right)=1-\frac{T_{2}}{T_{1}}\ln\left(-\frac{5}{2}\right)
$$
Idet dette giver et negativt udtryk i $\ln$ funktionen vil systemet ikke være muligt i en sådan opstilling. 


### Opgave 2
**a)**
$$
\begin{align}

Z_{1} = \sum_{n=0}^{\infty}e^{-n \varepsilon \beta} =\sum_{n=0}^{\infty}(e^{-\varepsilon \beta})^{n}\\
\end{align}
$$
Fra appendix B. 4 fås følgende dermed:
$$
Z_{1}=\sum_{n=0}^{\infty}(e^{-\varepsilon \beta})^{n}=\frac{1}{1-e^{-\varepsilon \beta}}
$$
Idet dette der efterspørges er opgaven løst.

**b)**
Vi har:
$$
p(E=0)=\frac{e^0}{Z}=\frac{1}{Z}
$$
hvilket skal være:
$$
\frac{1}{2} = \frac{1}{Z}
$$
Dermed skal:
$$
\begin{align}

Z = 2 \\
\frac{1}{1-e^{-\varepsilon \beta}} = 2 \\
1=2-2e^{-\varepsilon \beta} \\
e^{-\varepsilon\frac{1}{k_{B}T}}=\frac{1}{2} \\
e^{\frac{-\varepsilon}{k_{B}}T}=\frac{1}{2} \\
T=\frac{\ln(2)}{\frac{\varepsilon}{k_{B}}}=\frac{\ln(2)k_{B}}{\varepsilon} \approx \frac{9.5703\cdot10^{-23} \mathrm{JK}^{-1}}{\varepsilon}
\end{align}
$$
**c)**
Vi kan fra tabel 20.1 fra kursus bogen vide følgende:
$$
U_{1}=-\frac{\mathrm{d}\ln Z_{1}}{d\beta}=- \frac{\mathrm{d}}{\mathrm{d}\beta}\ln\left(\frac{1}{1-e^{-\varepsilon \beta}}\right)
$$
Dette giver vha. maple:
$$
U_{1} = \frac{\varepsilon e^{-\varepsilon \beta}}{1-e^{-\varepsilon \beta}}
$$
ligeså findes:
$$
S_{1}=k_{B}\ln(Z_{1})+k_{B}T\left( \frac{\partial \ln Z_{1}}{\partial T} \right)
$$
Første led bliver:
$$
k_{B}\ln\left(\frac{1}{1-e^{-\varepsilon \beta}}\right)
$$
andet led differentieres igennem maple og reduceres til følgende:
$$
k_{B}T\left( \frac{\varepsilon e^{-\varepsilon \beta}}{(1-e^{-\varepsilon \beta})T^{2}k_{B}} \right) =  \frac{\varepsilon e^{-\varepsilon \beta}}{(1-e^{-\varepsilon \beta})T} = \frac{\varepsilon}{T} \frac{e^{-\varepsilon \beta}}{1-e^{-\varepsilon \beta}}
$$
Hvilket dermed samlet giver os:
$$
S_{1}=k_{B}\ln\left(\frac{1}{1-e^{-\varepsilon \beta}}\right)+\frac{\varepsilon}{T} \frac{e^{-\varepsilon \beta}}{1-e^{-\varepsilon \beta}}
$$
**d)**
$$
\begin{align}
Z_{2} = \sum_{n=0}^{\infty} e^{-n \varepsilon \beta} +e^{-(n \varepsilon -\Delta)\beta} +e^{-(n \varepsilon +\Delta)\beta} \\
Z_{2} = \sum_{n=0}^{\infty} e^{-n \varepsilon \beta} +e^{-n \varepsilon \beta +\Delta\beta} +e^{-n \varepsilon \beta -\Delta\beta}  \\
Z_{2} =\sum_{n=0}^{\infty} e^{-n \varepsilon \beta}+\sum_{n=0}^{\infty}e^{-n \varepsilon \beta +\Delta\beta} +\sum_{n=0}^{\infty} e^{-n \varepsilon \beta -\Delta\beta} \\
Z_{2}=Z_{1}+\sum_{n=0}^{\infty}e^{-n \varepsilon \beta +\Delta\beta} +\sum_{n=0}^{\infty} e^{-n \varepsilon \beta -\Delta\beta}
\end{align}
$$
Vi betragter en af de to sidste summe:
$$
\sum_{n=0}^{\infty}e^{-n \varepsilon \beta +\Delta\beta} =\sum_{n=0}^{\infty}e^{-n \varepsilon \beta}e^{\Delta \beta}=e^{\Delta \beta}\sum_{n=0}^{\infty}e^{-n \varepsilon \beta}=e^{\Delta \beta}Z_{1}
$$
processen for den anden er næsten indentisk:
$$
\sum_{n=0}^{\infty} e^{-n \varepsilon \beta -\Delta\beta} =e^{-\Delta \beta}Z_{1}
$$
Dette indsættes i ovenstående:
$$
Z_{2}=Z_{1}+e^{\Delta \beta}Z_{1}+e^{-\Delta \beta}Z_{1}
$$
Hvilket dermed bliver:
$$
\begin{align}
\boxed{   Z_{2}= \frac{1}{1-e^{-\varepsilon \beta}}+\frac{e^{\Delta \beta}}{1-e^{-\varepsilon \beta}}+\frac{e^{-\Delta \beta}}{1-e^{-\varepsilon \beta}}   } \\
=\frac{1}{1-e^{-\varepsilon \beta}}(1+e^{\Delta \beta}+e^{-\Delta \beta}) =\frac{1}{1-e^{-\varepsilon \beta}}(1+2\cosh(\Delta \beta)) \\
Z_{2}=Z_{1}[1+2\cosh(\Delta \beta)]
\end{align}
$$


Vi har fra samme tabel dermed:
$$
\begin{align}
U_{2} = - \frac{\mathrm{d}\ln(Z_{1}[1+2\cosh(\Delta \beta)])}{\mathrm{d}\beta}=-\frac{\mathrm{d}}{\mathrm{d}\beta}[\ln(Z_{1})+\ln(1+2\cosh(\Delta \beta))] = \\
 \frac{-\mathrm{d}}{\mathrm{d}\beta}[\ln(1+2\cosh(\Delta \beta))] +\frac{-\mathrm{d}}{\mathrm{d}\beta}[\ln(Z_{1})]=\frac{-\mathrm{d}}{\mathrm{d}\beta}[\ln(1+2\cosh(\Delta \beta))] - U_{1} \\
U_{2}=\frac{2\Delta \sinh(\Delta \beta)}{1+2\cosh(\Delta \beta)}+U_{1} \\
U_{2}=\frac{2\Delta \sinh(\Delta \beta)}{1+2\cosh(\Delta \beta)} +\frac{\varepsilon e^{-\varepsilon \beta}}{1-e^{-\varepsilon \beta}}
\end{align}
$$



**e)**
Vi betragter:
$$
\begin{align}
S_{2}-S_{1}=\frac{U_{2}-F_{2}}{T} - \frac{U_{1}-F_{2}}{T} =\frac{1}{T}(U_{2}-F_{2}-U_{1}+F_{1}) \\
=\frac{1}{T}(U_{2}-U_{1}-F_{2}+F_{1}) \\
=\frac{1}{T}(U_{2}-U_{1}+k_{B}T\ln Z_{2}-k_{B}T\ln Z_{1}) \\
=\frac{U_{2}-U_{1}}{T}+k_{B}\ln Z_{2}-k_{B}\ln Z_{1} \\
=\frac{U_{2}-U_{1}}{T}+k_{B}\ln\left(  \frac{Z_{2}}{Z_{1}} \right) 
\end{align}
$$
For høje temperaturer vil $\beta\to 0$ og $\Delta \beta\to 0$. dermed vil:
$$
U_{2}=\frac{2\Delta \sinh(\Delta \beta)}{1+2\cosh(\Delta \beta)}+U_{1} \to U_{1}
$$
Dermed er $U_{2}=U_{1}$
Dermed vil:
$$
S_{2}-S_{1} \to k_{B}\ln\left( \frac{Z_{2}}{Z_{1}} \right) =k_{B}\ln(1+2\cosh(\Delta \beta))\to k_{B}\ln(3)
$$
Det ses altså at forskellen i entropi vil være en konstant værdi i grænsen. Dette stemmer overens med hvad der af teorien ville forventes idet entropi vil opnå den størst mulige værdi for et system ved grænsen af meget høj temperatur.

### Opgave 3
**a)**
Følgende værdier er givet:
Fjeder konstanten: $K$
Temperaturen: $T=300\space  \mathrm{K}$

$$
\frac{e^{-1/2 K z^{2}\beta}}{Z}
$$
hvor:
$$
Z = \int_{0}^{\infty} e^{\frac{1}{2}Kz^{2}}\mathrm{d}z
$$
fra [[Equipartition theorem]] fås:
$$
\langle E \rangle   =f\frac{k_{B}T}{2}
$$
Hvor f (frihedsgrader) er 1 grundet den enkelte akse.
Dette giver dermed:
$$
\langle E \rangle =1\cdot \frac{k_{B}T}{2} = \frac{1}{2}k_{B}T =150 \space \mathrm{K}\cdot k_{B}
$$
Vi får dermed:
$$
\begin{align}

E = \frac{1}{2}Kz^{2} \\
\langle E \rangle =\frac{1}{2}K \langle z \rangle ^{2} \\
\langle z \rangle =\sqrt{ \frac{2\langle E \rangle }{K} } =\sqrt{ 300 \space \mathrm{K} \cdot \frac{k_{B}}{K}}
\end{align}
$$
hvor $\mathrm{K}$ er enheden kelvin og $K$ er fjederspændingen.


**b)**
Vi har
$$
E = \frac{1}{2}Kz^{2}
$$
$$
\frac{z_{akt}}{z_{måle}}
$$
$$
U = \pm 0.1 \mathrm{nm} = \pm 0.1 \cdot 10^{-6} \mathrm{m}
$$
Hvis denne usikkerhed skal forsages af de termiske vibrationer må denne gennemsnitlige afbøjning ligge på usikkerheden:
$$
\langle z \rangle = \delta z = 0.1 \cdot 10^{-6} m = \sqrt{ 300 \space\mathrm{K} \frac{k_{B}}{K} }
$$
Hvilket giver os 
$$
\begin{align}

\frac{(0.1\cdot 10^{-6})^{2}}{300 \mathrm{K}k_{B}} = \frac{1}{K} \\
K = \frac{300\mathrm{K} k_{B}}{0.01 \cdot 10^{-12}} =
\end{align}
$$
