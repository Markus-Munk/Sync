### Definition
The concept of the carnot engine is some machine that is connected to both a hot and cold reservoir. The engine can then produce work from the introduced heat from the hot reservoir, and the spill heat is then transferred to the cold reservoir.

The way in which this is done, is through cyclical processes upon an ideal gas contained within the engine.
![[carnot_cycle_carnot_engine.jpg]]


Because of the above the carnot engine is a type of [[Heat engines]] and the carnot process (which is what happens in the carnot engine) is defined to be the most efficient conversion of heat to work possible, as it is the theoretical limit and physically impossible.
### Carnot cycle
The carnot engine uses the carnot cycle which consists of the following [[Ideal gas processes]]:
![[pic_166944968034855271877.png]]
If one whishes to describe the sub processes, simply use the parts of  [[Ideal gas processes]] which are relevant to the specific subprocess.
### Formulas
Subscript NOTE! The notation $_{ind} = _h$ & $_{ud} = _{l}$
$$
\begin{align}
\Delta U = 0 \\
Q_{ind} = W+Q_{ud} \\
\eta = \frac{W}{Q_{ind}} = \frac{Q_{ind}-Q_{ud}}{Q_{ind}} =1-\frac{Q_{ud}}{Q_{ind}} =1-\frac{T_{ud}}{T_{ind}} \\
\frac{V_{b}}{V_{a}} = \frac{V_{c}}{V_{d}}  \\
\end{align}
$$

From the above we directly define the [[carnot effeciency]] as:
$$
\eta_{carnot} = 1-\frac{T_{ud}}{T_{ind}} 
$$


### Important concepts
1. cyclical 
2. reversable processes
3. Ideal gas
4. consist of standard ideal gas processes


### Example find all heat values:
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

