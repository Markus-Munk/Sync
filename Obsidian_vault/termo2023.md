### Opg 1
**a)**
Vi observerer at processen er en såkaldt "Joule expansion".
Her ses det at idet systemet er termisk isoleret, samt at masse ikke kan krydse systemgrænsen vil: $\mathrm{d}U=0$
Dermed vil lign. 14.18 give os:
$$
T\mathrm{d}S=p\mathrm{d}V < = > \mathrm{d}S=\frac{p}{T}\mathrm{d}V
$$
Vi kan herefter finde at:
$$
\Delta S=\int_{start}^{slut}\mathrm{d}S=\int_{V_{1}}^{2V_{1}} \frac{p}{T} \mathrm{d}V
$$

Hvilket af ideal gasloven giver os:
$$
\Delta S=\int_{V_{1}}^{2V_{1}} \frac{nk_{B}N_{A}}{V}\mathrm{d}V
$$
idet n=1:
$$
\begin{align}
\Delta S =k_{B}N_{A}\int_{V_{1}}^{2V_{1}} \frac{1}{V}\mathrm{d}V \\
=k_{B}N_{A}\ln\left( \frac{2V_{1}}{V_{1}} \right) \\
\Delta S=k_{B}N_{A}\ln(2)
\end{align}
$$
Dermed ses at vi har opnået det ønskede resultat.
**b)**
Det antages at kamerene ikke tilføjes i sekvens men at alle $N-1$ kamre tilføjes samtidigt.
Dette medfører at den anvendte teori i ovenstående stadig vil gøre sig gældende.
Dermed:
$$
\Delta S=\int_{start}^{slut}\mathrm{d}S=\int_{V_{1}}^{NV_{1}} \frac{p}{T} \mathrm{d}V
$$
Hvilket med idealgasloven kan skrives som:
$$
\begin{align}
\Delta S=\int_{V_{1}}^{NV_{1}} \frac{nk_{B}N_{A}}{V}\mathrm{d}V=\int_{V_{1}}^{NV_{1}} \frac{k_{B}N_{A}}{V}\mathrm{d}V \\
=k_{B}N_{A}\int_{V_{1}}^{NV_{1}}\frac{1}{V}\mathrm{d}V = k_{B}N_{A}\ln\left( \frac{NV_{1}}{V_{1}} \right)=k_{B}N_{A}\ln(N)
\end{align}
$$
Altså dermed er:
$$
\boxed{\Delta S_{N}=k_{B}N_{A}\ln(N)}
$$
Fra den statistik baserede definition af entropi på side 147 lign. 14.36 ses at:
$$
S = k_{B}\ln(\Omega)
$$
Dette giver dermed:
$$
\Delta S=k_{B}\ln\left( \frac{\Omega_{2}}{\Omega_{1}} \right)
$$
Det ses altså at det funde resultat minder enormt meget of den fundet i opgaven. Det ses endda at:
$$
\Delta S_{N}=k_{B}N_{A}\ln(N)=k_{B}\ln(N^{N_{A}})
$$
Hvor det kan forventes at avrigrados konstant vil bringe udtrykket inde i $\ln$ funktionen i samme størrelses orden som det af bogens statistiske definition. 
Hvis det resultat som jeg har fundet er korrekt giver det endda:
$$
N^{N_{A}}=\frac{\Omega_{2}}{\Omega_{1}} < = >N^{N_{A}}\Omega_{1}=\Omega_{2}
$$
Det ses altså at ændringen i entropi er direkte forbundet med antallet af mikro-tilstande før og efter den irreversible processes.


### Opg 2
**a)**
En tydelig kandidat er carnot processen, som består af en cyklus af:
Isoterm udvidelse ($1\to 2$), adiabat udvidelse($2\to 3$), isoterm kompression ($3 \to 4$), adiabtat kompression($4 \to 1$).
pV-diagram:
![[termo2023 2025-05-25 12.17.07.excalidraw]]
For Isoterme processer vides følgende fra tavlenoterne:
$$
\begin{align}
\Delta T = 0 \implies \Delta U=0 \\
\Delta Q = \int_{V_{i}}^{V_{f}}p\mathrm{d}V \\
\text{Ideal gas loven indsættes:} \\
\Delta Q = Nk_{B}T\int \mathrm{d}V=Nk_{B}T\ln\left( \frac{V_{f}}{V_{i}} \right) 
\end{align}
$$


