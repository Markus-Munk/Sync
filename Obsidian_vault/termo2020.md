### Opgave 2
**A)**
![[termo2020 2025-05-19 12.32.18.excalidraw]]
Af definitionen af Isochore processer fås at arbejdet er nul i begge processer.
$$
W_{tot} = \sum_{processer}W =0+W_{isobar1} + 0+W_{isobar2}
$$
Arbejdet af en isobar process vides fra tavlenoter at være:
$$
\Delta W = \int_{V_{1}}^{V_{2}}-\bar{d}W= \int_{V_{1}}^{V_{2}}-pdV=-p\int_{V_{1}}^{V_{2}}dV = -p[V]^2_{1}=-p(V_{2}-V_{1})
$$
Dette giver dermed:
$$
W_{tot} = -p_{2}(V_{2}-V_{1}) -p_{1}(V_{1}-V_{2}) = -p_{2}(V_{2}-V_{1})+p_{1}(V_{2}-V_{1}) = (p_{1}-p_{2})(V_{2}-V_{1})
$$

Det kan dermed ses at arbejdet af maskinen altid vil være negativt, idet $(p_{1}<p_{2}) \land (V_{2}>V_{1})$.  
**b)**
For isochor processer fås:
$$
\Delta Q = \Delta U-\Delta W=\Delta U=C_{V}(T_{2}-T_{1})
$$
For isobare processer fås:
$$
\Delta Q = \Delta U-\Delta W=C_{V}(T_{2}-T_{1}) +p(V_{2}-V_{1})
$$
Vi definerer at punkterne er som følgende:

| værdier      | punktnavne |
| ------------ | ---------- |
| $p_{1}V_{1}$ | 1          |
| $p_{2}V_{1}$ | 2          |
| $p_{2}V_{2}$ | 3          |
| $p_{1}V_{2}$ | 4          |

Ischor 1 ($1 \to 2$):
$$
Q = C_{V}(T_{2}-T_{1})
$$
Hvor idealgas loven giver:
$$
\begin{align}
T_{1} = \frac{p_{1}V_{1}}{Nk_{B}}=&\frac{p_{1}V_{1}}{k_{B}} \\
T_{2} =&\frac{p_{2}V_{1}}{k_{B}}
\end{align}
$$
Hvilket giver:
$$
Q_{1 \to 2}=C_{V}\left(\frac{p_{2}V_{1}}{k_{B}}-\frac{p_{1}V_{1}}{k_{B}}\right) = \frac{C_{V}V_{1}}{k_{B}}(p_{2}-p_{1})=\frac{RV_{1}(p_{2}-p_{1})}{k_{B}(\gamma-1)}
$$
Isobar1 :
$$
\begin{align}
Q_{2\to3} =C_{V}(T_{3}-T_{2}) +p_{2}(V_{2}-V_{1}) = C_{V}\left( \frac{p_{2}V_{2}}{k_{B}}-\frac{p_{2}V_{1}}{k_{B}} \right) +p_{2}(V_{2}-V_{1})  \\
=\frac{C_{V}p_{2}}{k_{B}}(V_{2}-V_{1})+p_{2}(V_{2}-V_{1}) = p_{2}(V_{2}-V_{1})\left( \frac{R}{(\gamma-1)k_{B}} +1\right)
\end{align}
$$
Isochor 2:
$$
Q_{3 \to 4} = C_{V}(T_{4}-T_{3}) = \frac{R}{\gamma-1}\left( \frac{p_{1}V_{2}}{k_{B}}-\frac{p_{2}V_{2}}{k_{B}} \right) = \frac{RV_{2}(p_{1}-p_{2})}{(\gamma-1)k_{B}}
$$
Isobar 2:
$$
\begin{align}

Q_{4 \to 1} = C_{V}(T_{1}-T_{4}) +p_{1}(V_{1}-V_{2}) = C_{V}\left(\frac{p_{1}V_{1}}{k_{B}}-\frac{p_{1}V_{2}}{k_{B}}\right)+p_{1}(V_{1}-V_{2}) \\
\boxed {Q_{4 \to 1}=p_{1}(V_{1}-V_{2})\left( \frac{R}{(\gamma-1)k_{B}}+1 \right)}
\end{align}
$$

**c)**
Q12 vil være positiv da $p_{2}-p_{1}$ er positivt samt alle andre led
Q23 vil være positiv da $V_{2}-V_{1}$ er positivt samt alle andre led
Q34 vil være negativ da $p_{1}-p_{2}$ er negativt samt alle andre led er positive
Q41 vil være negativ da $V_{1}-V_{2}$ er negativt samt alle andre led er positive

**d)**
