---
title: "Jacobi and Gauss-Seidel Methods"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Metodos iterativos"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck M3.03 (Metodos indirectos); Chapra & Canale, Numerical Methods for Engineers"
tags: [computational-mathematics, linear-algebra, linear-systems, numerical-methods]
---
## Definition
Iterative methods for $Ax=b$ with $a_{ii}\ne0$. Each equation is solved for its own unknown, and one starts from some $x^{(0)}$.

**Jacobi** uses only values of the previous iteration:
$$
x_i^{(k+1)}=\frac1{a_{ii}}\Big(b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}\Big).
$$
**Gauss-Seidel** uses the new ones as soon as it has them:
$$
x_i^{(k+1)}=\frac1{a_{ii}}\Big(b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}-\sum_{j>i}a_{ij}x_j^{(k)}\Big).
$$
One stops when the approximate relative error of every unknown, $\left\lvert\frac{x_i^{(k+1)}-x_i^{(k)}}{x_i^{(k+1)}}\right\rvert$, is less than a tolerance.

## Properties
### Matrix form
Write $A=D+L+U$: diagonal, strictly lower and strictly upper part (this $L$ and $U$ are not those of [[LU Factorization]]). Both are $x^{(k+1)}=Tx^{(k)}+c$, with
$$
T_J=-D^{-1}(L+U),\qquad T_{GS}=-(D+L)^{-1}U .
$$

### When they converge
The error satisfies $e^{(k+1)}=Te^{(k)}$, so $e^{(k)}=T^ke^{(0)}$. It goes to 0 for **every** start if and only if the **spectral radius** $\rho(T)=\max\lvert\lambda_i(T)\rvert$ is less than 1 ([[Eigenvalues and Eigenvectors]]). Each iteration multiplies the error approximately by $\rho(T)$, so gaining a decimal digit takes about $1/\log_{10}(1/\rho)$ iterations.

### Diagonal dominance is sufficient
If $\lvert a_{ii}\rvert>\sum_{j\ne i}\lvert a_{ij}\rvert$ in every row, both converge.
*Proof for Jacobi.* $\lvert e_i^{(k+1)}\rvert\le\sum_{j\ne i}\frac{\lvert a_{ij}\rvert}{\lvert a_{ii}\rvert}\max_j\lvert e_j^{(k)}\rvert\le q\max_j\lvert e_j^{(k)}\rvert$, with $q<1$ the largest of the sums.
*For Gauss-Seidel*, by induction on $i$: the new errors already calculated are also at most $q\max_j\lvert e^{(k)}_j\rvert$, so the same bound holds. $\blacksquare$

It is **not necessary**. Before discarding a method, check if reordering the equations gives dominance. If $A$ is symmetric positive definite, Gauss-Seidel always converges.

### Gauss-Seidel is not always better
Usually it takes about half the iterations, but there are matrices where only one converges. For
$$
\begin{pmatrix}1&2&-2\\1&1&1\\2&2&1\end{pmatrix}
$$
$\rho(T_J)=0$ and $\rho(T_{GS})=2$: Jacobi ends in 3 steps and Gauss-Seidel diverges. Jacobi has another advantage: its components can be calculated in parallel.

### Relaxation
$x_i^{\text{new}}\leftarrow\omega x_i^{\text{new}}+(1-\omega)x_i^{\text{old}}$. With $1<\omega<2$ (SOR) it speeds up slow convergence. With $\omega<1$ it helps when it oscillates.

### When to use them
Large matrices with many zeros: an iteration costs what the non-zero entries cost, and elimination would fill in the zeros. They also correct their own rounding errors, since each iteration is a new start. PageRank and the value function of a Markov process are solved with the same idea ([[Stationary Distribution]], [[Value Iteration Equation]]).

## Examples
$4x+y+2z=9$, $\ 2x+4y-z=-5$, $\ x+y-3z=-9$, with solution $(1,-1,3)$. It is dominant: $4>3$, $4>3$, $3>2$. From $(0,0,0)$:

| $k$ | Jacobi | Gauss-Seidel |
|---|---|---|
| 1 | $(2.25,\,-1.25,\,3)$ | $(2.25,\,-2.375,\,2.9583)$ |
| 2 | $(1.0625,\,-1.625,\,3.3333)$ | $(1.3646,\,-1.1927,\,3.0573)$ |
| 3 | $(0.9896,\,-0.9479,\,2.8125)$ | $(1.0195,\,-0.9954,\,3.0080)$ |
| Iterations to 0.05 % | 10 | 7 |
| $\rho(T)$ | 0.432 | 0.144 |

> [!warning] Course deck
> The slide's table for this system jumps from iteration 2 to iterations 42 to 45. With the tolerance of 0.05 % that it states, 10 are enough.

**The order matters** (course): $12x_1+3x_2-5x_3=1$, $\ x_1+5x_2+3x_3=28$, $\ 3x_1+7x_2+13x_3=76$. In this order it is dominant, and from $(1,0,1)$ Gauss-Seidel gives $(0.5,\,4.9,\,3.0923)$, $(0.1468,\,3.7153,\,3.8118)$, $(0.7428,\,3.1644,\,3.9708)$, and goes to $(1,3,4)$. If the first and third equations are exchanged it diverges.

## See also
[[System of Linear Equations]], [[Gaussian Elimination]], [[Eigenvalues and Eigenvectors]], [[Condition Number]], [[Value Iteration Equation]], [[Stationary Distribution]]
