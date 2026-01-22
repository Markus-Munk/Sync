### Definition

### Methods for checking
See section 4.5 in the book for all the methods

| Test Name                | Applies To                       | Condition                                                | Conclusion                                  |
|--------------------------|---------------------------------|----------------------------------------------------------|---------------------------------------------|
| Nth-Term Test            | Any series $\sum a_n$           | If $\lim_{n\to\infty} a_n \ne 0$                         | Series diverges                             |
| Geometric Series Test    | $\sum ar^n$                    | Converges if $\lvert r \rvert<1$| diverges if  $\lvert r \rvert\geq1$             | Converges to $\frac{a}{1-r}$ if $|r|<1$    |
| p-Series Test            | $\sum \frac{1}{n^p}$           | Converges if $p>1$; diverges if $p \le 1$                 | Compare with known $p$-series               |
| Comparison Test          | Positive term series            | If $0 \le a_n \le b_n$ and $\sum b_n$ converges           | $\sum a_n$ converges                        |
| Limit Comparison Test    | Positive term series            | If $\lim_{n\to\infty} \frac{a_n}{b_n} = L$ with $0<L<\infty$ | Both series converge or diverge together   |
| Ratio Test               | Factorials or exponentials      | $\lim_{n\to\infty} \left|\frac{a_{n+1}}{a_n}\right| = L$  | Converges if $L<1$, diverges if $L>1$      |
| Root Test                | Any series                     | $\lim_{n\to\infty} \sqrt[n]{|a_n|} = L$                   | Converges if $L<1$, diverges if $L>1$      |
| Alternating Series Test  | $\sum (-1)^n a_n$ with $a_n>0$ | $a_n$ decreasing and $\lim a_n = 0$                       | Series converges (conditionally)            |
| Integral Test            | $a_n = f(n)$ positive, decreasing | $\int_1^\infty f(x) dx$ converges or diverges             | Series behaves like the integral            |
| Absolute Convergence Test| Any series                     | If $\sum |a_n|$ converges                                  | Then $\sum a_n$ converges                    |
| Conditional Convergence  | Alternating series             | $\sum a_n$ converges but $\sum |a_n|$ diverges            | Series converges, not absolutely             |

