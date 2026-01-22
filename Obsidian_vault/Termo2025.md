### Opg1
**a)**
Boltzmann-fordelingen knytter en sandsynlighed til et energi niveau. I konteksten af et tyngdefelt ved en planet, vil energien være knyttet til en kontinuer positions variabel. Dermed vil boltzmann-fordelingen kunne knytte en sandsynlighed med en position i et tyngdefelt. 
Af side 39 i kursus bogen (B.B) får vi dermed at:
$$
p(z) \propto e^{-mgz\beta}
$$
Idet molekyle tætheden vil være proportienel med ovenstående boltzmanfaktor kan vi får at:
$$
\rho(z) = \rho_{0}e^{-mgz\beta}
$$

**b)**

Antallet af partikler i en given afstand vil være:
$$
\int\rho(z)\cdot V(z)\mathrm{dz}
$$
hvor
$$
V_{jord}=\frac{4}{3}r^{3}\pi
$$
$$
V_{atmos+jord} = \frac{4}{3}(r+h)^{3}\pi
$$
$$
V_{atmos}=\frac{4}{3}(r+h)^{3}\pi-\frac{4}{3}r^{3}\pi
$$
Hvor h er højden af atmosfæren.
Denne kan ligeså findes igennem boltzmann faktoren for en partikel i tyngdefeltet. Dette er blevet gjort i tavlenote 2 angående blotzmannfordelingen og, på trods af forskellen i konstanter vil den estimerede højde derfra på 10$\mathrm{km}$ godtages som et fint estimat.
Fra kursus bogen vides at $r=6.378\cdot 10^{6}\mathrm{m}$
Dermed bliver:
$$
N=\int_{0}^{10000\mathrm{m}} \rho_{0}e^{-mgz/k_{B}T}\cdot\left( \frac{4 \pi}{3}(6.378\cdot 10^{6}\mathrm{m}+z)^{3} -\frac{4\pi}{3}(6.378\cdot 10^{6}\mathrm{m})^{3}\right) \mathrm{d}z
$$
Dette giver os er resultat på: $N=\rho_{0} \cdot7.67\cdot 10^{21}$. Det ses her at for at kunne estimere selve antallet påkræves $\rho_{0}$ men at størrelses ordenen vil synes at pass idet, $\rho_{0}$ ligeså vil være et tal i størrelses ordenen af avogadros konstant. 

**c)**
### Opg2
**a)**
Idet der angives at opvarmningen sker ved konstant tryk kan den givne varme kapacitet anvendes.
Det vides derudover at:
$$
\Delta Q=Q_{f}-Q_{i}
$$
hvor:
$$
\begin{align}
Q_{final}=C_{p}\cdot T_{f} \cdot M\\
Q_{i}=C_{P}\cdot T_{i}\cdot M
\end{align}
$$
Dermed:
$$
\Delta Q=V\cdot\rho \cdot C_{p}(T_{f}-T_{i})
$$
Som bliver:
$$
\begin{align}

\Delta Q=0.5\mathrm{L}\cdot 1\mathrm{\frac{kg}{m^{3}}}\cdot1 \mathrm{\frac{J}{gK}}(37\mathrm{C}^{\circ}-20\mathrm{C}^{\circ}) =0.0005\mathrm{kg}\cdot 1 \mathrm{\frac{J}{gK}} (17\mathrm{K})=0.5\mathrm{\frac{J}{K}}\cdot 17 \mathrm{K} \\
\boxed{\Delta Q = 8.5\mathrm{J}}
\end{align}
$$
Dermed er mængden af varme som kroppen tilføjer luften $8.5\mathrm{J}$.
Hvis fortegnet skal passe med retningen hvor energien krydser systemgrænsen vil:
$$
\Delta Q =-8.5\mathrm{J}
$$
jævnfør side 111. i kursusbogen (B.B) angående fortegns konventioner.

**b)**
Et pV-diagram tegnes for bedre at kunne visualizere processen:
![[Termo2025 2025-05-27 10.06.06.excalidraw]]
Processen fra 1 til 2 er indåndingen og fra 3 til 4 er udåndingen.
Vi ser altså at de er to isobare procesor hvor deres indbyrdes trykforskel er:
$$
2\cdot 10^{4}\mathrm{Pa}
$$
Springet i trykforskel forsages af vores antagelser omkring konstant tryk under processen i kombination med trykforskellen mellem ind, ud-ånding og atmosfæren.

