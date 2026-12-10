---
title: "Spectral Theorem"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Eigen Theory"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 3, Tema 5 (ACP)"
tags: [linear-algebra, eigen-theory, spectral-theory]
---
## Definition
**Spectral Theorem (real symmetric matrices).** If $A\in M_{n\times n}(\mathbb{R})$ is symmetric ($A=A^T$), then:
1. all eigenvalues of $A$ are real;
2. eigenvectors for distinct eigenvalues are orthogonal;
3. $A$ is **orthogonally diagonalizable**: there is an orthogonal $Q$ ($Q^TQ=I$) and a real diagonal $\Lambda$ with
$$A=Q\Lambda Q^T=\sum_{i=1}^n\lambda_i\,q_iq_i^T .$$
Conversely, any orthogonally diagonalizable matrix is symmetric, since $(Q\Lambda Q^T)^T=Q\Lambda Q^T$.

The sum form is the **spectral decomposition**: $A$ is a weighted sum of rank-one [[Orthogonal Projection|orthogonal projections]] $q_iq_i^T$ onto its eigen-directions.

## Properties
### Proof of 1 (real eigenvalues)
Let $Av=\lambda v$ with $v\in\mathbb{C}^n\setminus\{\mathbf 0\}$. Then $\bar v^TAv=\lambda\,\bar v^Tv=\lambda\lVert v\rVert^2$. Taking the conjugate transpose of the scalar and using $\bar A=A$, $A^T=A$: $\overline{\bar v^TAv}=v^TA\bar v=(v^TA\bar v)^T=\bar v^TA^Tv=\bar v^TAv$. So $\bar v^TAv$ is real, hence $\lambda=\bar v^TAv/\lVert v\rVert^2$ is real.

### Proof of 2 (orthogonality)
If $Au=\lambda u$, $Av=\mu v$, $\lambda\neq\mu$: $\lambda\langle u,v\rangle=\langle Au,v\rangle=u^TA^Tv=u^TAv=\mu\langle u,v\rangle$, so $(\lambda-\mu)\langle u,v\rangle=0$ and $\langle u,v\rangle=0$.

### Proof sketch of 3 (by induction on $n$)
Take a real eigenvalue $\lambda_1$ (by 1) with unit eigenvector $q_1$. $W=q_1^\perp$ is invariant under $A$: if $w\perp q_1$, then $\langle Aw,q_1\rangle=\langle w,Aq_1\rangle=\lambda_1\langle w,q_1\rangle=0$. The restriction of $A$ to $W$ is symmetric with respect to the inherited inner product, so by induction $W$ has an [[Orthonormal Basis]] of eigenvectors $q_2,\dots,q_n$. Together with $q_1$ they form an orthonormal eigenbasis. (Within a repeated eigenvalue, the [[Gram-Schmidt Process]] orthonormalizes the eigenspace.)

### Consequences used elsewhere in the vault
- **Quadratic forms**: with $y=Q^Tx$, $x^TAx=\sum\lambda_iy_i^2$. So definiteness is read from the signs of the eigenvalues ([[Definiteness of Quadratic Forms]]), and $\max_{\lVert x\rVert=1}x^TAx=\lambda_{\max}$, attained at its eigenvector (Rayleigh quotient).
- **PCA**: the covariance matrix $S$ is symmetric positive semidefinite, so it has an orthonormal eigenbasis with $\lambda_i\ge0$. The direction of maximum variance of the projected data $Xw$ ($\lVert w\rVert=1$) is the top eigenvector; the share of variance it captures is $\lambda_1/\sum_i\lambda_i=\lambda_1/\operatorname{tr}S$. This is exactly the course's employee-ranking problem: centre the data, form $S$, take the leading eigenvector $q_1$, score each employee by $Xq_1$, sort. See [[Principal Component Analysis]].
- **Matrix functions**: $A^{1/2}=Q\Lambda^{1/2}Q^T$ for $A\succeq0$ (used for Mahalanobis whitening; see [[Matrix Algebra Foundations for Multivariate Analysis]]).
- **Singular value decomposition**: applying the theorem to $A^TA$ gives the SVD of any matrix.

### What fails without symmetry
A non-symmetric matrix may have complex eigenvalues, non-orthogonal eigenvectors, or too few eigenvectors (see [[Diagonalization]]). The complex analogue of the theorem holds for Hermitian ($A=\bar A^T$) and, more generally, normal ($AA^*=A^*A$) matrices with unitary $Q$.

## Examples
$S=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ (a covariance matrix of two equally variable, positively correlated indicators). $\lambda^2-4\lambda+3=0$, so $\lambda_1=3$, $\lambda_2=1$, with orthonormal eigenvectors $q_1=\tfrac1{\sqrt2}(1,1)$, $q_2=\tfrac1{\sqrt2}(-1,1)$. Then
$$S=3\cdot\tfrac12\begin{pmatrix}1&1\\1&1\end{pmatrix}+1\cdot\tfrac12\begin{pmatrix}1&-1\\-1&1\end{pmatrix}\ \checkmark .$$
The first principal component is the equal-weight index $(x_1+x_2)/\sqrt2$ and explains $3/(3+1)=75\%$ of the total variance.

## See also
[[Eigenvalues and Eigenvectors]], [[Diagonalization]], [[Orthonormal Basis]], [[Principal Component Analysis]], [[Definiteness of Quadratic Forms]], [[Matrix Algebra Foundations for Multivariate Analysis]], [[Spectral Decomposition of a Transition Matrix]]
