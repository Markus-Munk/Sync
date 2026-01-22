# Reduction of an $n$-th order ODE to a first-order system

**Idea:** Replace derivatives of $y$ up to order $n-1$ with new variables, so the single $n$-th order ODE becomes $n$ first-order ODEs.

---

## General form
Given an $n$-th order ODE
$y^{(n)}(t) = F\!\big(t,\; y(t),\; y'(t),\; y''(t),\; \dots,\; y^{(n-1)}(t)\big)$,

define the state variables
$x_1(t) = y(t),\; x_2(t) = y'(t),\; \dots,\; x_n(t) = y^{(n-1)}(t)$.

Then the first $n-1$ equations are just shifts:
$x_1'(t) = x_2(t),\; x_2'(t) = x_3(t),\; \dots,\; x_{n-1}'(t) = x_n(t)$,

and the last equation comes from the original ODE:
$x_n'(t) = F\!\big(t,\; x_1(t),\; x_2(t),\; \dots,\; x_n(t)\big)$.

---

## Example
Convert $y'' + 3y' + 2y = 0$.

Let $x_1 = y$ and $x_2 = y'$. Then
$x_1' = x_2$ and $x_2' = -3x_2 - 2x_1$.

So the first-order system is:
$x_1' = x_2,\quad x_2' = -3x_2 - 2x_1$.

---

✅ Works for linear and nonlinear ODEs, as long as the highest derivative $y^{(n)}$ can be expressed as a function of $t,\; y,\; y',\dots,y^{(n-1)}$.
