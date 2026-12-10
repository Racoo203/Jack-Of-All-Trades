---
title: "Subspace"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Vector Spaces"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 1"
tags: [linear-algebra, vector-spaces]
---
## Definition
A subset $W$ of a [[Vector Space]] $V$ is a **subspace** if $W$ is itself a vector space under the operations of $V$.

**Subspace test.** $W\subseteq V$ is a subspace iff
1. $W\neq\varnothing$ (equivalently, $\mathbf 0\in W$),
2. $u,v\in W\Rightarrow u+v\in W$,
3. $v\in W,\ a\in\mathbb{F}\Rightarrow av\in W$.

(Conditions 2–3 can be merged: $au+bv\in W$ for all $u,v\in W$, scalars $a,b$.)

## Properties
### Proof of the subspace test
Necessity is clear. For sufficiency: the axioms that are identities (commutativity, associativity, distributivity, $1v=v$) hold in $W$ because they hold in $V$. Closure is assumed. Pick any $w\in W$; then $0w=\mathbf 0\in W$ by condition 3 (using $0v=\mathbf 0$, see [[Vector Space]]), and $(-1)w=-w\in W$. So the zero vector and inverses lie in $W$.

### Intersections and sums
If $W_1,W_2$ are subspaces, so are $W_1\cap W_2$ and $W_1+W_2=\{w_1+w_2\}$. The union $W_1\cup W_2$ is a subspace only if one contains the other (two distinct lines through the origin in $\mathbb{R}^2$: their union is not closed under addition).

### Where subspaces come from
- Every span is a subspace (see [[Linear Combination and Span]]).
- For a matrix $A_{m\times n}$: the **null space** $\{x: Ax=\mathbf 0\}\subseteq\mathbb{R}^n$ and the **column space** $\{Ax\}\subseteq\mathbb{R}^m$ are subspaces; for a map these are the [[Kernel and Image]].
- Eigenspaces $E_\lambda=\ker(A-\lambda I)$ (see [[Eigenvalues and Eigenvectors]]).
- The orthogonal complement $W^\perp$ of any subspace (see [[Orthogonal Projection]]).

### Subspaces of $\mathbb{R}^3$
Exactly: $\{\mathbf 0\}$, lines through the origin, planes through the origin, and $\mathbb{R}^3$ (dimensions 0–3, by [[Basis and Dimension]]).

## Examples
$W=\{A\in M_{2\times2}: A^T=A\}$ is a subspace: $0^T=0$; $(A+B)^T=A^T+B^T=A+B$; $(aA)^T=aA^T=aA$. A basis is $\begin{pmatrix}1&0\\0&0\end{pmatrix},\begin{pmatrix}0&1\\1&0\end{pmatrix},\begin{pmatrix}0&0\\0&1\end{pmatrix}$, so $\dim W=3$.

$\{A: \det A=0\}$ is **not** a subspace: $\begin{pmatrix}1&0\\0&0\end{pmatrix}+\begin{pmatrix}0&0\\0&1\end{pmatrix}=I$, which has determinant 1.

## See also
[[Vector Space]], [[Linear Combination and Span]], [[Kernel and Image]], [[Basis and Dimension]], [[Orthogonal Projection]]
