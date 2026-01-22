A method for integrating over a function as it is mapped through a vector field. Take note that the methods below require the area which is integrated over, to be parameterized. 

### Formula
There are three cases:

**Line integral:**
r maps to a line/curve in the vector field
$$
\int_{\mathcal{C}} \boldsymbol{V} \cdot \mathrm{d} \boldsymbol{s}=\int_a^b\left\langle\boldsymbol{V}(\boldsymbol{r}(u)), \boldsymbol{r}^{\prime}(u)\right\rangle \mathrm{d} u
$$

**Surface integral:**
r maps to a surface in the vector field
$$
\int_{\mathcal{F}} \boldsymbol{V} \cdot \mathrm{d} \boldsymbol{S}=\int_{\Gamma}\left\langle\boldsymbol{V}\left(\boldsymbol{r}\left(u_1, u_2\right)\right), \boldsymbol{n}_{\mathcal{F}}\left(u_1, u_2\right)\right\rangle \mathrm{d}\left(u_1, u_2\right) .
$$
where:
$$
\boldsymbol{n}_{\mathcal{F}} := \partial_{u_{1}}r \times \partial_{u_{2}}r
$$

**Volume integral:**
r maps to a volume in the vector field
$$
\int_{\mathcal{V}}\mathbf{V}\cdot \mathrm{d}\tau = \int_{\mathcal{Q}} \mathbf{V}(\mathbf{r}(u_{1},u_{2},u_{3}))\lvert \partial_{u_{1}} \mathbf{r}\cdot(\partial_{u_{2}} \mathbf{r}\times \partial_{u_{3}} \mathbf{r}) \rvert 
$$