For isobare processer vides det fra tavlenoterne angående idealgas processer samt termodynamikkens første lov at:
$$
\begin{align}
\Delta W = \int_{V_{i}}^{V_{f}}-p\mathrm{d}V=-p[V]_{V_{i}}^{V_{f}} =-p(V_{f}-V_{i})=-p\cdot \Delta V
\end{align}
$$
Vi har fra opgave beskrivelsen at et ånderæt tilsvarer $0.5 \mathrm{L}$ dermed vil $\Delta V=\pm0.5\mathrm{L}$. Det vides fra maple's enheds konvertering at atmosfærisk tryk er $1 \mathrm{atm}=101325 \mathrm{Pa}=10.1325\cdot 10^{4}\mathrm{Pa}$
Dermed er:
$$
\begin{align}

\Delta W_{12} =(10.1325\cdot 10 ^{4}\mathrm{Pa}-10^{4}\mathrm{Pa})\cdot (-0.5L) =-45.66\mathrm{J} \\
\Delta W_{34} = (10.1325\cdot 10 ^{4}\mathrm{Pa}+10^{4}\mathrm{Pa})\cdot 0.5L=55.66\mathrm{J} 
\end{align}
$$
Dermed er
$$
\begin{align}

\Delta W =55.66\mathrm{J}+(-45.66\mathrm{J})=10\mathrm{J} \\
\boxed{\Delta W=10\mathrm{J}}
\end{align}
$$
**c)**
Fra tavlenoterne angående varmemaskiner er virkningsgraden definere som:
$$
\eta= 1- \frac{Q_{ud}}{Q_{ind}}
$$
Samt carnot effektiviteten som:
$$
\eta_{carnot}=1-\frac{T_{us}}{T_{ind}}
$$
Hvis åndedrætte sættes til at køre i omvendt retning vil temperaturen af luften der komme ind i maskinen dermed være $37\mathrm{C^\circ}$ og luften der forlader være: $20\mathrm{C^{\circ}}$.  Vi ser dermed at:
$$
\begin{align}

Q_{ind} = C_{p}\cdot \rho\cdot V\cdot T_{ind} =0.5\mathrm{L}\cdot 1\mathrm{\frac{kg}{m^{3}}}\cdot1 \mathrm{\frac{J}{gK}} (37+273)\mathrm{K}  = 155 \mathrm{J}\\
Q_{ud} =C_{p}\cdot \rho\cdot V\cdot T_{ud} =0.5\mathrm{L}\cdot 1\mathrm{\frac{kg}{m^{3}}}\cdot1 \mathrm{\frac{J}{gK}} (20+273)\mathrm{K} =146 J
\end{align}
$$
(Det antages at det  absolutte nulpunkt er $-273\mathrm{C^{\circ}}$)

Dermed fås:
$$
\eta=1-\frac{146\mathrm{J}}{155\mathrm{J}}=\frac{9}{155}\approx 0.058=5.8\%
$$
Carnot effektiviteten derimod er:
$$
\eta_{carnot}=1-\frac{20\mathrm{C^{\circ}}}{37\mathrm{C^{\circ}}}=\frac{17}{37}\approx 0.459 =45.9\%
$$
Vi ser altså at maskinen ikke overskrider carnot effektiviten og dermed ikke bryder termodynamikkens 2. lov. 

Alternativt observerer vi dog at hvis arbejdet istedet for varmen benyttes til at finde effektiviteten:
$$
\eta=\frac{W}{Q_{ind}} = \frac{10}{155} \neq \frac{9}{155}
$$
Dermed har vi altså at følgende:
$$
W\neq Q_{ind}-Q_{ud}
$$
Hvilket vi burde havde set.
En forklaring på dette kunne være en misvisende varmekapacitet, der dermed har forsaget manglen på overensstemmelse idet, varmekapaciteten blev benyttet til at bestemme varmen, hvorimod tryk og volumen blev benyttet til at finde arbejdet.

