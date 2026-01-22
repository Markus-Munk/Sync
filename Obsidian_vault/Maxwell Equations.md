---
aliases:
 - maxx
---

## Definition
A set of differential equations that define the field of electrodynamics.


| **Law**                                    | **Differential Form**                                                                                       | **Integral Form**                                                                                                                                   |
|:------------------------------------------ |:----------------------------------------------------------------------------------------------------------- |:--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Gauss’s Law (Electricity)**              | $\nabla \cdot \mathbf{E} = \dfrac{\rho}{\varepsilon_0}$                                                     | $\displaystyle \oint_S \mathbf{E} \cdot d\mathbf{A} = \dfrac{Q_{\text{enc}}}{\varepsilon_0}$                                                        |
| **Gauss’s Law (Magnetism)**                | $\nabla \cdot \mathbf{B} = 0$                                                                               | $\displaystyle \oint_S \mathbf{B} \cdot d\mathbf{A} = 0$                                                                                            |
| **Faraday’s Law of Induction**             | $\nabla \times \mathbf{E} = -\dfrac{\partial \mathbf{B}}{\partial t}$                                       | $\displaystyle \oint_C \mathbf{E} \cdot d\mathbf{l} = -\dfrac{d}{dt} \int_S \mathbf{B} \cdot d\mathbf{A}$                                           |
| **Ampère–Maxwell Law**                     | $\nabla \times \mathbf{B} = \mu_0 \mathbf{J} + \mu_0 \varepsilon_0 \dfrac{\partial \mathbf{E}}{\partial t}$ | $\displaystyle \oint_C \mathbf{B} \cdot d\mathbf{l} = \mu_0 I_{\text{enc}} + \mu_0 \varepsilon_0 \dfrac{d}{dt} \int_S \mathbf{E} \cdot d\mathbf{A}$ |
|  In materials                                          |                                                                                                             |                                                                                                                                                     |
| **Gauss’s Law (Electric Displacement)**    | $\nabla \cdot \mathbf{D} = \rho_{\text{free}}$                                                              | $\displaystyle \oint_S \mathbf{D} \cdot d\mathbf{A} = Q_{\text{free, enc}}$                                                                         |
| **Gauss’s Law (Magnetism)**                | $\nabla \cdot \mathbf{B} = 0$                                                                               | $\displaystyle \oint_S \mathbf{B} \cdot d\mathbf{A} = 0$                                                                                            |
| **Faraday’s Law of Induction**             | $\nabla \times \mathbf{E} = -\dfrac{\partial \mathbf{B}}{\partial t}$                                       | $\displaystyle \oint_C \mathbf{E} \cdot d\mathbf{l} = -\dfrac{d}{dt} \int_S \mathbf{B} \cdot d\mathbf{A}$                                           |
| **Ampère–Maxwell Law (with $\mathbf{H}$)** | $\nabla \times \mathbf{H} = \mathbf{J}_{\text{free}} + \dfrac{\partial \mathbf{D}}{\partial t}$             | $\displaystyle \oint_C \mathbf{H} \cdot d\mathbf{l} = I_{\text{free, enc}} + \dfrac{d}{dt} \int_S \mathbf{D} \cdot d\mathbf{A}$                     |

Where the auxiliary fields are defined as follows:
$$
\begin{align}
\mathbf{D}&\equiv\epsilon_{0}\mathbf{E}+\mathbf{P} \\
\mathbf{H}&\equiv \frac{1}{\mu_{0}}\mathbf{B}-\mathbf{M}
\end{align}
$$
#### Linear materials
For linear materials we define:
$$
\begin{align}
\mathbf{P}=\epsilon_{0}\chi_{e}\mathbf{E} \\
\mathbf{M}=\chi_{m}\mathbf{H}
\end{align}
$$
This changes nothing of the equations themselves, it meerely simplifies the definitions of the auxiliary fields to:
$$
\begin{align}
\mathbf{D}&=\epsilon \mathbf{E} \\
\mathbf{H}&= \frac{1}{\mu}\mathbf{B}
\end{align}
$$
where $\boxed{\epsilon=\epsilon_{0}(1+\chi_{e})}$ and $\boxed{\mu=\mu_{0}(1+\chi_{m})}$

## Boundary conditions
For a boundary between two different media, or  a surface that carries the charge density $\sigma$ the fields stated above will be **discontinuous**. This is described by:
$$
\begin{align}
D_{1}^{\perp}-D_{2}^{\perp}&=\sigma_{f} \\
B_{1}^{\perp}-B_{2}^{\perp}&=0 \\
\mathbf{E}_{1}^{||}-\mathbf{E}^{||}_{2}&=\mathbf{0} \\
\mathbf{H}_{1}^{||}-\mathbf{H}_{2}^{||}&=\mathbf{K}_{f}\times \mathbf{\hat{n}} \\
\end{align}
$$
For **linear materials** these simplify (with the given definitions above) to:
$$
\begin{align}
\epsilon_{1}E_{1}^{\perp}-\epsilon_{2}E_{2}^{\perp}=&\sigma_{f} \\
B_{1}^{\perp}-B_{2}^{\perp}=&0 \\
\mathbf{E}_{1}^{||}-\mathbf{E}_{2}^{||}=&\mathbf{0} \\
\mu_{1}^{-1}\mathbf{B}_{1}^{||}-\mu_{2}^{-1}\mathbf{B}_{2}^{||}=&\mathbf{K}_{f}\times \mathbf{\hat{n}}
\end{align}
$$