Dettte anvendes på de to isotermale processer som giver os:
$$
\begin{align}
0<\Delta Q_{12} = Nk_{B}T_{1}\ln\left( \frac{V_{2}}{V_{1}} \right) \\
0>\Delta Q_{34} =Nk_{B}T_{2}\ln\left( \frac{V_{4}}{V_{3}} \right)
\end{align}
$$
Hvor ulighederne stammer fra indholdet af $\ln$ funktionen som enten bliver større eller mindre end 1, og dermed ændrer fortegnet af funktionsværdien.

For de adiabate processer vides fra definitionen af adiabat:
$$
\Delta Q=0
$$
Dermed:
$$
\begin{align}
\Delta Q_{23}=0 \\
\Delta Q_{41}=0
\end{align}
$$
**b)**
Carnot effektivitetens definition kendes fra tavlenoterne som:
$$
\eta_{carnot} = 1-\frac{T_{ud}}{T_{ind}}
$$
Dermed bliver af opgavens definition af reservoirene:
$$
\eta=1 -\frac{T_{2}}{T_{1}}
$$
**c)**
Vi definere følgende irreversible process:
![[termo2023 2025-05-25 14.44.16.excalidraw]]
($1 \to 2$): Joule ekspansion 
hvor $\Delta Q=0$ af definitionen i bogen.

($2 \to 3$): Af tavlenoter fås for ischor process:
$\Delta Q=C_{V}(T_{f}-T_{i})$ 
($3 \to 4$): isoterm kompression
$0>\Delta Q=Nk_{B}T_{2}\ln\left( \frac{V_{4}}{V_{3}} \right)$
($4 \to 1$) adiabat kompression
$\Delta Q=0$
Her vides det dermed fra lign. 14.9 fra kursus bogen at:
$$
\mathrm{d}S>0
$$



### Opg 3
**a)**
Vi har følgende mulige energi tilstande: $E_{i} \in$ {$0,\Delta 1,\Delta 1+\Delta 2$}. Dette giver dermed af definitionen af tilstadsummen:
$$
Z = \sum_{i}e^{-E_{i}\beta}
$$
at vi får:
$$
Z = e^{0}+e^{-\Delta 1 \beta}+e^{-(\Delta 1 +\Delta 2)\beta} =1+e^{-\Delta 1 \beta}+e^{-(\Delta 1 +\Delta 2)\beta}
$$
Som er det ønskede resultat.
**b)**
Det vides at sænke temperaturen vil resultere i en større sandsynlighed for lave energi stadier. Dermed er vi interesseret i grænsen hvor $p_{qbit}=99\%$ hvor temperaturen kan være grænsen eller lavere for at opnå uligheden $p_{qbit} \geq 99\%$.
boltzmann fordelingen:
$$
p(E_{i})=\frac{e^{-E_{i}\beta}}{Z}
$$
Giver os:
$$
\begin{align}

p_{qbit}=0.99=\frac{e^{0}+e^{-\Delta 1 \beta}}{1+e^{-\Delta 1 \beta}+e^{-(\Delta 1 +\Delta 2)\beta}}=\frac{1+e^{-\Delta 1 \beta}}{1+e^{-\Delta 1 \beta}+e^{-(\Delta 1 +\Delta 2)\beta}}  \\
0.99=\frac{1+e^{\frac{-\Delta 1}{k_{B}T}}}{1+e^{\frac{-\Delta 1 }{k_{B}T}}+e^{\frac{-3\Delta 1}{k_{B}T}}}
\end{align}
$$
Dette indsættes i maple og isoleres for temperaturen, hvilket giver:
$$
T =\frac{0.6838837589 \Delta 1}{k_{B}}
$$
Som med indsatte værdier bliver:
$$
T= \frac{0.6838837589\cdot 5\mathrm{GHz\cdot (1.05\cdot 10^{-34})\mathrm{J}\cdot \mathrm{s}}}{1.3807\cdot 10^{-23} \mathrm{J}\cdot \mathrm{K^{-1}}} =0.026\mathrm{K}
$$
Dermed skal temperaturen minimum være 0.025 kelvin for at sikre at $p_{qbit}\geq 99\%$. 

**c)**
Det ses at idet $\delta k$ leddet er sat i anden, hvor $\delta$ er en positiv konstant, kan det betrates som en form for diskret, andengradsfunktion. Med dette i mente skabes følgende skitse:
![[termo2023 2025-05-25 12.58.49.excalidraw]]
Hvor energien kan findes med angivne formel i opgave beskrivelse baseret på konstanterne og k-værdierne.