### Opg3
**a)**
Af definitionen for tilstandsummen:
$$
Z = \sum_{i}e^{-E_{i}\beta}
$$
Fås dermed:
$$
Z=\sum_{k=0}^{N-1}e^{-\alpha k \beta}=\sum_{k=0}^{N-1}(e^{-\alpha  \beta})^{k}
$$
Her kan lign. 4 i appendix B fra kursus bogen (B.B) anvendes, hvilket giver:
$$
Z=\frac{1-(e^{-\alpha  \beta})^{N}}{1-e^{-\alpha  \beta}} =\frac{1-e^{-\alpha  \beta N}}{1-e^{-\alpha \beta}} 
$$


**b)**
For at tydeliggøre forskellen på variablen $k$ og den vilkårlige antaget værdi som opgave efterspørger kalder jeg nu fremover den antagne værdi for $k_{1}$
Af boltzmann-fordelingenen:
$$
p(E_{i})=\frac{e^{-E_{i}\beta}}{Z}
$$
Fås:
$$
\begin{align}
p(k_{1}) =\frac{e^{-\alpha k_{1}\beta}}{\frac{1-e^{-\alpha  \beta N}}{1-e^{-\alpha \beta}}} =\frac{e^{-\alpha k_{1}\beta}(1-e^{-\alpha \beta})}{1-e^{-\alpha  \beta N}} = \frac{e^{-\alpha \beta k_{1}}-e^{-\alpha \beta k_{1}}e^{-\alpha \beta}}{1-e^{-\alpha \beta N}} 

\end{align}
$$

hvor $\beta=\frac{1}{k_{B}T}$. 




**c)**
Vi har af definition for gennemsnit (eller forventnings værdi) at:
$$
\langle k \rangle =\sum_{k=0}^{N-1}k\cdot p(k)=\sum_{k=0}^{N-1}k\cdot\frac{e^{-\alpha \beta k}-e^{-\alpha \beta k}e^{-\alpha \beta}}{1-e^{-\alpha \beta N}}
$$
For $T \to 0$ vil $\beta=\frac{1}{k_{B}T} \to \infty$. I dette tilfælde vil de eksponentielle led gå mod nul idet $e^{-\infty}=0$. Dermed vil $\langle k \rangle \to 0$.

For $T\to \infty$ vil $\beta \to 0$. Dermed vil alle de eksponentielle led gå mod 1. Dermed vil:
$$
\sum_{k=0}^{N-1}k\cdot\frac{e^{-\alpha \beta k}-e^{-\alpha \beta k}e^{-\alpha \beta}}{1-e^{-\alpha \beta N}} \to\sum_{k=0}^{N-1}k\cdot \frac{1-1\cdot 1}{1-1}
$$
Her ses det at der skal divideres med nul. Dette er dog ikke definieret for division.
Dette ville indikere at tilstandsummen skal yderelige omskrives for at kunne undgå at have eksponentielle led med beta i eksponenten. 

**d)**
Vi ser at idet energien afhænger at kvaderet led kan ligefordelingen benyttes (equiparition theorem):
$$
\langle E \rangle =f \frac{k_{B}T}{2}
$$
Hvor f er antallet af frihedsgrader som i dette tilfælde er 1, idet der kun er en enkelt diminsionel variabel $x$. Dette giver dermed:
$$
\langle \epsilon_{x} \rangle =\frac{k_{B}T}{2}
$$
Vi kan herefter benyttes:
$$
\begin{align}
\langle \epsilon_{x} \rangle =\gamma \langle x \rangle ^{2} \\
\langle x \rangle =\sqrt{ \frac{\left\langle  \epsilon_{x}  \right\rangle}{\gamma} } \\
\boxed{\langle x \rangle =\sqrt{ \frac{k_{B}T}{2\gamma} }}
\end{align}
$$
Af ovenstående kan vi se at idet alle værdier inde i kvadrat rode altid vil være positive er der ikke behov for ydereligere definitions begrænsninger, samt at dette kunne være en indikation af et korrekt resutlat.

For $T\to \infty$ vil $\langle x \rangle \to \infty$ og for $T\to 0$ vil $\langle x \rangle \to 0$.
Grundet den manglende definition for væksten af T i ovenstående kan jeg desværre ikke sammenligne de to's hastigheder men vi kan dog stadig se at de begge tendenserer mod en placering på 0 ved lave termperaturer hvilket er det af teorien forventet.



