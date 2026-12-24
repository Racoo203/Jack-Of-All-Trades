---
title: "Condition Number"
domain: "Mathematical Foundations"
course: "Linear Algebra"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Standard numerical linear algebra"
tags: [linear-algebra, linear-systems, numerical-methods]
---
## Definition
The **condition number** of an invertible matrix, for a matrix norm $\lVert\cdot\rVert$ induced by a vector norm, is
$$
\kappa(A)=\lVert A\rVert\,\lVert A^{-1}\rVert\ge1 .
$$
It bounds how much a relative error in the data of $Ax=b$ is amplified in the solution. A matrix with a large $\kappa$ is **ill-conditioned**.

## Properties
### Bound of the error
If $Ax=b$ and $A(x+\delta x)=b+\delta b$, then
$$
\frac{\lVert\delta x\rVert}{\lVert x\rVert}\le\kappa(A)\,\frac{\lVert\delta b\rVert}{\lVert b\rVert}.
$$
*Proof.* $\delta x=A^{-1}\delta b$ gives $\lVert\delta x\rVert\le\lVert A^{-1}\rVert\lVert\delta b\rVert$, and $b=Ax$ gives $\lVert b\rVert\le\lVert A\rVert\lVert x\rVert$. Multiply both and divide by $\lVert x\rVert\lVert b\rVert$. $\blacksquare$

It is at least 1: $1=\lVert I\rVert=\lVert AA^{-1}\rVert\le\kappa(A)$.

### Digits that are lost
Double precision has about 16 digits. With $\kappa=10^k$, one can trust about $16-k$. With $\kappa\approx10^{16}$, none.

### In norm 2
$\kappa_2(A)=\sigma_{\max}/\sigma_{\min}$, with the singular values ([[Singular Value Decomposition]]). For a symmetric positive definite matrix it is $\lambda_{\max}/\lambda_{\min}$. Orthogonal matrices have $\kappa_2=1$: they do not amplify anything.

### The determinant does not measure it
$\det(0.1\,I_{100})=10^{-100}$, and its $\kappa$ is 1. $\kappa(cA)=\kappa(A)$, and the determinant changes by $c^n$.

### A small residual does not guarantee a small error
From the same bound, with $r=b-A\hat x$: $\frac{\lVert x-\hat x\rVert}{\lVert x\rVert}\le\kappa(A)\frac{\lVert r\rVert}{\lVert b\rVert}$. If $\kappa$ is large, a solution that almost satisfies the equations may be far away.

### Problem or algorithm?
Conditioning belongs to the **problem**. An unstable algorithm, such as elimination without pivoting, ruins problems that are well conditioned ([[Gaussian Elimination]]). No algorithm rescues an ill-conditioned one, but it can sometimes be posed in another way:
- in least squares, $\kappa_2(X^TX)=\kappa_2(X)^2$. QR or SVD avoid squaring it;
- scaling the variables ([[Data Scaling and Standardization]]);
- [[Regularization]]: $X^TX+\lambda I$ has a smaller $\kappa$. Multicollinearity is this same problem.

## Examples
$$
A=\begin{pmatrix}1&1\\1&1.0001\end{pmatrix},\qquad\kappa_2(A)\approx4\times10^4 .
$$
For $b=(2,\,2)$ the solution is $(2,0)$. For $b=(2,\,2.0001)$ it is $(1,1)$. A change of 0.005 % in one datum moves the solution completely. They are two almost parallel lines.

**Interpolation.** The system for a parabola through $t=5,8,12$ with the powers $1,t,t^2$ has $\kappa_2\approx1144$. With more points it grows very fast, and that is a reason to use Newton or Lagrange ([[Polynomial Interpolation]]).

## See also
[[System of Linear Equations]], [[Gaussian Elimination]], [[Singular Value Decomposition]], [[Regularization]], [[Polynomial Interpolation]], [[Data Scaling and Standardization]]
