---
title: "Eigenvalues and Eigenvectors"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Eigen Theory"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 3.1; MA1036 Módulo IV description (power and inverse iteration methods)"
tags: [linear-algebra, eigen-theory]
---
## Definition
For a square matrix $A\in M_{n\times n}$ (or a [[Linear Transformation]] $T:V\to V$), a scalar $\lambda$ is an **eigenvalue** (*valor propio*) if there is a nonzero vector $v$ with
$$Av=\lambda v .$$
Such $v$ is an **eigenvector** (*vector propio*) for $\lambda$. The **eigenspace** $E_\lambda=\ker(A-\lambda I)$ is the [[Subspace]] of all eigenvectors for $\lambda$ together with $\mathbf 0$.

**Characteristic equation.** $\lambda$ is an eigenvalue $\iff(A-\lambda I)v=\mathbf 0$ has a nontrivial solution $\iff\det(A-\lambda I)=0$ ([[Invertible Matrix Theorem]]). $p(\lambda)=\det(A-\lambda I)$ is the **characteristic polynomial**, of degree $n$.

- **Algebraic multiplicity** of $\lambda$: its multiplicity as a root of $p$.
- **Geometric multiplicity**: $\dim E_\lambda$. Always $1\le$ geometric $\le$ algebraic.

## Properties
### How to compute
1. Solve $\det(A-\lambda I)=0$ for the eigenvalues.
2. For each $\lambda$, row-reduce $A-\lambda I$ and find a basis of its [[Kernel and Image|kernel]].

### Trace and determinant
Over $\mathbb{C}$, $p(\lambda)=(-1)^n\prod(\lambda-\lambda_i)$, so comparing coefficients:
$$\sum_i\lambda_i=\operatorname{tr}A,\qquad\prod_i\lambda_i=\det A .$$
For $2\times2$: $\lambda^2-(\operatorname{tr}A)\lambda+\det A=0$. In particular $A$ is singular iff $0$ is an eigenvalue.

### Eigenvectors for distinct eigenvalues are independent
*Proof.* Suppose $v_1,\dots,v_k$ (eigenvalues $\lambda_1,\dots,\lambda_k$ distinct) are dependent, and let $\sum_{i=1}^mc_iv_i=\mathbf 0$ be a dependence relation of minimal length $m$ (all $c_i\neq0$). Apply $A-\lambda_mI$: $\sum_{i=1}^{m-1}c_i(\lambda_i-\lambda_m)v_i=\mathbf 0$, a shorter nontrivial relation since $\lambda_i\neq\lambda_m$. Contradiction. Hence $n$ distinct eigenvalues $\Rightarrow$ [[Diagonalization|diagonalizable]].

### Behaviour under algebra
If $Av=\lambda v$ then $A^kv=\lambda^kv$, $A^{-1}v=\lambda^{-1}v$ (when invertible), $(A-\sigma I)v=(\lambda-\sigma)v$, and $p(A)v=p(\lambda)v$ for any polynomial. $A$ and $A^T$ have the same eigenvalues (same characteristic polynomial). Similar matrices share eigenvalues. Triangular matrices have their diagonal entries as eigenvalues.

### Complex eigenvalues
A real matrix can have complex eigenvalues, in conjugate pairs. A rotation by $\theta\notin\pi\mathbb{Z}$ has eigenvalues $e^{\pm i\theta}$ and no real eigenvectors. Real symmetric matrices never do: see [[Spectral Theorem]].

### Numerical methods (course Module IV)
For large $n$ the characteristic polynomial is useless (root-finding is ill-conditioned); iterative methods are used instead.
- **Power method**: $x_{k+1}=Ax_k/\lVert Ax_k\rVert$. If $\lvert\lambda_1\rvert>\lvert\lambda_2\rvert\ge\cdots$ and $x_0$ has a component along $v_1$, then $x_k\to\pm v_1$ at rate $\lvert\lambda_2/\lambda_1\rvert^k$ (write $x_0=\sum c_iv_i$; then $A^kx_0=\lambda_1^k\big(c_1v_1+\sum_{i\ge2}c_i(\lambda_i/\lambda_1)^kv_i\big)$). The Rayleigh quotient $\frac{x_k^TAx_k}{x_k^Tx_k}\to\lambda_1$.
- **Inverse iteration**: apply the power method to $(A-\sigma I)^{-1}$ (solve a linear system each step). It converges to the eigenvector whose eigenvalue is closest to the shift $\sigma$; with $\sigma=0$, the smallest in magnitude.
The power method is how the leading principal component and Google's PageRank (stationary distribution of a [[Transition Matrix]]) are computed at scale.

## Examples
$A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$: $\operatorname{tr}A=7$, $\det A=10$, so $\lambda^2-7\lambda+10=(\lambda-2)(\lambda-5)=0$.
- $\lambda=5$: $A-5I=\begin{pmatrix}-1&1\\2&-2\end{pmatrix}$, $E_5=\operatorname{span}\{(1,1)\}$.
- $\lambda=2$: $A-2I=\begin{pmatrix}2&1\\2&1\end{pmatrix}$, $E_2=\operatorname{span}\{(1,-2)\}$.
Check: $A(1,-2)^T=(2,-4)^T=2(1,-2)^T$ ✓. Power iteration from any $x_0$ not parallel to $(1,-2)$ converges to $(1,1)/\sqrt2$ at rate $(2/5)^k$.

## See also
[[Diagonalization]], [[Spectral Theorem]], [[Invertible Matrix Theorem]], [[Kernel and Image]], [[Principal Component Analysis]], [[Definiteness of Quadratic Forms]], [[Spectral Decomposition of a Transition Matrix]], [[State-Space Representation]]
