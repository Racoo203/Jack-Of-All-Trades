---
title: "Basis and Dimension"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Vector Spaces"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 1.3–1.4"
tags: [linear-algebra, vector-spaces]
---
## Definition
A **basis** of a [[Vector Space]] $V$ is a set $B=\{v_1,\dots,v_n\}$ that is [[Linear Independence|linearly independent]] and [[Linear Combination and Span|spans]] $V$. The **dimension** $\dim V$ is the number of vectors in any basis ($\dim\{\mathbf 0\}=0$; $V$ is infinite-dimensional if no finite basis exists).

Given a basis $B$, every $v\in V$ has unique **coordinates** $[v]_B=(c_1,\dots,c_n)$ with $v=\sum c_iv_i$.

## Properties
### Replacement lemma: independent sets are no larger than spanning sets
If $V=\operatorname{span}(w_1,\dots,w_m)$ and $u_1,\dots,u_k\in V$ are independent, then $k\le m$.
*Proof sketch.* Write each $u_j=\sum_i a_{ij}w_i$, i.e. $U=WA$ with $A$ an $m\times k$ matrix. If $k>m$, the homogeneous system $Ac=\mathbf 0$ has a nontrivial solution $c$ (more unknowns than equations). Then $\sum_j c_ju_j=WAc=\mathbf 0$, contradicting independence.

### All bases have the same size
If $B_1$ ($n_1$ vectors) and $B_2$ ($n_2$ vectors) are bases, apply the lemma both ways: $n_1\le n_2$ and $n_2\le n_1$. So dimension is well defined.

### Consequences in a space of dimension $n$
- Any $n$ independent vectors form a basis; any $n$ spanning vectors form a basis (only one of the two conditions needs checking when the count is right).
- Any independent set extends to a basis; any spanning set shrinks to one (remove vectors that are combinations of the others).
- If $W$ is a [[Subspace]] of $V$, then $\dim W\le\dim V$, with equality iff $W=V$.

### Standard bases and dimensions
$\mathbb{R}^n$: $e_1,\dots,e_n$, $\dim n$. $P_n$: $1,x,\dots,x^n$, $\dim n+1$. $M_{m\times n}$: matrices $E_{ij}$, $\dim mn$. $C[a,b]$ and the space of all polynomials are infinite-dimensional.

### Basis of a span, null space and column space
For $A$ with columns $a_1,\dots,a_k$, row-reduce to echelon form. The pivot columns **of the original $A$** form a basis of $\operatorname{span}(a_1,\dots,a_k)$ (column space), so its dimension is $\operatorname{rank}A$. The null-space basis comes from writing the solution of $Ax=\mathbf 0$ in terms of the free variables; its dimension is $k-\operatorname{rank}A$, which is the [[Rank-Nullity Theorem]].

### Change of basis
If $P_{B}=[v_1\cdots v_n]$ has the basis vectors of $\mathbb{R}^n$ as columns, then $v=P_B[v]_B$, so $[v]_B=P_B^{-1}v$. With an [[Orthonormal Basis]], $P_B^{-1}=P_B^T$ and the coordinates are just inner products.

## Examples
Find a basis and the dimension of $W=\operatorname{span}\{(1,2,3),(2,4,6),(1,0,1),(2,2,4)\}$. Row-reducing the matrix with these columns:
$$\begin{pmatrix}1&2&1&2\\2&4&0&2\\3&6&1&4\end{pmatrix}\sim\begin{pmatrix}1&2&1&2\\0&0&-2&-2\\0&0&-2&-2\end{pmatrix}\sim\begin{pmatrix}1&2&1&2\\0&0&1&1\\0&0&0&0\end{pmatrix}.$$
Pivots in columns 1 and 3, so $\{(1,2,3),(1,0,1)\}$ is a basis and $\dim W=2$. (Indeed $(2,4,6)=2(1,2,3)$ and $(2,2,4)=(1,2,3)+(1,0,1)$.)

## See also
[[Linear Independence]], [[Linear Combination and Span]], [[Subspace]], [[Orthonormal Basis]], [[Rank-Nullity Theorem]], [[Linear Transformation]]
