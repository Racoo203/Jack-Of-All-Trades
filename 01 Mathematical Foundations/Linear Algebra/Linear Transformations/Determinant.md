---
title: "Determinant"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Linear Transformations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 Módulo III, tema de autoestudio (transformaciones lineales y áreas)"
tags: [linear-algebra, linear-maps, determinant]
---
## Definition
The **determinant** is the unique function $\det:M_{n\times n}\to\mathbb{R}$ that is (i) linear in each column separately, (ii) alternating (swapping two columns flips the sign; equal columns give 0), and (iii) normalized, $\det I=1$.

Computation:
- $2\times2$: $\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc$.
- **Cofactor expansion** along row $i$: $\det A=\sum_j(-1)^{i+j}a_{ij}M_{ij}$, where $M_{ij}$ is the determinant with row $i$ and column $j$ deleted (any row or column works).
- **Row reduction**: replacing a row by itself plus a multiple of another leaves $\det$ unchanged, a swap flips the sign, scaling a row by $c$ scales $\det$ by $c$; the determinant of a triangular matrix is the product of its diagonal.

## Properties
### Geometric meaning: signed volume scale factor
$\lvert\det[v_1\cdots v_n]\rvert$ is the area ($n=2$) / volume ($n=3$) of the parallelogram / parallelepiped spanned by the columns. Consequently, for a [[Linear Transformation]] $T:\mathbb{R}^n\to\mathbb{R}^n$ and any region $R$,
$$\operatorname{vol}(T(R))=\lvert\det[T]\rvert\cdot\operatorname{vol}(R).$$
*Argument (the course's self-study handout).* A square of side $c$ spanned by $ce_1,ce_2$ maps to the parallelogram spanned by $cT(e_1),cT(e_2)$, of area $\lvert\det(c[T])\rvert=c^2\lvert\det[T]\rvert=\operatorname{area}(\text{square})\cdot\lvert\det[T]\rvert$. A general region is approximated from inside and outside by unions of small grid squares; each scales by the same factor, and passing to the limit (the Riemann-sum definition of area) gives the formula for the region. The sign of $\det$ records whether orientation is preserved. This factor is the Jacobian determinant in the multivariable change-of-variables formula.

### Multiplicativity
$\det(AB)=\det A\det B$. Geometrically: scale by $\lvert\det B\rvert$, then by $\lvert\det A\rvert$. Corollaries: $\det(A^{-1})=1/\det A$; similar matrices have equal determinant, $\det(P^{-1}AP)=\det A$; $\det(A^k)=(\det A)^k$.

### Other rules
$\det A^T=\det A$ (so everything said about columns holds for rows); $\det(cA)=c^n\det A$ for $A\in M_{n\times n}$; $\det A=\prod_i\lambda_i$ (product of the [[Eigenvalues and Eigenvectors|eigenvalues]] with multiplicity); for orthogonal $Q$, $\det Q=\pm1$.

### Invertibility test
$\det A\neq0\iff$ the columns are [[Linear Independence|independent]] $\iff A$ is invertible (the spanned box is not flattened). See [[Invertible Matrix Theorem]]. [[Cramer's Rule]] and the adjugate formula $A^{-1}=\frac{1}{\det A}\operatorname{adj}A$ follow from cofactor expansion.

### Why not to use cofactors for large $n$
Cofactor expansion costs $O(n!)$; row reduction (LU) costs $O(n^3)$.

## Examples
Area of the triangle with vertices $p=(1,1)$, $u=(4,2)$, $v=(2,5)$: shift $p$ to the origin, as the handout does, so the triangle is half the parallelogram spanned by $u-p=(3,1)$ and $v-p=(1,4)$:
$$\text{area}=\tfrac12\left\lvert\det\begin{pmatrix}3&1\\1&4\end{pmatrix}\right\rvert=\tfrac12\lvert12-1\rvert=\tfrac{11}{2}.$$
Its image under $T(x,y)=(2x+y,\ x-y)$ has area $\tfrac{11}{2}\cdot\lvert\det\begin{pmatrix}2&1\\1&-1\end{pmatrix}\rvert=\tfrac{11}{2}\cdot3=\tfrac{33}{2}$, and $T$ reverses orientation ($\det=-3<0$).

## See also
[[Linear Transformation]], [[Invertible Matrix Theorem]], [[Eigenvalues and Eigenvectors]], [[Generalized Variance]], [[Matrix Algebra Foundations for Multivariate Analysis]], [[Matrix Operations]], [[Gaussian Elimination]]
