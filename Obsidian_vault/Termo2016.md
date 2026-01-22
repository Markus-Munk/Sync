### Opgave 1
**a)**
![[Termo2016 2025-05-22 13.34.14.excalidraw]]
Idet gassen er en ideal gas kan [[Ideal gas law]] benyttes:
$$
pV=n RT
$$

i 1:
$$
\begin{align}

p_{1}V_{1}=nRT_{1} \\
\boxed{p_{1}=\frac{nRT_{1}}{V_{1}}}
\end{align}
$$
i 2:
$$
\begin{align}

p_{2}V_{1}=nRT_{2}=nRT_{1}A \\
\boxed{p_{2}=\frac{nRT_{1}A}{V_{1}}}
\end{align}
$$
**b)**
For adiabat vides:
$$
\begin{align}
T_{1}AV_{1}^{\gamma -1}=T_{1}V_{3}^{\gamma -1} \\
p_{2}V_{1}^\gamma = p_{3}V_{3}^\gamma
\end{align}
$$
Fra den første ligning fås dermed:
$$
AV_{1}^{\gamma-1}=V_{3}^{\gamma-1}
$$
Idet $\gamma = 1+\frac{R}{C_{V}}$ fås:
$$
AV_{1}^{\frac{R}{C_{V}}}=V_{3}^{\frac{R}{C_{V}}}
$$
Af maple isolation fås dermed:
$$
V_{3} = e^{\frac{C_{V}\ln A+R\ln V_{1}}{R}}
$$
**c)**
For isochor vides (1 til 2):
$$
\Delta W=0
$$
Dermed fås af den første lov af termodynamikken:
$$
\Delta Q = \Delta U=C_{V}(T_{2}-T_{1})
$$

For adiabats definition fås (2 til 3):
$$
\Delta Q = 0
$$
For isoterm (3 til 1) fås af den første lov af termo dynamikken samt ideal gas loven at:
$$
\begin{align}
\Delta Q = -\Delta W=\int p\mathrm{d}V =\int \frac{nRT_{1}}{V}\mathrm{d}V= nRT_{1} \ln\left( \frac{V_{1}}{V_{3}} \right) \\
\Delta Q= nRT_{1} \ln(V_{1})-nRT_{1} \ln(V_{3}) = nRT_{1} (\ln V_{1}-\ln V_{3}) 
\end{align}
$$
hvor
$$
\ln(V_{3})=\ln (e^{\frac{C_{V}\ln A+R\ln V_{1}}{R}}) =\frac{C_{V}\ln A+R\ln V_{1}}{R}
$$
Dermed:
$$
\begin{align}
\Delta Q = nRT_{1} \left(-\frac{C_{V}\ln A+R\ln V_{1}}{R}+\ln V_{1}\right) =nT_{1}(R\ln V_{1}-C_{V}\ln A-R\ln V_{1}) \\
\Delta Q =-nT_{1}C_{V}\ln A
\end{align}
$$
Idet $A>1$ vil $\ln A$ altid ligeså være strengt større end nul og dermed vil varmen her være negativ og dermed strømme ud af maskinen.

**d)**
Af definitionen for virkningsgrad af varmemaskine:
$$
\eta=1-\frac{Q_{ud}}{Q_{ind}}
$$
fås:
$$
\eta =1- \frac{nT_{1}C_{V}\ln A}{C_{V}(T_{2}-T_{1})} =1-\frac{nT_{1}\ln A}{T_{2}-T_{1}}=1-\frac{n\ln A}{\frac{AT_{1}}{T_{1}}-1} =1-\frac{n\ln A}{A-1}
$$
Dette giver følgende plot med $\eta$ på y-aksen og A på x-aksen.
![[Pasted image 20250522150653.png|400]]
Af definitionen af carnot effektiviteten:
$$
\eta_{carnot} = 1-\frac{T_{l}}{T_{h}}
$$
Idet varmen strømmer ud til det kolde reservoir i processen (3 til 1) ved temperaturen $T_{1}$ og strømmer ind i maskinen ved den varme temperatur $T_{2}$ i processen (1 til 3) fås:
$$
\eta_{carnot} = 1 - \frac{T_{1}}{T_{2}} =1-\frac{T_{1}}{T_{1}A} =1-\frac{1}{A}
$$
Dette giver følgende plot for carnot på y-aksen og A på x-aksen.
![[Pasted image 20250522150802.png]]


