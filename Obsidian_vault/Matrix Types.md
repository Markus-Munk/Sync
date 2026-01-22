---
alias: symmetric matrix, normal matrix, orthogonal matrix, hermitian matrix,
---

### Definition 
A few useful classifications of matrices based upon them satisfying different equations.

                    Normal
                   /      \
            Hermitian     Orthogonal
               |
          Symmetric
### orthogonal
A orthogonal matrix is a **REAL square matrix** that satisfies:
$$
Q^TQ= I \leftrightarrow Q^{-1}=Q^T
$$
This means the columns of Q are orthonormal vectors (norm 1 and orthogonal). 

### Normal
A normal matrix is a **square matrix** that satisfies:
$$
A^*A = AA^*
$$
(where \* is the complex conjugate, transpose: $A^*=\bar{A}^T$ 
### Hermitian 
A Hemitian matrix is a **square matrix** that satisfies:
$$
A^*=A
$$
Hermitian is therefore a subclass of Normal matricies. 
### Symmetric
A symmetric matrix is **square matrix** that satisfies:
$$
A = A^T
$$
It is therefore a subclass of Hermitian but with only real entries.