**d)**
Det antages at der med $p_{k}$ og $p_{k+1}$ menes at k antager *en* vilkårlig værdi af k fra den definitionsmængde. Denne kaldes fra nu af $k_{0}$ for at kunne kende forskel fra variablen og den vilkårlige værdi som antages. 
Deruderover antages at $p_{k} := p(E=E'(k_{0}))$ og ligeså for $k+1$. 
altså $k_{0}+1$ & $p_{k+1}:=p(E=E'(k_{0}+1))$
Disse kaldes dermed frem over: $p_{k_{0}}$ og $p_{k_{0}+1}$

Vi har fra definitionen af tilstandsummen at:
$$
\begin{align}
Z_{an}=\sum_{k=0}^{k_{0}} e^{-(\varepsilon k+ \delta k^{2})\beta}  \\
=\sum_{k=0}^{k_{0}}e^{-\varepsilon \beta k-\delta \beta k^{2}} =\sum_{k=0}^{k_{0}}e^{-\varepsilon \beta k}e^{-\delta \beta k^{2}}
\end{align}
$$
Dermed bliver af boltmann fordelingen:
$$
\begin{align}

p_{k_{0}}=\frac{e^{-\varepsilon \beta k_{0}}e^{-\delta \beta k_{0}^{2}}}{\sum_{k=0}^{\infty}e^{-\varepsilon \beta k}e^{-\delta \beta k^{2}}} \\
p_{k_{0}+1}=\frac{e^{-\varepsilon \beta k_{0}+1}e^{-\delta \beta (k_{0}+1)^{2}}}{\sum_{k=0}^{\infty}e^{-\varepsilon \beta k}e^{-\delta \beta k^{2}}} 
\end{align}
$$
Dette skrives som:
$$
\begin{align}
p_{k_{0}}=\frac{e^{-\varepsilon \beta k_{0}}e^{-\delta \beta k_{0}^{2}}}{Z_{an}} \\
p_{k_{0}+1}=\frac{e^{-\varepsilon \beta (k_{0}+1)}e^{-\delta \beta (k_{0}+1)^{2}}}{Z_{an}} = \frac{e^{-\varepsilon \beta k_{0}-\varepsilon \beta}e^{-\delta \beta(k_{0}^{2}+1+2k_{0})}}{Z_{an}}  \\
=\frac{e^{-\varepsilon \beta k_{0}-\varepsilon \beta}  
e^{-\delta \beta k_{0}^{2}}e^{-\delta \beta}e^{-\delta \beta2k_{0}}}{Z_{an}}
\end{align}
$$
Dette giver dermed:
$$
\begin{align}
\frac{p_{k_{0}+1}}{p_{k}}= \frac{\frac{e^{-\varepsilon \beta k_{0}-\varepsilon \beta}  e^{-\delta \beta k_{0}^{2}}e^{-\delta \beta}e^{-\delta \beta2k_{0}}}{Z_{an}}}{\frac{e^{-\varepsilon \beta k_{0}}e^{-\delta \beta k_{0}^{2}}}{Z_{an}}} = \frac{e^{-\varepsilon \beta k_{0}-\varepsilon \beta}  
\cancel{e^{-\delta \beta k_{0}^{2}}}e^{-\delta \beta}e^{-\delta \beta2k_{0}}}
{e^{-\varepsilon \beta k_{0}}\cancel{e^{-\delta \beta k_{0}^{2}}}} \\
=\frac{e^{\cancel{-\varepsilon \beta k_{0}}-\varepsilon \beta}  
e^{-\delta \beta}e^{-\delta \beta2k_{0}}}
{\cancel{e^{-\varepsilon \beta k_{0}}}}=\frac{e^{-\varepsilon \beta}  
e^{-\delta \beta}e^{-\delta \beta2k_{0}}}
{1} =e^{-\varepsilon \beta}  
e^{-\delta \beta}e^{-\delta \beta2k_{0}}=e^{-\beta(\varepsilon+\delta +2\delta k_{0})}
\end{align}
$$

Det ses at energien i den anharmoniske passer ind i ligefordelings teoremmet (Equipartition theorem) og vi får dermed af tavenoterne deraf at:
$$
\langle E \rangle =f\frac{k_{B}T}{2}
$$
Hvor $f$ er antallet af frihedsgrader hvilket i vores eksempel vil være 1, idet der kun er en enkelt variabel, nemlig k.
Dette giver os:
$$
\langle E \rangle _{an} = \frac{k_{B}T}{2}
$$
Hvor følgende er givet af opgave besrivelsen:
$$
\langle E \rangle _{ho} =\frac{\varepsilon}{e^{\beta\varepsilon}-1}
$$





