---
title: "Kernel and Image"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Linear Transformations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 4.3"
tags: [linear-algebra, linear-maps]
---
## Definition
For a [[Linear Transformation]] $T:V\to W$:
- **kernel** (null space; Spanish *núcleo*): $\ker T=\{v\in V: T(v)=\mathbf 0\}$;
- **image** (range; *imagen*): $\operatorname{im}T=\{T(v): v\in V\}$.

$\dim\ker T$ is the **nullity** and $\dim\operatorname{im}T$ the **rank** of $T$. For $T(x)=Ax$, $\ker T=\operatorname{null}(A)$ and $\operatorname{im}T=\operatorname{col}(A)$, the span of the columns of $A$.

## Properties
### Both are subspaces
$\ker T\subseteq V$: $T(\mathbf 0)=\mathbf 0$, and if $T(u)=T(v)=\mathbf 0$ then $T(au+bv)=a\mathbf 0+b\mathbf 0=\mathbf 0$. $\operatorname{im}T\subseteq W$: $T(u)+T(v)=T(u+v)$ and $cT(v)=T(cv)$. Both pass the [[Subspace]] test.

### Injectivity is a kernel condition
$T$ is one-to-one iff $\ker T=\{\mathbf 0\}$.
*Proof.* If $T$ is injective and $T(v)=\mathbf 0=T(\mathbf 0)$, then $v=\mathbf 0$. Conversely, $T(u)=T(v)\Rightarrow T(u-v)=\mathbf 0\Rightarrow u-v\in\ker T=\{\mathbf 0\}$.

### Structure of solution sets
If $Ax_p=b$, then the full solution set of $Ax=b$ is $x_p+\operatorname{null}(A)$: every solution differs from $x_p$ by a kernel element. (Same structure as "particular + homogeneous" for linear ODEs.)

### Surjectivity is an image condition
$T:V\to W$ is onto iff $\operatorname{im}T=W$, iff $\operatorname{rank}T=\dim W$ (for matrices: a pivot in every row).

### Dimensions add up
$\dim\ker T+\dim\operatorname{im}T=\dim V$: the [[Rank-Nullity Theorem]]. Consequences: a map $\mathbb{R}^n\to\mathbb{R}^m$ with $n>m$ cannot be injective; with $n<m$ it cannot be surjective; with $n=m$ injective $\iff$ surjective.

### Eigenspaces are kernels
$E_\lambda=\ker(A-\lambda I)$, see [[Eigenvalues and Eigenvectors]].

### Computing bases
Row-reduce $A$. The **image**: the pivot columns of the original $A$. The **kernel**: solve $Ax=\mathbf 0$, write the basic variables in terms of the free ones, and read off one basis vector per free variable.

## Examples
$T(x,y,z)=(x+2y+3z,\ 2x+4y+6z)$ with $[T]=\begin{pmatrix}1&2&3\\2&4&6\end{pmatrix}\sim\begin{pmatrix}1&2&3\\0&0&0\end{pmatrix}$.
- Kernel: $x=-2y-3z$ with $y,z$ free, so $\ker T=\operatorname{span}\{(-2,1,0),(-3,0,1)\}$, nullity 2 (a plane in $\mathbb{R}^3$).
- Image: one pivot column, so $\operatorname{im}T=\operatorname{span}\{(1,2)\}$, rank 1 (a line in $\mathbb{R}^2$).
- Check: $2+1=3=\dim\mathbb{R}^3$ ✓. $T$ is neither injective nor surjective.

## See also
[[Linear Transformation]], [[Rank-Nullity Theorem]], [[Subspace]], [[Basis and Dimension]], [[Invertible Matrix Theorem]]
