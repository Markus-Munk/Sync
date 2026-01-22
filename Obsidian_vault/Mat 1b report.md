[[exam prep mat1b report]]
exercise 1:

$$
\begin{align} 
\oint_{\partial(\Delta \Omega)} \mathbf{J \cdot n} \mathrm{d} \mathbf{a} =   \\
 

  \int_{a_{1}}\vec{J}(r_{1}) \cdot \vec{n_{1}} \mathrm{d}y \mathrm{d}z + \dots +\int_{a_{6}} \vec{J}(r_{6}) \cdot \vec{n}_{6} \mathrm{d}z & \mathrm{d}x\\ 
\int_{a_{1}}\vec{J}(r_{1}) \cdot \vec{n}_{1} \mathrm{d}y \mathrm{d}z +\int_{a_{1}}\vec{J}(r_{2}) \cdot (-\vec{n}_{1}) \mathrm{d}y \mathrm{d}z + \dots \\
\int_{a_{1}}\vec{J}(r_{1}) \cdot \vec{n}_{1}  + \vec{J}(r_{2}) \cdot (-\vec{n}_{1})\mathrm{d}y \mathrm{d}z+ \dots\\ 
\int_{a_{1}} -J_{x}(r_{1}) + J_{x}(r_{2}) \mathrm{d}y \mathrm{d}z +\dots \\ 
 opgave_{1}slut\\
 
\int_{a_{1}} -J_{x}((0,y,z)) + J_{x}((\Delta x,y,z)) \mathrm{d}y \mathrm{d}z +\dots\\ 
\int_{a_{1}}-J_{x}((0,y,z)) +J_{x}((0,y,z)) + \partial_{x}J_{x}((0,y,z)) \Delta x\mathrm{d}y \mathrm{d}z +\dots\\
 \int_{a_{1}}\partial_{x}J_{x}((0,y,z)) \Delta x\mathrm{d}y \mathrm{d}z +\dots\\  \\
 \\
 \\
\\
 \end{align}
$$



$$
\begin{align}
\int_{a_{1}}\partial_{x}J_{x}((0,y,z)) \Delta x\mathrm{d}y \mathrm{d}z + \int_{a_{3}}\partial_{z}J_{z}((x,y,0)) \Delta z\mathrm{d}x \mathrm{d}y + \int_{a_{5}}\partial_{y}J_{y}((x,0,z)) \Delta y\mathrm{d}x \mathrm{d}z\\    \\
\end{align} 
$$

Et Riemann integrale kan gennemføres idet kassens sider er meget små. Dette bliver gjort for alle 3 del integraler i ovenstående sum, men kun en enkelt vises idet de er ens:
$$
\begin{align}
 \int_{0}^{\Delta z}\int_{0}^{\Delta y}\partial_{x}J_{x}((0,y,z)) \Delta x\mathrm{d}y \mathrm{d}z + \dots \\
 \int_{0}^{\Delta y}\partial_{x}J_{x}((0,y,z)) \Delta x\mathrm{d}y =
  \Delta y \Delta x\partial_{x}J_{x}(0,0,z)\\
\int_{0}^{\Delta z}\Delta y \Delta x\partial_{x}J_{x}(0,0,z) \mathrm{d}z = \Delta z \Delta y \Delta x \partial_{x}J_{x}(0,0,0)\\
\text{Hvilket tilsammen giver:} \\
\Delta z \Delta y \Delta x \partial_{x}J_{x}(0,0,0) + \Delta z \Delta y \Delta x \partial_{y}J_{y}(0,0,0) + \Delta z \Delta y \Delta x \partial_{z}J_{z}(0,0,0) \\ 
 \\
\Delta x\Delta y\Delta z [\vec{\nabla} \cdot \vec{J}(0,0,0)]
\end{align}

$$

$$
\begin{align}
n_{2} = -n_{1} \\
n_{3} = -n_{4} \\
n_{5} = -n_{6}
\end{align}
$$



OPgave 3

$i \in n,p \in{x,y,z}$

$$
\begin{align}

