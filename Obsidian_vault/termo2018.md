I følgende besvarelse angiver: $\bar{\mathrm{d}}$  et in-eksakt differentiale, idet bogens notation ikke kan anvendes i mit skrive program:( 

### Opgave 1
**a)**
Fra tabel 20.1 fra kursus bogen giver følgende formler:
$$
\begin{align}
F = -k_{B}T\ln Z \\
p = -\left( \frac{\partial F}{\partial V} \right)_{T}
\end{align}
$$
Dette giver følgende:
$$
\begin{align}
\boxed{F = -k_{B}T\ln(AV^{a}T^{b}) = -k_{B}T(\ln A+a\ln V+b\ln T)} \\
\end{align}
$$
samt:
$$
\boxed{p = -\frac{k_{B}Ta}{V}}
$$
**b)**
Samme tabel giver:
$$
S = -\left( \frac{\partial F}{\partial T} \right)_{V}
$$
som bliver:
$$
\boxed{S = -k_{B}\ln A-k_{B}a\ln V-k_{B}b(\ln T+1)}
$$
Samme tabel giver følgende formel:
$$
S = \frac{U-F}{T} < = >U =ST-F
$$
Dermed bliver:
$$
\begin{align}
U =  [-k_{B}\ln A-k_{B}a\ln V-k_{B}b(\ln T+1)]\cdot T-[-k_{B}T(\ln A+a\ln V+b\ln T) ]  \\
=-k_{B}T\ln A-k_{B}Ta\ln V-k_{B}Tb\ln T-k_{B}Tb +k_{B}T\ln A-a\ln V-b\ln T \\
=-k_{B}Ta\ln V-k_{B}Tb\ln T-k_{B}Tb -a\ln V-b\ln T \\
a(-k_{B}T\ln V-\ln V)+b(-k_{B}T\ln T-k_{B}T-\ln T) \\
b(-k_{B}T\ln T-k_{B}T-\ln T)-a\ln V(k_{B}T+1)
\end{align}
$$
Dermed er:
$$
\boxed{U=b(-k_{B}T\ln T-k_{B}T-\ln T)-a\ln V(k_{B}T+1)}
$$
### Opgave 2
**a)**
Af formlen for tilstandsummen fra kursus bogen fås:
$$
Z_{1} = e^{\epsilon \beta}+e^{0}+e^{-\epsilon \beta}
$$
**b)**
For to skelnelige partikler fås:
![[termo2018 2025-05-24 11.19.50.excalidraw]]
$$
\boxed{Z_{2,s} =e^{2\epsilon\beta}+2e^{\epsilon \beta}+3e^{0}+2e^{-\epsilon \beta}+e^{-2\epsilon \beta}}
$$
For det uskelnelige system bliver dette:
$$
\boxed{Z_{2,us}=e^{2\epsilon \beta}+e^{\epsilon \beta}+2e^{0}+e^{-\epsilon \beta}+e^{-2\epsilon \beta}}
$$
**c)**
Af tabel 20.1 fra bogen fås:
$$
F = -k_{B}T\ln Z 
$$
Hvilket dermed bliver:
$$
\begin{align}

F_{s} = -k_{B}T\ln(e^{2\epsilon\beta}+2e^{\epsilon \beta}+3e^{0}+2e^{-\epsilon \beta}+e^{-2\epsilon \beta}) \\
F_{us}=-k_{B}T\ln(e^{2\epsilon \beta}+e^{\epsilon \beta}+2e^{0}+e^{-\epsilon \beta}+e^{-2\epsilon \beta})
\end{align}
$$
Af samme tabel fås derefter:
$$
S = -\left( \frac{\partial F}{\partial T} \right)_{V}
$$
Hvilket dermed giver:
$$
\begin{align}

S_{s}=k_{B}\ln(Z_{2,s})=k_{B}\ln(e^{2\epsilon\beta}+2e^{\epsilon \beta}+3e^{0}+2e^{-\epsilon \beta}+e^{-2\epsilon \beta}) \\
S_{us} =k_{B}\ln(Z_{2,us})= k_{B}\ln(e^{2\epsilon \beta}+e^{\epsilon \beta}+2e^{0}+e^{-\epsilon \beta}+e^{-2\epsilon \beta})
\end{align}
$$
Hvis temperaturen  $T\to \infty$ vil $\beta\to 0$ dermed vil:
$$
\begin{align}

S_{s} \to k_{B}\ln9 \\
S_{us}\to k_{B}\ln 6
\end{align}
$$
Det ses altså her at systemerne vil gå mod konstante værdier for deres entropi. Idet entropi kun kan stige, samt at værdien er konstant kan det siges at være den største mulige entropi for systemerne. Det ses altså dermed at det skelnelige tilfælde vil resultere i en større entropi end det uskelnelige og dermed en øget grad af uorden.

### Opgave 3
Idet gassen udøver en kraft på proppen i form af gassen tryk vil der fra kraft strækning teoremmet for en variabel kraft, blot skulle integreres over strækning. Dog idet gassen tryk vil variere med volumen, kan der med fordel integreres over volumen, idet volumenet vil af geometriske bånd være bundet til strækningen. Dette er princippet der observeres for formel 11.9 side 111 i kursus bogen. Her angiver fortegnet hvilken retningen energien krydser system grænsen. Idet vi bliver anspurgt arbejdet som gassen udfører på proppen vil vi blot kunne sætte et positivt fortegn på for at måle arbejdet udført på proppen. (se afsnittet over lign. 11.7 side 111 for fortegns konventioner).
Dette giver:
$$
\begin{align}

