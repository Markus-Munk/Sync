---
aliases:
  - convergence radius
  - potens rækker
---
### Definition
A type of[[series with variable terms]] on the form:
$$
\sum_{n=0}^{\infty}c_{n}(x-a)^{n} = c_{0}+\dots+c_{n}(x-a)^{n}
$$
Here $\{ c_{n},a,x \} \in \mathbb{C}$, where $c_{n}$ is a constant that depends on $n$, $a$ is called the center and is constant across all terms, and $x$ is a variable.

In the course [[Math2 01037]] it was introduced under different names depending on the form. 

### subtypes/names
###### f $a=0$, it is called "Potensrække" :
$$
\sum_{n=0}^{\infty}c_{n}x^{n} = c_{0}+c_{1}x+c_{2}x^{2}+\dots+c_{n}x^{n}
$$
It is very clear to see that such a [[series]] fits the form of a [[Taylor series]], and it is therefore very useful.

###### if $a=0$ and $c_{n}=1 \forall n \in \mathbb{N}$ it is called, "kvotientrække":
$$

\sum_{n=0}^{\infty}x^{n} = 1+x+x^{2}+\dots+x^{n}
$$

### Convergence
for power series on the form of Potensrækker, will always fulfill one of the following cases:
* The series is **only** convergent for $x=0$ (One says that $\rho=0$)
* The series is [[absolute convergence|absolute convergent]] for all $x \in \mathbb{R}$. (One says that $\rho=\infty$)
* There exists $\rho>0$ such that 
	* $\lvert x \rvert<\rho \implies$ [[absolute convergence|absolute convergent]]
	* $\lvert x \rvert>\rho \implies$ divergence.
	* Here $\rho$ is known as the **convergence radius**

!Note, to find the convergence radius we will almost always use the "kvotient kriterie" or the recursive check.

Using the [[power series|kvotientrække]] we can derive the following using differentiation on the first equation:
$$
\sum_{n=0}^{\infty}x^{n} = \frac{1}{1-x} \text{ for } \lvert x \rvert <1
$$
$$
\sum_{n=1}^{\infty}nx^{n} = \frac{x}{(1-x)^{2}}\text{ for } \lvert x \rvert <1
$$
$$
\sum_{n=1}^{\infty}n^{2}x^{n}=\frac{x+x^{2}}{(1-x)^{3}}\text{ for } \lvert x \rvert <1
$$