\int_{a_{i}}\vec{J}(r_{i})\cdot \vec{n_{i1}} \mathrm{d}a + \int_{a_{i}}\vec{J}(r_{i})\cdot \vec{n_{i2}} \mathrm{d}a\\ 
\int_{a_{i}}\vec{J}(r_{i})\cdot \vec{n_{i1}} \mathrm{d}a + \int_{a_{i}}\vec{J}(r_{i})\cdot (-\vec{n_{i1}}) \mathrm{d}a\\
\int_{a_{i}} J_{p}n_{p} \mathrm{d}a + \int_{a_{i}}-J_{p}n_{p} \mathrm{d}a \\
 \int_{a_{i}} J_{p}n_{p} \mathrm{d}a - \int_{a_{i}}J_{p}n_{p} \mathrm{d}a =0\\
\end{align}
$$
Vi vil dermed få


$$
\Phi_{\partial\Omega} = \sum^\infty_{i=1} \Phi_{i\partial\Delta \Omega}
$$

$$
\begin{align}
\sum_{i=1}^n \Delta x_{i}\Delta y_{i}\Delta z_{i} [\vec{\nabla} \cdot \vec{J}(\vec{r_{i}})] \\
\sum_{i=1}^\infty [\vec{\nabla} \cdot \vec{J}(\vec{r_{i}})]\mathrm{d}x_{i}\mathrm{d}y_{i}\mathrm{d} z_{i} \\
\int_{\Omega}\vec{\nabla}\cdot \vec{J}(\vec{r})\mathrm{d}\tau = \Phi_{\Omega}
\end{align}
$$

da 
$$
\Phi_{\Delta\Omega}=\oint_{\partial(\Delta\Omega)}\vec{J} \cdot \vec{n} \mathrm{d}a= \oint_{\partial(\Omega)}\vec{J} \cdot \vec{n} \mathrm{d}a 
$$

samt ovenstående, for vi:
$$
\oint_{\partial(\Omega)}\vec{J} \cdot \vec{n} \mathrm{d}a = \int_{\Omega}\vec{\nabla}\cdot \vec{J}(\vec{r})\mathrm{d}\tau
$$





excersize 14

$$
\begin{align}

\nabla \times \vec{E} = -\partial_{t}\vec{B} \\
\nabla _{E} \times(\nabla \times \vec{E}) = \nabla_{E} \times(-\partial_{t}\vec{B}) 
\end{align}
$$
Vi observerer venstre siden:
$$
\begin{align}
\nabla _{E} \times(\nabla \times \vec{E}) =  \\
\nabla_{E} \times(\vec{e}_{x}(\partial_{y}E_{z}-\partial_{z}E_{y}) + \vec{e}_{y}(\partial_{z}E_{x}-\partial_{x}E_{z}) + \vec{e}_{z}(\partial_{x}E_{y} - \partial_{y}E_{x}))= \\ 
\vec{e}_{x}(\partial_{y}(\partial_{x}E_{y} - \partial_{y}E_{x}) - \partial_{z}(\partial_{z}E_{x}-\partial_{x}E_{z}))  \\
+ \vec{e}_{y}(\partial_{z}(\partial_{y}E_{z}-\partial_{z}E_{y}) -\partial_{x}(\partial_{x}E_{y} - \partial_{y}E_{x}))  \\
+\vec{e}_{z}(\partial_{x}(\partial_{z}E_{x}-\partial_{x}E_{z}) - \partial_{y}(\partial_{y}E_{z}-\partial_{z}E_{y})) \\
\end{align}
$$

Der tages udgangspunkt i en enkelt komposant:

$$
\begin{align}

\partial_{y}(\partial_{x}E_{y} - \partial_{y}E_{x}) - \partial_{z}(\partial_{z}E_{x}-\partial_{x}E_{z}) = \\
\partial_{y}\partial_{x}E_{y} - \partial_{y}^2E_{x} - \partial_{z}^2E_{x}+\partial_{z}\partial_{x}E_{z} \\
\partial_{y}\partial_{x}E_{y}+\partial_{z}\partial_{x}E_{z}- \partial_{y}^2E_{x} - \partial_{z}^2E_{x} \\
\partial_{x}(\partial_{y}E_{y}+\partial_{z}E_{z})-(\partial_{y}^2+\partial_{z}^2)E_{x} \\
 \\
