We want to solve:
$\dot{\mathbf{x}}(t) = A \mathbf{x}(t)$  
where $A$ is an $n\times n$ constant matrix.

### Step 1 — Find the eigenvalues
1. Form the **characteristic equation**:  
   $\det(A - \lambda I) = 0$
2. Solve for $\lambda$.  
   These can be **real and distinct**, **complex**, or **repeated**.

### Step 2 — Find the eigenvectors
For each eigenvalue $\lambda$, solve:  
$(A - \lambda I)\mathbf{v} = 0$  
to get one or more eigenvectors.

### Step 3 — Check for completeness
- If the total number of **linearly independent eigenvectors** found equals $n$, the matrix is **diagonalizable**.  
- If fewer than $n$, the matrix is **defective**, and we will need **generalized eigenvectors**.

### Step 4 — Build solutions depending on eigenvalue type

#### Case 1: Distinct real eigenvalues
For each eigenpair $(\lambda_i, \mathbf{v}_i)$:  
$\mathbf{x}_i(t) = \mathbf{v}_i e^{\lambda_i t}$  
General solution:  
$\mathbf{x}(t) = c_1 \mathbf{x}_1(t) + \dots + c_n \mathbf{x}_n(t)$

#### Case 2: Complex eigenvalues
If you have $\lambda = a \pm ib$ with eigenvector $\mathbf{v} = \mathbf{p} + i\mathbf{q}$:
1. Complex solution:  
   $\mathbf{x}(t) = (\mathbf{p} + i\mathbf{q}) e^{(a+ib)t}$
   $\mathbf{x}(t) = (\mathbf{p} + i\mathbf{q}) e^{(a-ib)t}$
2. Use Euler’s formula to split into **two real solutions**:  
   $\mathbf{x}_1(t) = e^{at} \big( \mathbf{p} \cos(bt) - \mathbf{q} \sin(bt) \big)$  
   $\mathbf{x}_2(t) = e^{at} \big( \mathbf{p} \sin(bt) + \mathbf{q} \cos(bt) \big)$

#### Case 3: Repeated eigenvalues — non-defective
If eigenvalue $\lambda$ has algebraic multiplicity $m$ **and** you find $m$ independent eigenvectors:  
Each eigenvector $\mathbf{v}_j$ gives:  
$\mathbf{x}_j(t) = \mathbf{v}_j e^{\lambda t}$

#### Case 4: Repeated eigenvalues — defective
If eigenvalue $\lambda$ has **fewer independent eigenvectors** than its algebraic multiplicity:
1. Find at least one eigenvector $\mathbf{v}$ from:  
   $(A - \lambda I)\mathbf{v} = 0$
2. Find a **generalized eigenvector** $\mathbf{u}$ from:  
   $(A - \lambda I)\mathbf{u} = \mathbf{v}$
3. Build solutions:  
   - First: $\mathbf{x}_1(t) = \mathbf{v} e^{\lambda t}$  
   - Second: $\mathbf{x}_2(t) = (\mathbf{u} + t\mathbf{v}) e^{\lambda t}$  
   - For larger Jordan blocks, higher powers of $t$ appear.

### Step 5 — Write the general solution
Combine all independent solutions (real or complex).  
If the problem asks for **real solutions**, convert complex exponentials into real sine/cosine forms as in Case 2.


## General Defective Case (n-th Order, Jordan Form Approach)

Suppose $A$ has an eigenvalue $\lambda$ of **algebraic multiplicity** $m$, but **geometric multiplicity** $g < m$.  

That means we cannot find $m$ independent eigenvectors — instead we must find **chains of generalized eigenvectors**.

### Step 1 — Jordan chain definition
A **Jordan chain** of length $k$ for eigenvalue $\lambda$ is a sequence:
$\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_k$
such that:
- $(A - \lambda I) \mathbf{v}_1 = 0$  (Eigenvector)  
- $(A - \lambda I) \mathbf{v}_2 = \mathbf{v}_1$  
- $(A - \lambda I) \mathbf{v}_3 = \mathbf{v}_2$  
- $\dots$  
- $(A - \lambda I) \mathbf{v}_k = \mathbf{v}_{k-1}$

### Step 2 — Solutions from a Jordan chain
If $\{\mathbf{v}_1, \dots, \mathbf{v}_k\}$ is a Jordan chain for $\lambda$, the $k$ independent solutions are:

$\mathbf{x}_1(t) = \mathbf{v}_1 e^{\lambda t}$  

$\mathbf{x}_2(t) = (\mathbf{v}_2 + t\mathbf{v}_1) e^{\lambda t}$  

$\mathbf{x}_3(t) = \left(\mathbf{v}_3 + t\mathbf{v}_2 + \frac{t^2}{2!} \mathbf{v}_1 \right) e^{\lambda t}$  

$\vdots$  

$\mathbf{x}_k(t) = \left( \mathbf{v}_k + t\mathbf{v}_{k-1} + \frac{t^2}{2!} \mathbf{v}_{k-2} + \dots + \frac{t^{k-1}}{(k-1)!} \mathbf{v}_1 \right) e^{\lambda t}$

### Step 3 — Full general solution
1. Find all distinct eigenvalues of $A$.  
2. For each eigenvalue $\lambda$, find enough Jordan chains to reach the **algebraic multiplicity** $m$.  
3. Each chain of length $k$ contributes $k$ solutions as above.  
4. Combine all solutions into:  
   $\mathbf{x}(t) = \sum_{\text{chains}}\sum_{j=1}^{k} c_{j} \mathbf{x}_j(t)$  
   with arbitrary constants $c_j$.

### Special notes
- If all Jordan blocks for $\lambda$ are size $1$, the matrix is **diagonalizable** (non-defective).  
- If the largest Jordan block for $\lambda$ has size $k$, then the highest polynomial power of $t$ in the solution for that eigenvalue is $t^{k-1}$.  
- This formula works for **real or complex $\lambda$** — for complex, you still convert to sines/cosines at the end if you want a real solution.
