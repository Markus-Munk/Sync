---
aliases: 
 - The guessing method
 - Gætte metoden
---
### Definition
A method for solving in-homogeneous differential equations.

### For linear differential equations
(the following is from sektion 1.3 side 14-17)
For the n'th degree equation on the form:
$$
D_{n}(y(t))=u(t)
$$
(see [[Linear differential equation (Real coefficients)]] for the notation)

We guess using the form of $u(t)$. 

| u(t)                                 | guess ($y(t)$)                                   | note                                                               |
| ------------------------------------ | --------------------------------------- | ------------------------------------------------------------------ |
| $be^{st}$                            | $ce^{st}$                               | the s remains the same                                             |
| $\sin(kt)$                           | $A\cos(kt)+B\sin(kt)$                   | The k remains the same                                             |
| $c_{0}t^{k}+\dots c_{k-1}t+c_{_{k}}$ | $d_{0}t^{n+k}+\dots d_{n+k-1}t+d_{n+k}$ | Polynomia of degree $k$ and $n+k$                                  |
| $e^{\alpha t}$                       | $Ct^{p}e^{\alpha t}$                    | $\alpha$ is a root in char. polynomia & p is multiplicity of alpha | 

We then substitute the guess into the equation, and determine the values of the coefficients, based upon what is required by the right hand side ($u(t)$).
