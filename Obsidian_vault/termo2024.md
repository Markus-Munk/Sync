### Opgave 1
**a)**
Idet systemet observeres i termisk ligevægt med et reservoir med temperatur T kan vi anvende det kanoniske ensemble, samt boltzmann fordelingen og definitionen for tilstandsummen bliver dermed:
$$
Z = \sum_{i}e^{-E_{i}\beta}
$$
Dermed bliver tilstandsummen:
$$
Z=e^{0}+e^{-\epsilon \beta} = 1+e^{-\epsilon\beta}
$$

**b)**
Vi har fra tabel 20.1. i kursus bogen at:
$$
U=- \frac{\mathrm{d}\ln Z}{\mathrm{d}\beta}
$$
Dermed bliver:
$$
U=\frac{-\mathrm{d}}{\mathrm{d}\beta}[\ln(1+e^{-\epsilon\beta})]=-\frac{1}{1+e^{-\epsilon\beta}}(-\epsilon e^{-\epsilon\beta}) =\frac{\epsilon e^{-\epsilon\beta}}{1+e^{-\epsilon\beta}} =\frac{\epsilon}{e^{\epsilon\beta}+1}
$$
Dermed er det ønskede vist.

**c)**
Vi har at processen fra 1 til 2 er adiabatisk og dermed tilføres der ingen varme. 
Vi får igen igennem definitionen af tilstandsumen:
$$
U_{2} =\frac{-\mathrm{d}}{\mathrm{d}\beta_{2}}[\ln(1+e^{-\epsilon_{2}\beta_{2}})]=-\left( \frac{1}{1+e^{-\epsilon_{2}\beta_{2}}}\right)(-\epsilon_{2}e^{-\epsilon_{2}\beta_{2}})=\frac{\epsilon_{2}}{e^{\epsilon_{2}\beta_{2}}+1}
$$
For at det ønskede resultat kan lade sig gøre skal:
$$
\begin{align}
 e^{\epsilon_{2}\beta_{2}}=e^{\epsilon_{1}\beta_{1}}\\
\frac{\epsilon_{2}}{T_{2}}=\frac{\epsilon_{1}}{T_{1}} \\
\frac{T_{2}}{T_{1}}=\frac{\epsilon_{2}}{\epsilon_{1}}
\end{align}
$$
Det ses af tavlenoterne omkring idealgasprocceser at:
$$
\frac{T_{2}}{T_{1}}=\left( \frac{V_{2}}{V_{1}} \right)^{1-\gamma}
$$
Idet $\epsilon_{2}$ og $\epsilon_{1}$ begge afhænger volomenet på en uangivet måde, kan omskrivningen kun lade sig gøre såfremt:
$$
\frac{\epsilon_{2}}{\epsilon_{1}}=\left( \frac{V_{2}}{V_{1}} \right)^{1-\gamma}
$$
hvis dette er sand vil:
$$
e^{\epsilon_{2}\beta_{2}}=e^{\epsilon_{1}\beta_{1}}
$$
Dermed vil:
$$
U_{2}=\frac{\epsilon_{2}}{e^{\epsilon_{2}\beta_{2}}+1}=\frac{\epsilon_{2}}{e^{\epsilon_{1}\beta_{1}}+1}
$$

**d)**
Processerne der efterspørges identificeres til at være isochore processer (konstant volumen). Fra Tavlenoterne angående sådanne idealgas processer vides:
$$
\Delta Q=\Delta U
$$
Dermed bliver:
$$
\begin{align}

Q_{23}=U_{3}-U_{2} \\
Q_{41}=U_{1}-U_{4}
\end{align}
$$
Det vides at $V_{3}=V_{2}$ dermed må $\epsilon_{3}=\epsilon_{2}$. 
Vi fra samme process som i opgave c og b at:
$$
U_{3}=\frac{-\mathrm{d}}{\mathrm{d}\beta_{3}}[\ln(1+e^{-\epsilon_{3}\beta_{3}})]=\frac{-\mathrm{d}}{\mathrm{d}\beta_{3}}[\ln(1+e^{-\epsilon_{2}\beta_{3}})]=\frac{\epsilon_{2}}{e^{\epsilon_{2}\beta_{3}}+1}
$$
Da $U_{2}$ kendes på forhånd findes:
$$
Q_{23} =\frac{\epsilon_{2}}{e^{\epsilon_{2}\beta_{3}}+1} -\frac{\epsilon_{2}}{e^{\epsilon_{1}\beta_{1}}+1} =\epsilon_{2}\left[\frac{1}{e^{\epsilon_{2}\beta_{3}}+1} -\frac{1}{e^{\epsilon_{1}\beta_{1}}+1}\right]
$$