\partial_x(\nabla \cdot \vec{E}-\partial_x E_x)-(\nabla^2 E_x-\partial_x^2 E_x) \\
\partial_x(\nabla \cdot \vec{E})-\partial_x^2 E_x-\nabla^2 E_x+\partial_x^2 E_x \\
\partial_x(\nabla \cdot \vec{E}) -\nabla^2 E_x
\end{align}
$$
-
Hvis dette gøres for alle komposanter fås dermed:
$$
\nabla _{E} \times(\nabla \times \vec{E}) =\nabla(\nabla \cdot \vec{E}) - \nabla^2\vec{E}
$$
-
-
$$
\begin{align}
\nabla \cdot \vec{E}=\partial_x E_x+\partial_y E_y+\partial_z E_z  \\
\nabla^2 E_x=\partial_x^2 E_x+\partial_y^2 E_x+\partial_z^2 E_x \\
\end{align}
$$

-
-
-
-
-
-
-
-


$$
\int_{0}^{\Delta x} \mathbf{B}(p\cdot \mathbf{e_x})\cdot \mathbf{e_x} \mathrm{d}p   = \mathbf{e_{x}}\int_{0}^{\Delta x} \mathbf{B}(p\cdot \mathbf{e_x}) \space \mathrm{d}p = \mathbf{e_{x}}\int_{0}^{\Delta x} B_{x}(p)\space \mathrm{d}p  =\mathbf{e_{x}}\Delta xB_{x}(0)
$$

$$
\int_{0}^{\Delta x} \mathbf{B}(p\cdot \mathbf{e_x})\cdot \mathbf{e_x} \mathrm{d}p   = \mathbf{e_{x}}\int_{0}^{\Delta x} \mathbf{B}(p\cdot \mathbf{e_x}) \space \mathrm{d}p = \mathbf{e_{x}}\int_{0}^{\Delta x} B_{x}(p)\space \mathrm{d}p  =\mathbf{e_{x}}\Delta x(B_{x}(\Delta x) ) = \mathbf{e_{x}}\Delta x(B_{x}(0)+\partial_{x}B_{x}(0)\Delta x) =\mathbf{e_{x}}\Delta xB_{x}(0)+\mathrm{e_{x}}\partial_{x}B_{x}(0)\Delta x^2 
$$

-
-



$$
\int_{0}^{\Delta x}B(r_{AB})\cdot\partial_{p}r_{AB}\mathrm{dp} = \int_{0}^{\Delta x}B_{x}(r_{AB}) \mathrm{d}p = \int_{0}^{\Delta x}B_{x}(0)+p\partial_{x}B_{x}(0) \mathrm{d}p =[pB_{x}(0)]_{0}^{\Delta x} + \left[ \frac{1}{2}p^2\partial_{x}B_{x}(0) \right]_{0}^{\Delta x}=\Delta xB_{x}(0) + \frac{1}{2}\Delta x^2\partial_{x}B_{x}(0)
$$
-
$$
B_{x}(r_{AB}) = B_{x}(0)+p\partial_{x}B_{x}(0)
$$


$$
\int_{0}^{\Delta y} B(r_{BC})\cdot \partial_{p}r_{BC}\mathrm{d}p = \int_{0}^{\Delta y}B_{y}(r_{BC})\mathrm{d}p = \int_{0}^{\Delta y}B_{y}(0)+p\partial_{y}B_{y}(0)\mathrm{d}p=[pB_{y}(0)]_{0}^{\Delta y}+\left[ \frac{1}{2}p^2\partial_{y}B_{y}(0) \right]_{0}^{\Delta y}=\Delta yB_{y}(0)+\frac{1}{2}\Delta y^2\partial_{y}B_{y}(0)
$$

