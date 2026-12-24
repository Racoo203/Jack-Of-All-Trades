---
title: "LU Factorization"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Metodos directos"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Method named in TC1003B deck M3-02, not developed there; Chapra & Canale, Numerical Methods for Engineers"
tags: [computational-mathematics, linear-algebra, linear-systems, numerical-methods]
---
## Definition
The **LU factorization** writes a square matrix as
$$
A=LU,
$$
with $L$ lower triangular with ones on the diagonal and $U$ upper triangular. With row exchanges, $PA=LU$, where $P$ is a permutation matrix.

Then $Ax=b$ is solved in two steps:
1. $Ly=Pb$, by forward substitution;
2. $Ux=y$, by back substitution.

## Properties
### It is Gaussian elimination, saved
$U$ is the triangular matrix at the end of [[Gaussian Elimination]], and $L$ contains the multipliers $m_{ik}$ in their places.
*Proof.* Row $i$ of $U$ is $u_i=a_i-\sum_{k<i}m_{ik}u_k$, because the row $k$ subtracted at each step is already the final one. Solving, $a_i=\sum_{k<i}m_{ik}u_k+u_i$, which is row $i$ of $LU$. $\blacksquare$

### What it is for
Factoring costs $\frac23n^3$, and each right-hand side afterwards $2n^2$. For $n=1000$ that is about 300 times less. It appears in time steps, sensitivity analysis and iterative refinement, where $A$ is the same and $b$ changes.

### Existence and uniqueness
$A=LU$ without exchanges exists, with $A$ invertible, if and only if every leading submatrix (the first $k$ rows and columns) is invertible, and in that case it is unique. *Uniqueness*: if $L_1U_1=L_2U_2$, then $L_2^{-1}L_1=U_2U_1^{-1}$ is lower with ones and upper at the same time, so it is $I$. $\blacksquare$

$\begin{pmatrix}0&1\\1&0\end{pmatrix}$ has none. With $P$ there is always one.

### Determinant
$\det A=\det(P)\prod_iu_{ii}$, where $\det P=\pm1$ by the parity of the exchanges.

### Symmetric positive definite matrices
**Cholesky**: $A=LL^T$, with $L$ lower and a positive diagonal. It costs half, $\frac13n^3$, and does not need pivoting. It is used to generate correlated normal variables: if $z\sim N(0,I)$, then $Lz\sim N(0,A)$.

## Examples
$$
A=\begin{pmatrix}2&1&1\\4&3&3\\8&7&9\end{pmatrix}
=\begin{pmatrix}1&0&0\\2&1&0\\4&3&1\end{pmatrix}\begin{pmatrix}2&1&1\\0&1&1\\0&0&2\end{pmatrix}.
$$
The multipliers are $4/2=2$, $8/2=4$ and $3/1=3$. $\det A=2\cdot1\cdot2=4$.

For $b=(4,10,24)$: $Ly=b$ gives $y=(4,2,2)$, and $Ux=y$ gives $x_3=1$, $x_2=1$, $x_1=1$.

**In Python**, with one factorization for many $b$:
```python
import numpy as np
from scipy.linalg import lu_factor, lu_solve

A = np.array([[2., 1, 1], [4, 3, 3], [8, 7, 9]])
f = lu_factor(A)                       # once
for b in ([4, 10, 24], [1, 0, 0]):
    print(lu_solve(f, b))              # cheap
# [1. 1. 1.]
# [ 1.5 -3.   1. ]
```

## See also
[[Gaussian Elimination]], [[System of Linear Equations]], [[Determinant]], [[Matrix Operations]], [[Condition Number]]