På samme måde vides at $V_{4}=V_{1}$ og dermed:
$$
U_{4}=\frac{-\mathrm{d}}{\mathrm{d}\beta_{4}}[\ln(1+e^{-\epsilon_{4}\beta_{4}})]=\frac{-\mathrm{d}}{\mathrm{d}\beta_{4}}[\ln(1+e^{-\epsilon_{1}\beta_{4}})] =\frac{\epsilon_{1}}{e^{\epsilon_{1}\beta_{4}}+1}
$$
Det ses dermed at:
$$
Q_{41}=\frac{\epsilon_{1}}{e^{\epsilon_{1}\beta_{1}}+1}-\frac{\epsilon_{1}}{e^{\epsilon_{1}\beta_{4}}+1}
$$
Hvis ovenstående skal være ens med det af opgaven skal:
$$
e^{\epsilon_{1}\beta_{4}}=e^{\epsilon_{2}\beta_{3}}
$$
Af samme process som i ovenstående fås dermed at:
$$
\frac{T_{4}}{T_{3}}=\frac{\epsilon_{1}}{\epsilon_{2}}
$$
$$
\frac{T_{3}}{T_{4}}=\frac{\epsilon_{2}}{\epsilon_{1}}
$$
	x

### Opgave 2
**a)**
Entropi er en beskrivelse af mængden af "uorden" i et system. En forklaring af dette kan tage udgangspunkt i den statistiske definition af entropi:
$$
S=k_{B}\ln(\Omega)
$$
Her er $k_B$ stefan boltzmann konstanten og $\Omega$ er antallet af mikrotilstande knyttet til den aktuelle makro tilstand. Det ses altså at for at entropien skal stige, skal antallet af mulige mikrotilstande for den givne makrotilstand, ligeså stige. Dermed kan "uordenen" (og dermed entropien) forstås som en beskrivelse af hvor mange mulige måde et system i en given makrotilstand, kan opstilles i mikrotilstande. 

Af side 153 i kursus bogen kan det konkluderes at entropien 

**b)**
Den isoterme process fastlåser temperaturen til en konstant værdi på tværs af processen.
Af idealgas loven fås:
$$
T = \frac{pV}{Nk_{B}}
$$
Dermed vil:
$$
p=\frac{TNk_{B}}{V}
$$
Hvor idet $TNk_{B}$ er en konstant, vil medføre at processen i et pV-diagram vil en omvendt proportional funktion. Dette medfører at arbejdet udført af en sådan process ikke vil være nul da integralet af en sådan funktion ligeså ikke er nul og da integralet af en linje i et pV diagram tilsvarer arbejdet udført.
Det fås dog også at idet $\Delta T=0$ vil $\Delta U =0$. Dermed fås af termodynamikkens første lov at:
$$
\Delta Q=-\Delta W
$$
Vi ser altså dermed at for at kunne holde temperaturen konstant, vil varmen der tilføjes eller fjernes, være i præcis overensstemmelse med arbejdet der udføres i kompression eller udvidelse af gassen. 
Dette kan også intuitivt udledes:
Idet temperaturen af gassen ikke ændrer sig må den interne energi ligeså være konstant. Hvis energi dermed krydser system grænsen i form af ændring af volumen (arbejde) må der kompenseres med varme på tværs af system grænsen. Hvis derimod der flyder varme på tværs af system grænsen må der kompenseres med ændring af volumen (arbejde). 

Et eksempel på en isoterm process kunne være kompressionen af en gas i en beholder i et varmebad. Her vil definitionen af et varmebad, medføre at korrektionen af systemets temperatur ikke vil ændre varmen af varmebadet. Et sådan varmebad er dog en fysisk umulighed grundet termodynamikkens første lov, og vi kan dermed kun tilnærme os et varmebad. En god tilnærmelse i en menneskelige størrelses orden kunne eksempelvis være havet, som grundet den høje varmekapacitet, samt stofmængde, vil medfører en meget lille temperatur ændring samlet set. 

