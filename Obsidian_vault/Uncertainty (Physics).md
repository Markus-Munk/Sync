---
alias: Uncertainty, relative uncertainty, absolute uncertainty,
---
```table-of-contents
```
### Definition
Given some attribute for an object that we wish to measure, there will always be some uncertainty in the measurement itself caused by [[errors (Physics)]]. Deriving this and using it in calculations with the measured value is important for real world applications of theory.

### Notation
For a given value $x$ there exits two uncertainties: the absolute uncertainty $\delta x$ and the relative uncertainty $\frac{\delta x}{|x|}$.

**Rounding**
The absolute uncertainty must always be a positive number and a float value containing one number after the decimal point. If the last digit is 1 or 2 however, one includes an extra number after the decimal point. NOTE that the removal of decimals as shown is NOT ROUNDING but simply ignore some decimal numbers.
fx:
$$
\begin{align}

2.35\pm 0.468 \implies 2.35 \pm 0.4  \\
10.2 \pm 6.2 \implies (1.02 \pm 0.62)\cdot10^{-1}\implies (1.02 \pm 0.6)\cdot10^{-1} \\
\end{align}
$$

### Deriving uncertainty
There are a few simple methods to derive uncertainty in different scenarios:
[[Uncertainty from digital measurement]]
[[Uncertainty from analogue measurement]]
[[Uncertainty from measurement series]]

### Arithmetics with uncertainty 
In order to do arithmetics with numbers that have uncertainty we must determine whether the two uncertainties are [[dependent uncertainty]] or [[independent uncertainty]]. 
The following may use:
$$
\begin{align}
x\pm \delta x  \\
y\pm \delta y  \\
\text{where }  \circ \text{ is any operation} \\
z= (x\pm \delta x )\circ(y\pm \delta y)
\end{align}
$$
#### Dependent uncertainty
##### Addition & subtraction
The values are simply *either* added *or* subtracted whereas the uncertainties are *always*  added.
##### Multiplication
$$
z=xy\pm(x\delta y +y\delta x)
$$
##### division
We use the relative uncertainty which can be used to derive the absolute uncertainty
$$
\begin{align}
z=\frac{x_{1}\dots x_{n}}{y_{1}\dots y_{n}}\\
\frac{\delta z}{\left\lvert  \frac{x_{1}\dots x_{n}}{y_{1}\dots y_{n}}  \right\rvert }=\frac{\delta x_{1}}{\lvert x_{1} \rvert }+\dots+\frac{\delta y_{1}}{\lvert y_{1} \rvert }+\dots \\
\delta z=\left(\frac{\delta x_{1}}{\lvert x_{1} \rvert }+\dots+\frac{\delta y_{1}}{\lvert y_{1} \rvert }+\dots\right) \left\lvert  \frac{x_{1}\dots x_{n}}{y_{1}\dots y_{n}}  \right\rvert
\end{align}
$$
#### independent uncertainty
##### Addition & subtraction
