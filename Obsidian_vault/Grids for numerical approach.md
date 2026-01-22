### Definition
When working with numpy, it is necessary/nice to discretize the space in which one works. This can be done in two ways.

**Bins, with histrograms**

**Grids, and Taylor expansions**
Herein the vector space is defined upon a grid consisting of $N_{i}$ points in each dimension. The space between said points is then $L_{i}$ and thus the length of the grid is $(N_{i}-1)\cdot L_{i}$. When programming we use the indeces for the grid points allowing for a "zero" line of the grid. 

Given the following 2-D grid for visualization, we will use $i$ for the index of the x-axis and $j$ for the index upon the y-axis.
![[Pasted image 20250612134247.png]]
**1D**

for a given grid point $u_{i}$ we have that 
$$
\begin{align}
\partial_{i}u_{i}=\frac{1}{L_{i}}(u_{i+1}-u_{i-1}) \\
\partial^{2}_{i}u_{i}=\frac{1}{L_{i}^{2}}(u_{i+1}-2u_{i}+u_{i-1})
\end{align}
$$
this remains much the same for higher dimensions.

**2D**
$$
\begin{align}
\partial_{i}u_{i,j}=\frac{1}{L_{i}}(u_{i+1,j}-u_{i-1,j}) \\
\partial^{2}_{i}u_{i,j}=\frac{1}{L_{i}^{2}}(u_{i+1,j}-2u_{i,j}+u_{i-1,j})
\end{align}
$$