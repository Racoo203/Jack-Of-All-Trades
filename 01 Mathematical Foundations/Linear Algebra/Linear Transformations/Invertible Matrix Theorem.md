---
title: "Invertible Matrix Theorem"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Linear Transformations"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [linear-algebra, linear-maps]
---
## Definition
For a square matrix $A\in M_{n\times n}$ (equivalently a [[Linear Transformation]] $T:\mathbb{R}^n\to\mathbb{R}^n$, $T(x)=Ax$) the following are equivalent:

1. $A$ is invertible: there is $A^{-1}$ with $AA^{-1}=A^{-1}A=I$.
2. $A$ is row-equivalent to $I_n$ ($n$ pivots).
3. $Ax=\mathbf 0$ has only the trivial solution: $\ker A=\{\mathbf 0\}$.
4. The columns of $A$ are [[Linear Independence|linearly independent]].
5. $Ax=b$ has exactly one solution for every $b\in\mathbb{R}^n$.
6. The columns of $A$ [[Linear Combination and Span|span]] $\mathbb{R}^n$.
7. The columns form a [[Basis and Dimension|basis]] of $\mathbb{R}^n$.
8. $\operatorname{rank}A=n$; equivalently nullity $0$.
9. $T$ is injective; equivalently surjective; equivalently bijective.
10. $\det A\neq0$.
11. $0$ is not an [[Eigenvalues and Eigenvectors|eigenvalue]] of $A$.
12. $A^T$ is invertible (so the same holds for rows).

## Properties
### Proof of the core cycle
- (1)⇒(5): $x=A^{-1}b$ is a solution, and if $Ax=b$ then $x=A^{-1}Ax=A^{-1}b$.
- (5)⇒(3): take $b=\mathbf 0$.
- (3)⇔(4): $Ax=\sum x_ia_i$, so a nontrivial solution of $Ax=\mathbf 0$ is exactly a dependence relation among the columns.
- (3)⇒(2): with no free variables, all $n$ columns are pivot columns, so the reduced echelon form is $I$.
- (2)⇒(1): each elementary row operation is multiplication by an invertible elementary matrix; $E_k\cdots E_1A=I$ gives $A^{-1}=E_k\cdots E_1$ (this is the Gauss–Jordan method $[A\mid I]\to[I\mid A^{-1}]$).
- (3)⇔(8)⇔(6): by the [[Rank-Nullity Theorem]], nullity 0 $\iff$ rank $n$ $\iff$ the image is all of $\mathbb{R}^n$. (7) is (4)+(6).
- (9): injective $\iff\ker=\{\mathbf 0\}$ ([[Kernel and Image]]); surjective $\iff$ rank $n$; rank–nullity makes them equivalent for square matrices.
- (2)⇔(10): row operations change $\det$ only by nonzero factors, and $\det$ of the reduced form is $1$ if it is $I$ and $0$ otherwise (a zero row). See [[Determinant]].
- (3)⇔(11): $0$ is an eigenvalue iff $Av=0v$ has a nonzero solution.
- (12): $\det A^T=\det A$.

### Failure is all-or-nothing
For square matrices "one-sided" conditions suffice: if $AB=I$ then automatically $BA=I$. A singular matrix fails every condition at once (rank deficient, zero determinant, nontrivial kernel, eigenvalue 0, non-unique or no solutions).

### Algebra of inverses
$(AB)^{-1}=B^{-1}A^{-1}$, $(A^T)^{-1}=(A^{-1})^T$, $(cA)^{-1}=c^{-1}A^{-1}$; for $2\times2$, $\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$. A symmetric positive definite matrix is always invertible (all eigenvalues $>0$), which is why $A^TA$ in the normal equations of [[Orthogonal Projection|least squares]] is invertible exactly when $A$ has independent columns.

## Examples
$A=\begin{pmatrix}1&-2&1\\-1&3&2\\1&-1&-4\end{pmatrix}$ has $\det A=-8\neq0$ (see [[Linear Independence]]), so its columns form a basis of $\mathbb{R}^3$, $Ax=b$ is uniquely solvable for every $b$, and $0$ is not an eigenvalue.
$B=\begin{pmatrix}1&2\\2&4\end{pmatrix}$: $\det B=0$; correspondingly $\ker B=\operatorname{span}\{(-2,1)\}$, $\operatorname{rank}B=1$, and $B$ has eigenvalues $0$ and $5$.

## See also
[[Determinant]], [[Rank-Nullity Theorem]], [[Kernel and Image]], [[Linear Independence]], [[Eigenvalues and Eigenvectors]], [[Matrix Algebra Foundations for Multivariate Analysis]], [[System of Linear Equations]], [[Gaussian Elimination]]