Den adiabatiske process derimod fastlåser derimod $\Delta Q=0$. Processen minder dermed lidt om den isoterme, da der pålægges begrænsninger på varme transporten, men begrænsingen er dog forskellig. I den adiabatiske, kan varme ikke krydse system grænsen. En ændring i volumen vil dermed af termodynamikkens lov, direkte medføre en ændring i intern energi, i form af temperatur og tryk. Da disse størrelser dog kun kan ændre sig som konsekvens af en ændring i volument, da abejde er den eneste måde energi kan krydses sytem grænsen, kan det forventes at funktioner for temperatur og tryk, kan findes med volumen som variabel. Dette viser sig også at være sandt. 
Igennem termodynamikkens første lov, ideal gas loven samt definitionen på varmekapacitet og det adiabatiske indeks, kan vi finde følgende (formler er fra tavlenote 4 om idealgas processer)
$$
\begin{align}

TV^{\gamma-1} =konstant \\
pV^{\gamma} = konstant
\end{align}
$$
Hvor $\gamma$ defineres til at være:$\frac{C_{p}}{C_{V}}$ og det antages at dette forhold imellem varme kapaciteter er konstant under den adiabatiske process.

Et eksempel på den adiabatiske process kunne være universets udvidelse siden big bang. 
Så vidt vi ved, er universet endeligt, og er som helhed dermed komplet termisk isoleret. Dette medfører at udvidelsen af universet ikke har kunne miste eller modtage varme på tværs af system grænsen. Dette er dog en grov approksimation idet universet ikke er en idealgas, og der derfor er mange interne processer der ikke vil ligne det af en adiabatisk idealgas ekspansion.
Problematikken med at opstillen en adiabatisk process inde for universet er at intet system vil være perfekt termisk isoleret. En tilnærelse kunne dog være en ideal gas der komprimeres i en beholder inde i et vakuum. Her ville systemet kun miste og få tilført varme gennem elektromagnetisk stråling.

**c)**
En varmemaskine fungerer ved at idealiserede teoretiske "ideal gas" gennemløber en cyklisk process, hvori de forskellige makroskopiske parametre af gassen varieres på forskellige kontrollerede måder. Målet med en sådan cyklus er ultimativt set at introducere varme til gassen, og igennem processerne konvertere denne introducerede varme til arbejde og så lidt spildvarme som muligt. 

Effektivitet af en varme maskine er definere som:
$$
\eta = 1-\frac{Q_{ud}}{Q_{ind}}
$$
Det ses at for at $\eta$ er 100% skal $Q_{ud}$ være 0. Af termodynamikkens anden lov formuleret af Kelvin for vi at vide at en process som konvereter al varme til ren arbejde, er mulig. Dermed vil der altid være en hvis mængde "spildvarme", hvilket med fører at $Q_{ud} \neq 0$ og dermed $\eta \neq 1$. 

### Opgave 3
**a)**
Vi kan benytte den anvende formel fra ovenstående:
$$
\eta = 1-\frac{2000\mathrm{J}-801\mathrm{J}}{2000\mathrm{J}}=59.95\%
$$
Hvor $W=Q_{ind}-Q_{ud} < = >Q_{ud}=Q_{ind}-W$

**b)**
Fra tavlenoterne defineres carnot effektiviteten til:
$$
\eta_{carnot} =1-\frac{T_{ud}}{T_{ind}}
$$
Dermed bliver:
$$
\eta_{carnot}=1-\frac{300\mathrm{K}}{500\mathrm{K}}=\frac{2}{5}=40\%
$$
**c)**
Carnots teorem definerer at en carnot maskine, der arbejder mellem to temperaturer er den mest effektive maskine muligt, foruden at termodynamikkens anden lov brydes.  (Se sdie 137. fra Kursus bogen)
Det ses dog at den fundne effektivitet er betydeligt større end den tilscarende carnot effektivitet. Hvis denne cyklus var ægte ville det indikere at er var fejl i målinger af enten, absorberet varme, produceret arbejde, eller reservoir temperaturer.

