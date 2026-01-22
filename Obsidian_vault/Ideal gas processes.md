### Definition
A set of processes which an [[ideal gas]] can undergo.
All the processes are simply variations in the parameters of the [[Ideal gas law]]. 

### Types
#### Isobar: Constant pressure
$C_{p}= (\frac{\partial Q}{\partial T})_{_{p}}$ because constant pressure $C_{p}=\frac{\Delta Q}{\Delta T}$ 

[[Internal energy]] can be calculated using the [[Heat capacity]] and temperatures, which can then be converted using the [[Ideal gas|ideal gas law]].

$$
\Delta U = C_{V}(T_{f}-T_{i})
$$


As the pressure is constant $p_{constant}$ the following is true:
$$
\Delta W = \int_{V_{i}}^{V_{f}}-\bar{d}W= \int_{V_{i}}^{V_{f}}-p_{c}dV=-p_{c}\int_{V_{i}}^{V_{f}}dV = -p_{c}[V]^{V_{f}}_{V_{i}}=\boxed{-p_{c}(V_{f}-V_{f})}
$$


The heat therefore is according to the [[laws of thermodynamics|first law of thermodynamics]]:
$$
\Delta Q = \Delta U-\Delta W=C_{V}(T_{f}-T_{i}) +p_{c}(V_{f}-V_{i})
$$

#### Isochor: Constant volume
$C_{V} = (\frac{\partial Q}{\partial T})_{_{V}}$ because constant volume: $C_{V}=\frac{\Delta Q}{\Delta T}$
Because [[Work]] on an [[Ideal gas]] is defined as the integral of the PV-diagram, and because the PV-diagram of an isochor process is a vertical line the following is true:
$$
\begin{align}
\bar{d}W=0 \\
\Delta W=0
\end{align}
$$
This gives us:
$$
\begin{align} 
\Delta U=C_{V}&(T_{f}-T_{i})\\
\Delta Q = \Delta U-\Delta W&=\Delta U=C_{V}(T_{f}-T_{i}) \\
\end{align}
$$


#### Isothermal: Constant temperature
In general the definition of isothermal gives us:
$\Delta T = 0$    $\Delta U = 0$

**Derivations:**
From the above and the [[laws of thermodynamics|first law of thermodynamics]] along with the [[Ideal gas|ideal gas law]] we get:

$$
\begin{align}
\bar{d}W &=-\bar{d}Q \\
\Delta Q =\int \bar{d}Q = -\int_{V_{i}}^{V_{f}} \bar{d}W&=\int_{V_{i}}^{V_{f}} pdV =Nk_{b}T \ln \frac{V_{f}}{V_{i}}
\end{align}
$$



#### Adiabat: no heat transfer
The definition of adiabat gives us:
  
$$
\begin{align}

\Delta Q&=0 \\
dU= \bar{d}W&=-pdV \\

\end{align}
$$



**Derivations:**
Using that [[Internal energy]] for an [[Ideal gas]] is: $dU = C_{V}dT$ and the above mention we can derive:
$$
\begin{align}
TV^{\gamma -1}=&constant \\
pV^\gamma =& constant
\end{align}
$$
Where the constant remains the same over an expansion giving from initial to final:
$$
\begin{align}
T_{i}V_{i}^{\gamma -1}=T_{f}V_{f}^{\gamma -1} \\
p_{i}V_{i}^\gamma = p_{f}V_{f}^\gamma
\end{align}
$$
assuming the [[Heat capacity|adiabatic index]] is constant across the process.


