### Definition
The Levi-Civita epsilon is much like the [[Kronecker delta]] in that it is a sort of mathematical operator which depending on the values of the indices takes on a different value and sign. 
### Formula
![[Pasted image 20250604074803.png]]
Permutations:
Even permutations are the cyclic permutations.
Given the standard permutation: $(x,y,z)$ The following are cyclic permutations (we move everything left one):
$(x,y,z) ,(y,z,x),(x,z,y)$

### Rules
Using the [[Kronecker delta]] we get:
![[Pasted image 20250604074825.png]]

$$
(\mathbf{a}\times[\mathbf{b}\times \mathbf{c}]) =(\mathbf{a}\cdot \mathbf{c})\mathbf{b} - (\mathbf{a}\cdot \mathbf{b})\mathbf{c}
$$
#### Usage for the cross product
For:
$$
(a\times b)_{x} 
$$
Where we want the x component of the above cross product, we get using the above formula for the cross product:
$$
(a\times b)_{x} =\epsilon_{ijk}a_{j}b_{k}
$$
As we want the x component we get $i=x$ which is constant for the sum over j and k.
This gives us:
$$

$$