**e)**
Den samlede funktionsplot med $\eta_{carnot} - \eta$ på y-aksen og A på x-aksen bliver:
![[Pasted image 20250522150848.png|400]]
Det ses dermed at for at optimere systemet skal A gøres så stor som muligt eller gå mod nul. Tages dette til ekstremen ses:
![[Pasted image 20250522151058.png|400]]
Og dermed vil $\eta \to 1$.


### Opgave 2
**a)**
Systemets mulige energitilstande identificeres:
$E_{i} \in$ {$-E_{0},0,0,E_{0}$}. Dette giver følgende tilstandssum:
$$
Z = e^{E_{0}\beta}+e^{0}+e^{0}+e^{-E_{0}\beta}=2+e^{E_{0}\beta}+e^{-E_{0}\beta}
$$

Alternativt:
$$
\boxed{Z = 2+2\cosh(E_{0}\beta)=2+2\cosh\left( \frac{E_{0}}{k_{B}T} \right)}
$$

**b)**
Boltzmann fordelingen benyttes:
$$
p(0)=\frac{1}{4} =\frac{2\cdot e^{-0\beta}}{Z}=\frac{2}{2+e^{E_{0}\beta}+e^{-E_{0}\beta}}
$$
Dermed skal:
$$
\begin{align}
e^{E_{0}\beta}+e^{-E_{0}\beta} =6 \\
e^{\frac{E_{0}}{k_{B}T}}+e^{-\frac{E_{0}}{k_{B}T}}=6
\end{align}
$$

Alternativt:
$$
\frac{2}{2+2\cosh(E_{0}\beta)} =\frac{1}{1+\cosh(E_{0}\beta)} = \frac{1}{4} \implies \cosh(E_{0}\beta)=3 \leftrightarrow \frac{\cosh ^{-1}(3)}{E_{0}}=\frac{1}{k_{B}T}
$$
$$
\frac{\cosh ^{-1}(3)}{E_{0}}=\frac{1}{k_{B}T} \leftrightarrow T =\frac{E_{0}}{\cosh ^{-1}(3)k_{B}}=0.57 \frac{E_{0}}{k_{B}}
$$



**c)**
Af table 20.1 fra kursus bogen fås følgende formel:
$$
U = - \frac{\mathrm{d}\ln Z}{\mathrm{d}\beta}
$$
tælleren observeres:
$$
\ln(Z) = \ln(2+e^{E_{0}\beta}+e^{-E_{0}\beta})
$$
Dermed bliver:
$$
U =- \frac{\mathrm{d}\ln(2+e^{E_{0}\beta}+e^{-E_{0}\beta})}{\mathrm{d}\beta} = \frac{E_{0}e^{-E_{0}\beta}-E_{0}e^{E_{0}\beta}}{2+e^{E_{0}\beta}+e^{-E_{0}\beta}} =E_{0}\frac{e^{-E_{0}\beta}-e^{E_{0}\beta}}{2+e^{E_{0}\beta}+e^{-E_{0}\beta}} 
$$
$$
U= E_{0}\frac{-2\sinh(E_{0}\beta)}{2+2\cosh(E_{0}\beta)}=E_{0}\frac{-\sinh(E_{0}\beta)}{1+\cosh(E_{0}\beta)}
$$
Alterantivt:
$$
\boxed{U= -\frac{\ln(2+2 \cosh(E_{0}\beta))}{\mathrm{d}\beta} = -\frac{E_{0}\sinh(E_{0}\beta)}{1+\cosh(E_{0}\beta)}}
$$
Fra samme tabel fås:
$$
\begin{align}

