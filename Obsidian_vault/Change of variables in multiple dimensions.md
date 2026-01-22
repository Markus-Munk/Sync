A method for simplifying [[Multiple integrals]] over a given area in the domain of a function. See [[Change of variables]] for more info on theory.

### Concept
Instead of integrating over the domain of the function itself, the domain can often be parameterized to allow for easier integration. This introduces a "correcting" factor in the integral which often takes some dependence on the [[Jacobian]] of the parameterization. 

### Formula:
The formula is going to depend on the dimensions of both the parameterizations domain and the co-domain (which is the domain of the function f).

For r: $\mathbb{R}^n \mapsto \mathbb{R}^n$ we get:
$$
\int_{\boldsymbol{r}(\Gamma)} f(\boldsymbol{x}) \mathrm{d} \boldsymbol{x}=\int_{\Gamma} f(\boldsymbol{r}(\boldsymbol{u}))\left|\operatorname{det}\left(\boldsymbol{J}_{\boldsymbol{r}}(\boldsymbol{u})\right)\right| \mathrm{d} \boldsymbol{u}
$$

For r: $\mathbb{R}^m \mapsto \mathbb{R}^n$ where $m \leq n$ we get:
$$
\int_{\mathcal{D}} f(\boldsymbol{x}) \mathrm{d} S:=\int_{\Gamma} f(\boldsymbol{r}(\boldsymbol{u})) \sqrt{\operatorname{det}\left(\left(\boldsymbol{J}_{\boldsymbol{r}}(\boldsymbol{u})\right)^T \boldsymbol{J}_{\boldsymbol{r}}(\boldsymbol{u})\right)} \mathrm{d} \boldsymbol{u}
$$