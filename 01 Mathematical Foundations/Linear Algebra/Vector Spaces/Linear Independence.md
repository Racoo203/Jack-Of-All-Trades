---
title: "Linear Independence"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Vector Spaces"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 1.3"
tags: [linear-algebra, vector-spaces]
---
## Definition
Vectors $v_1,\dots,v_k$ in a [[Vector Space]] are **linearly independent** if the only solution of
$$c_1v_1+c_2v_2+\cdots+c_kv_k=\mathbf 0$$
is the trivial one $c_1=\cdots=c_k=0$. Otherwise they are **linearly dependent**: some nontrivial combination equals $\mathbf 0$.

## Properties
### Dependence means redundancy
$v_1,\dots,v_k$ ($k\ge2$) are dependent iff some $v_j$ is a [[Linear Combination and Span|linear combination]] of the others.
*Proof.* If $\sum c_iv_i=\mathbf 0$ with $c_j\neq0$, then $v_j=-\sum_{i\neq j}(c_i/c_j)v_i$. Conversely, $v_j=\sum_{i\neq j}a_iv_i$ gives the nontrivial relation $\sum_{i\neq j}a_iv_i-v_j=\mathbf 0$.

### Matrix test in $\mathbb{R}^m$
With $A=[v_1\cdots v_k]$, independence $\iff$ $Ac=\mathbf 0$ has only $c=\mathbf 0$ $\iff$ every column of $A$ is a pivot column $\iff\operatorname{rank}A=k$. For $k=m$ (square $A$) this is $\det A\neq0$ (see [[Invertible Matrix Theorem]]).

### Quick facts
- Any set containing $\mathbf 0$ is dependent ($1\cdot\mathbf 0=\mathbf 0$).
- Two vectors are dependent iff one is a multiple of the other.
- More than $m$ vectors in $\mathbb{R}^m$ are always dependent: $Ac=\mathbf 0$ has more unknowns than equations, so a free variable exists. More generally, in a space of dimension $n$ any $n+1$ vectors are dependent ([[Basis and Dimension]]).
- Subsets of independent sets are independent; supersets of dependent sets are dependent.
- Nonzero mutually orthogonal vectors are independent (see [[Orthonormal Basis]]).
- Eigenvectors for distinct eigenvalues are independent (see [[Eigenvalues and Eigenvectors]]).

### Uniqueness of coordinates
If $v_1,\dots,v_k$ are independent and $v=\sum a_iv_i=\sum b_iv_i$, then $\sum(a_i-b_i)v_i=\mathbf 0$, so $a_i=b_i$. Independence is exactly what makes coordinates with respect to a [[Basis and Dimension|basis]] well defined.

## Examples
Are $v_1=(1,-1,1)$, $v_2=(-2,3,-1)$, $v_3=(1,2,-4)$ independent (the starting basis of the course's Gram-Schmidt activity)?
$$\det\begin{pmatrix}1&-2&1\\-1&3&2\\1&-1&-4\end{pmatrix}=1(-12+2)+2(4-2)+1(1-3)=-10+4-2=-8\neq0,$$
so they are independent and form a basis of $\mathbb{R}^3$.

In $P_2$: $1+x,\ x+x^2,\ 1+2x+x^2$ are dependent, since $(1+x)+(x+x^2)=1+2x+x^2$.

## See also
[[Linear Combination and Span]], [[Basis and Dimension]], [[Geometrically Independent vs Linearly Independent Vectors]], [[Invertible Matrix Theorem]], [[Gram-Schmidt Process]]