S = \frac{U-F}{T} \\
F =-k_{B}T\ln Z =-k_{B}T\ln(2+2 \cosh(E_{0}\beta))
\end{align}
$$
Alternativt:
$$
S =k_{B}\ln Z+k_{B}T\left( \frac{\partial Z}{\partial T} \right)
$$
Differentialet løses med maple hvilket giver:
$$
\begin{align}
S=k_{B}\ln(2+2 \cosh\left( \frac{E_{0}}{k_{B}T} \right)+k_{B}T\left(  \frac{-2\frac{E_{0}}{k_{B}}\sinh\left( \frac{E_{0}}{k_{B}T} \right)}{T^{2}} \right) \\
S=k_{B}\ln[2+2 \cosh\left( \frac{E_{0}}{k_{B}T} \right)]- \frac{2E_{0}\sinh\left( \frac{E_{0}}{k_{B}T} \right)}{T}
\end{align}
$$


**d)**
Fra samme skema fås:
$$
F=k_{B}T \ln(Z)=k_{B}T\ln(2+2\cosh(E_{0}\beta))
$$
**e)**
vi husker at:
$$
Z=2+2\cosh\left( \frac{E_{0}}{k_{B}T} \right)=2+e^{\frac{E_{0}}{k_{B}T}}+e^{\frac{-E_{0}}{k_{B}T}}
$$
Hvis $T \to \infty$ vil $Z\to 2+e^{\frac{E_{0}}{k_{B} \infty}}+e^{\frac{-E_{0}}{k_{B}\infty}} = 4$
Dermed vil Z gå mod en konstant.

I dette tilfælde får vi af ovenstående formel:
$$
S =k_{B}\ln(4) +k_{B}T\left( \frac{\partial 2}{\partial T} \right)=k_{B}\ln 4
$$

VI har at:
$$
C_{V}=\frac{\partial U}{\partial T} =  \frac{\partial \frac{-\mathrm{d}\ln(4)}{\mathrm{d}\beta}}{\partial T} = 0
$$
Vi ser at ved høje temperaturer vil alle energi tilstande have den samme sandsynlighed idet alle led i tilstandssummen vil være på formen: $e^{0}=1$, deraf vil vi forvente at energien vil blive fordelt ligeligt på alle energitilstande og dermed giver det ligeså mening at entropien vil være konstant idet energien ikke kan fordele sig yderligere. Varmekapaciteten i denne ekstrem går mod nul, hvilket giver mening idet grænsetilfældet ikke tillader en ændring i temperaturen da den allerde er uendelig.


### Opgave 3
**a)**
Følgende formel for arbejde vides:
$$
W =\int F\mathrm{dx}
$$
Dette bliver i vores scenarie:
$$
W=\int-k_{f}\theta\mathrm{d} \theta=-k_{f}\left[ \frac{1}{2}\theta^{2} \right]=-\frac{k_{f}}{2}\theta^{2}
$$
Idet fortegnet udelukkende angiver hvilket retning energien krydser system grænsen, vil ovenstående tilsvare at energien i fjederen vil være:
$$
E_{fjeder} = \frac{k_{f}}{2}\theta^{2}
$$
**b)**
Vi får oplyst at:
$$
\langle \theta \rangle^{2}=4.178\cdot 10^{-6} 
$$

Det vides fra [[Equipartition theorem]] at:
$$
\langle E \rangle =f \frac{k_{B}T}{2}
$$
Hvor f er antallet af friheds grader, hvilket i dette tilfælde er 1 da systemet kun kan bevæge sig i $\theta$ retningen.

Dermed fås:
$$
\begin{align}

\langle E \rangle =\frac{k_{f}}{2}\langle \theta \rangle ^{2} \\
\langle E \rangle =\frac{k_{B}T}{2} \\
\frac{k_{B}T}{2} = \frac{k_{f}}{2}\langle \theta \rangle ^{2} \\
k_{B}=\frac{k_{f}}{T}\langle \theta \rangle ^{2}
\end{align}
$$
Hvilket bliver:
$$
k_{B} =1.4164\cdot 10^{-23}
$$
Vi sammenligner med værdien angivet i bogen i appendix A:
$$
k_{B,bog}=1.3807\cdot 10^{-23}
$$

$$
\frac{k_{B}}{k_{B,bog}} =102.59\%
$$
Kappler var derfor kun $2.59\%$ ved siden af den moderne værdi.

