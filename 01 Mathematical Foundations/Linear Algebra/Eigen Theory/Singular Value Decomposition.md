---
title: "Singular Value Decomposition"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 4 - Algoritmo Mapper"
unit: "Eigen Theory"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: DimensionReduction notebook (TruncatedSVD, LSA); Strang, Introduction to Linear Algebra; Eckart and Young (1936)"
tags: [linear-algebra, eigen-theory, models-tda]
---

## Definition
Every real $m\times n$ matrix $A$ of rank $r$ factors as
$$
A=U\Sigma V^\top ,
$$
where $U\in\mathbb R^{m\times m}$ and $V\in\mathbb R^{n\times n}$ are orthogonal and $\Sigma\in\mathbb R^{m\times n}$ is diagonal with **singular values** $\sigma_1\ge\cdots\ge\sigma_r>0$ followed by zeros. The columns $v_i$ of $V$ (right singular vectors) are eigenvectors of $A^\top A$, the columns $u_i$ of $U$ (left singular vectors) are eigenvectors of $AA^\top$, and $\sigma_i^2$ are the non-zero [[Eigenvalues and Eigenvectors|eigenvalues]] of both.

## Properties
### Existence
$A^\top A$ is symmetric and positive semidefinite, since $x^\top A^\top Ax=\lVert Ax\rVert^2\ge0$. By the [[Spectral Theorem]] it has an [[Orthonormal Basis]] of eigenvectors $v_1,\dots,v_n$ with eigenvalues $\sigma_1^2\ge\cdots\ge\sigma_r^2>0=\sigma_{r+1}^2=\cdots$. For $i\le r$ define $u_i=Av_i/\sigma_i$. These are orthonormal:
$$
u_i^\top u_j=\frac{v_i^\top A^\top Av_j}{\sigma_i\sigma_j}=\frac{\sigma_j^2\,v_i^\top v_j}{\sigma_i\sigma_j}=\delta_{ij}.
$$
Extend $u_1,\dots,u_r$ to an orthonormal basis of $\mathbb R^m$. For $i>r$, $\lVert Av_i\rVert^2=\sigma_i^2=0$, so $Av_i=0$. Thus $Av_i=\sigma_iu_i$ for every $i$, i.e. $AV=U\Sigma$, and $A=U\Sigma V^\top$ because $V$ is orthogonal.

### Fundamental subspaces
The rank equals the number of non-zero singular values. $u_1,\dots,u_r$ span the column space and $v_{r+1},\dots,v_n$ span the null space (see [[Kernel and Image]]). This is consistent with the [[Rank-Nullity Theorem]].

### Outer-product form and best low-rank approximation
$$
A=\sum_{i=1}^r\sigma_i\,u_iv_i^\top,\qquad A_k=\sum_{i=1}^k\sigma_i\,u_iv_i^\top .
$$
<!-- ADDED: canonical, not in course sources -->
**Eckart-Young theorem**: among all matrices of rank at most $k$, $A_k$ minimises both the spectral and the Frobenius error, with
$$
\lVert A-A_k\rVert_2=\sigma_{k+1},\qquad \lVert A-A_k\rVert_F=\Big(\sum_{i>k}\sigma_i^2\Big)^{1/2}.
$$

### Relation to PCA
If $X$ is a column-centred data matrix with $X=U\Sigma V^\top$, then the sample covariance is $X^\top X/(n-1)=V\,\frac{\Sigma^2}{n-1}V^\top$. The principal directions are the columns of $V$, the scores are $U\Sigma$, and component $i$ has variance $\sigma_i^2/(n-1)$ (see [[Principal Component Analysis]]). Computing PCA through the SVD avoids forming $X^\top X$ and is numerically more stable.

### Truncated SVD and latent semantic analysis
`TruncatedSVD` in scikit-learn computes only the top $k$ triplets and does not centre the data, so it works directly on large sparse matrices. Applied to a TF-IDF matrix it is **latent semantic analysis (LSA)**. The course notebook reduced the microbiome TF-IDF matrix to $50$ components this way. Without centring, the first component mostly tracks the overall magnitude of each row, which is the practical difference from PCA.

## Examples
$A=\begin{pmatrix}3&0\\4&5\end{pmatrix}$, so $A^\top A=\begin{pmatrix}25&20\\20&25\end{pmatrix}$ with eigenvalues $45$ and $5$.
- Singular values: $\sigma_1=3\sqrt5\approx6.708$ and $\sigma_2=\sqrt5\approx2.236$.
- Right singular vectors: $v_1=(1,1)/\sqrt2$ and $v_2=(1,-1)/\sqrt2$.
- Left singular vectors: $u_1=Av_1/\sigma_1=(3,9)/(3\sqrt{10})=(1,3)/\sqrt{10}$ and $u_2=Av_2/\sigma_2=(3,-1)/\sqrt{10}$.

The best rank-1 approximation $\sigma_1u_1v_1^\top$ has Frobenius error $\sigma_2=\sqrt5$.

## See also
[[Spectral Theorem]], [[Eigenvalues and Eigenvectors]], [[Principal Component Analysis]], [[Multidimensional Scaling]], [[Non-negative Matrix Factorization]], [[Orthonormal Basis]], [[Condition Number]]