\bar{\mathrm{d}}W = p\mathrm{d}V \\
\Delta W = \int \bar{\mathrm{d}} W =\int p\mathrm{d}V
\end{align}
$$
Grænserne her introduceres som start volumen og slut volumen af processen hvilket bliver før og efter stigningen $\Delta V$:
$$
\Delta W = \int_{V_{0}}^{V_{0}+\Delta V}p\mathrm{d}V
$$


**b)**
Idet opgaven angiver at systemet får tilføjet energi for at holde temperaturen konstant, antages det grundet termodynamikkens første lov, at der anspørges om arbejdet udført af gassen, og ikke arbejdet på proppen (omvendt fortegn).

AF ovenstående delopgave fås, sammen med ideal gas loven:
$$
\begin{align}
\Delta W= \int_{V_{0}}^{V_{0}+\Delta V}-p\mathrm{d}V=-\int_{V_{0}}^{V_{0}+\Delta V} \frac{nRT_{0}}{V}\mathrm{d}V  \\
\boxed{\Delta W= -nRT_{0}[\ln \lvert V \rvert ]_{V_{0}}^{V_{0}+\Delta V}= -nRT_{0}\ln\left( 1+\frac{\Delta V}{V_{0}} \right)}
\end{align}
$$
Hvor ovenstående kan gøres idet $T_{0}$ er konstant, $V_{0}<V_{0}+\Delta V$ og stofmængden $n$ angives som kendt på forhånd. Her ses det også at idet det indre af $\ln$ funktionen altid vil være større end 1 idet $\frac{\Delta V}{V_{0}}\geq 0$ vil udtrykket altid være negativt hvilket er i overensstemmelse med forventingen idet, arbejdet bliver udført af gassen på omgivelserne, og dermed bør være negativt.

**c)**
Af definitionen af adiabatisk processes: $\Delta Q=0$ fås af termodynamikkens første lov at:
$$
\Delta U=\Delta W
$$
Idet definitionen af varme kapacitet giver:
$$
\Delta U=\int \mathrm{d}U = \int C_{V}\mathrm{d}T
$$
Fra tavlenoterne vides:
$$
TV^{\gamma -1}=konstant
$$
Dermed kan følgende ligning opstilles:
$$
\begin{align}
T_{0}V_{0}^{\gamma-1}=T_{1}(V_{0}+\Delta V)^{\gamma-1} \\
T_{1}=\frac{T_{0}V_{0}^{\gamma-1}}{(V_{0}+\Delta V)^{\gamma-1}}
\end{align}
$$
Dette giver følgende integrale :
$$
\begin{align}
\Delta W=\int_{T_{0}}^{\frac{T_{0}V_{0}^{\gamma-1}}{(V_{0}+\Delta V)^{\gamma-1}}}C_{V}\mathrm{d}T=C_{V}\left(\frac{T_{0}V_{0}^{\gamma-1}}{(V_{0}+\Delta V)^{\gamma-1}}-T_{0}\right)= \\
\boxed{\Delta W=C_{V}T_{0}\left( \frac{V_{0}^{\gamma-1}}{(V_{0}+\Delta V)^{\gamma-1}} -1\right)}
\end{align}
$$
Her ses det at idet $0<V_{0}<V_{0}+\Delta V$ vil udtrykket inde i parentesen være negativt og dermed vil det samlede abejde af system være negativt, hvilket er i overensstemmelse med hvad der ville forventes af gassen, idet negativt arbejde angiver at systemet (gassen) udøver arbejde på sine omgivelser (proppen).
**d)**
For opgave b fås at $\frac{\Delta V}{V_{0}} \to 0$. Dermed vil:
$$
\begin{align}

\Delta W =-nRT_{0}\ln\left( 1+\frac{\Delta V}{V_{0}} \right) \to -nRT_{0}\ln( 1)=0 \\
\Delta W \to 0
\end{align}
$$
For opgave c) observeres at: $V_{0} +\Delta V \to V_{0}$, hvilket medfører at:
$$
\Delta W=C_{V}T_{0}\left( \frac{V_{0}^{\gamma-1}}{(V_{0}+\Delta V)^{\gamma-1}} -1\right) \to C_{V}T_{0}\left( \frac{V_{0}^{\gamma-1}}{V_{0}^{\gamma-1}} -1\right) =C_{V}T_{0}\cdot 0=0
$$
Begge observationer er altså dermed i overens stemmelse med hvad der af teorien i grænsetilfældet ville forventes, idet $\Delta V \to 0$ medfører at "strækningen" hvor kraften udøver sig over ligeså vil gå mod nul.
**e)**
Idet "strækningen" for de to processer er ens, kan denne faktor ignoreres for sammenligningen. Det ses dog at den isoterme process for tilføje varme for at kunne vedligeholde sin temperatur. Dette medfører at trykket vil være højere end den adiabatiske process hvor temperaturen vil falde og dermed vil trykket falde voldsommere end den isoterme. Dermed vil kraften og den samme "strækning" være største i den isoterme process hvilket medfører et større arbejde.