$$
\begin{align}
\int_{\Delta L}^{0} \mathbf{B}(r_{CA})\cdot \partial_{p}r_{CA}\mathrm{d}p =  \\
\int_{\Delta L}^{0} B(r_{CA})\cdot\partial_{p}
(\mathrm{e_{x}p\cos(\alpha)+\mathrm{e_{y}}p\sin(\alpha)})\mathrm{d}p = \\ 
\int_{\Delta L}^0B(r_{CA})\cdot(\mathrm{e_{x}\cos(\alpha)+\mathrm{e_{y}}\sin(\alpha)})\mathrm{d}p\\ 
\int_{\Delta L}^{0} B_{x}(r_{CA})\cos (\alpha) +B_{y}(r_{CA})\sin (\alpha)\mathrm{d}p = \\ 
-\cos(\alpha)\int_{0}^{\Delta L} B_{x}(r_{CA})\mathrm{d}p -\sin(\alpha)\int_{0}^{\Delta L}B_{y}(r_{CA}) \mathrm{d}p= \\
\end{align}
$$

we can now use the following taylor approksimations:
$$
\begin{align}
B_{x}(r_{CA}) =B_{x}(\mathrm{e_{x}p\cos(\alpha)+\mathrm{e_{y}}p\sin(\alpha)})= B_{x}(0)+p\cos (\alpha)\partial_{x} B_{x}(0)+ p \sin (\alpha ) \partial_{y}B_{x}(0) \\
B_{y}(r_{CA})=B_{y}(\mathrm{e_{x}p\cos(\alpha)+\mathrm{e_{y}}p\sin(\alpha)})=B_{y}(0)+p \cos (\alpha)\partial_{x}B_{y}(0)+p\sin(\alpha)\partial_{y}B_{y}(0)
\end{align}
$$
which gives us:
$$
\begin{align}

-\cos (\alpha)\int_{0}^{\Delta L}B_{x}(0)+p \cos (\alpha)\partial_{x} B_{x}(0)+p \sin (\alpha)\partial_{y}B_{x}(0)\mathrm{d}p-\\\sin(\alpha)\int_{0}^{\Delta L}B_{y}(0)+p\cos(\alpha)\partial_{x}B_{y}(0)+p \sin (\alpha)\partial_{y}B_{y}(0)\mathrm{d}p =\\
 \\ \\
-\cos(\alpha)\left( \Delta LB_{x}(0) + \frac{1}{2}(\Delta L)^2\cos (\alpha)\partial_{x} B_{x}(0) + \frac{1}{2}(\Delta L)^2\sin (\alpha)\partial_{y}B_{x}(0)\right)- \\
\sin (\alpha)\left( \Delta LB_{y}(0)+ \frac{1}{2}(\Delta L)^2\cos (\alpha)\partial_{x} B_{y}(0) +\frac{1}{2}(\Delta L)^2\sin (\alpha)\partial_{y}B_{y}(0)\right)= \\
 \\ \\
-\Delta xB_{x}(0) -\frac{1}{2}(\Delta L)^2\cos^2 (\alpha)\partial_{x} B_{x}(0)-\frac{1}{2}(\Delta L)^2\cos(\alpha)\sin (\alpha)\partial_{y}B_{x}(0)- \\
\Delta y B_{y}(0)-\frac{1}{2}(\Delta L)^2\cos (\alpha)\sin (\alpha)\partial_{x} B_{y}(0)-\frac{1}{2}(\Delta L)^2\sin^2 (\alpha)\partial_{y}B_{y}(0) 
 \\ \\
-\Delta xB_{x}(0) -\frac{1}{2}(\Delta L)^2\cos^2 (\alpha)\partial_{x} B_{x}(0)-\frac{1}{2}\Delta x\Delta y\partial_{y}B_{x}(0)- \\
\Delta y B_{y}(0)-\frac{1}{2}\Delta x\Delta y\partial_{x} B_{y}(0)-\frac{1}{2}(\Delta L)^2\sin^2 (\alpha)\partial_{y}B_{y}(0) 

\end{align}
$$





