---
title: "Rank-Nullity Theorem"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Linear Transformations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 4.4 (Teorema de la Dimensión)"
tags: [linear-algebra, linear-maps]
---
## Definition
Let $T:V\to W$ be a [[Linear Transformation]] with $V$ finite-dimensional. Then
$$\dim\ker T+\dim\operatorname{im}T=\dim V,$$
i.e. nullity + rank = dimension of the domain. For a matrix $A\in M_{m\times n}$: $\dim\operatorname{null}(A)+\operatorname{rank}(A)=n$. The course calls this the *Teorema de la Dimensión*.

## Properties
### Proof
Let $k=\dim\ker T$ and take a basis $u_1,\dots,u_k$ of $\ker T$. Extend it to a basis $u_1,\dots,u_k,v_1,\dots,v_r$ of $V$ (possible by [[Basis and Dimension]]), so $\dim V=k+r$. Claim: $T(v_1),\dots,T(v_r)$ is a basis of $\operatorname{im}T$.
- *Spanning.* Any $v=\sum a_iu_i+\sum b_jv_j$ has $T(v)=\sum b_jT(v_j)$, since $T(u_i)=\mathbf 0$.
- *Independence.* If $\sum b_jT(v_j)=\mathbf 0$ then $T(\sum b_jv_j)=\mathbf 0$, so $\sum b_jv_j\in\ker T$, i.e. $\sum b_jv_j=\sum a_iu_i$. Independence of the whole basis forces all $b_j=0$ (and $a_i=0$).
Hence $\dim\operatorname{im}T=r=\dim V-k$.

### Matrix view
Row reduction makes it a counting statement: every column of $A$ is either a pivot column (counted by rank) or corresponds to a free variable (one kernel basis vector each).

### Consequences
- For square $A$ ($n\times n$): $\ker A=\{\mathbf 0\}\iff\operatorname{rank}A=n\iff A$ invertible ([[Invertible Matrix Theorem]]).
- $\operatorname{rank}A=\operatorname{rank}A^T$ (row rank = column rank), so also $\dim\operatorname{null}(A^T)=m-\operatorname{rank}A$. The four fundamental subspaces satisfy $\operatorname{null}(A)=\operatorname{row}(A)^\perp$ in $\mathbb{R}^n$ and $\operatorname{null}(A^T)=\operatorname{col}(A)^\perp$ in $\mathbb{R}^m$.
- A homogeneous system with more unknowns than equations ($n>m$) has nontrivial solutions: nullity $\ge n-m>0$.
- $\operatorname{rank}(AB)\le\min(\operatorname{rank}A,\operatorname{rank}B)$.

### Data-analysis reading
For a centred data matrix $X_{n\times p}$, $\operatorname{rank}X\le\min(n-1,p)$; if $p>n-1$ the sample covariance matrix $S=\frac{1}{n-1}X^TX$ is singular and some [[Principal Component Analysis|principal components]] have zero variance.

## Examples
$A=\begin{pmatrix}1&2&1&2\\2&4&0&2\\3&6&1&4\end{pmatrix}$ (from [[Basis and Dimension]]): rank 2 (pivots in columns 1 and 3), so nullity $=4-2=2$. Kernel: $x_3=-x_4$, $x_1=-2x_2-x_3-2x_4=-2x_2-x_4$, giving $\ker A=\operatorname{span}\{(-2,1,0,0),(-1,0,-1,1)\}$ ✓.

## See also
[[Kernel and Image]], [[Linear Transformation]], [[Basis and Dimension]], [[Invertible Matrix Theorem]], [[Orthogonal Projection]]
