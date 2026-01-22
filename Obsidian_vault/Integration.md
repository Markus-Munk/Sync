---
alias: integrals
---
```table-of-contents
```

A mathematical method used to derive anti-derivatives and "areas/volumes" "under" functions in $\mathbb{R}^n$. The usage sometimes results in [[Multiple integrals]].
When integrating one must be aware of what kind of "area" one integrates over. Two common ones are [[integration in vector fields]] and [[integration in scalar fields]]. Beyond this it is also important to consider if one uses a parameterization of the integrand, as this can often allow for a greatly simplified integral. 

### techniques for integration
There are some basic rules for integration:

| **Before Integration**              | **After Integration**                              |
| ----------------------------------- | -------------------------------------------------- |
| $c$                                 | $c \cdot x$                                        |
| $x^n$                               | $\frac{x^{n+1}}{n+1}$, for $n \neq -1$             |
| $a^x$                               | $\frac{a^x}{\ln a} + C$                            |
| $e^x$                               | $e^x + C$                                          |
| $e^{ax}$                            | $\frac{e^{ax}}{a} + C$                             |
| $\frac{1}{x}$                       | $\ln \lvert x \rvert$                              |
| $\ln(x)$                            | $x\ln(x)-x+C$                                                   |
| $x^{\frac{1}{2}}$ or $\sqrt{x}$     | $\frac{2}{3} x^{\frac{3}{2}} + C$                  |
| $\sin x$                            | $-\cos x + C$                                      |
| $\cos x$                            | $\sin x + C$                                       |
| $\frac{1}{\sqrt{1-x^2}}$            | $\arcsin x + C$                                    |
| $\int \frac{1}{\sqrt{a - bx}}\, dx$ | $\frac{2}{b} \sqrt{a - bx} + C$                    |
| $\frac{1}{1+x^2}$                   | $\arctan x + C$                                    |
| $\sin(ax)$                          | $-\frac{\cos(ax)}{a} + C$                          |
| $\cos(ax)$                          | $\frac{\sin(ax)}{a} + C$                           |
| $\frac{1}{x^2 + a^2}$               | $\frac{1}{a} \arctan \left(\frac{x}{a}\right) + C$ |

### Definite integrals:
$$
\int_{a}^{b}f(x)\mathrm{d}x=-\int _{b}^{a}f(x)\mathrm{d}x
$$
![[Pasted image 20250424134639.png|300]]
### Handeling of product integrals
There are two main methods for handeling products, integration via substitution, and integration by parts (partial integration).

#### Integration by parts
$$
\begin{align}

\int f(x)g(x)\mathrm{d}x=F(x)g(x)-\int F(x)g'(x)\mathrm{d}x \\
\text{Which for bounded integration becomes:} \\
\int_{a}^{b}f(x)g(x)\mathrm{d}x=F(b)g(b)-F(a)g(a)-\int_{a}^{b}F(x)g'(x)\mathrm{d}x
\end{align}
$$


#### Substitution
Steps:
- Identify inner function
- identify new differential i.e. $\mathrm{d} u$
- substitute limits and function
- solve integral if the substitution allows for solvable integral
##### Eksempel
$$\int_{4}^{16}2x \cos (x^2) \mathrm{d}x$$   where $u= x^2$
$$\frac{du}{dx}=u' = 2x \leftrightarrow dx=\frac{du}{2x}$$ 
$$\int_{16}^{256} 2x\cos(u)\frac{du}{2x} \leftrightarrow \int_{16}^{256} \cos(u)du$$
$$ \left[\sin(u) \right]_{16}^{256}$$



