---
title: "Gram-Schmidt Process"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Inner Product and Orthogonality"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 2.6; MA1036 Actividad 2 (base ortonormal)"
tags: [linear-algebra, orthogonality, algorithm]
---
## Definition
**Problem.** Given a [[Basis and Dimension|basis]] (or any independent set) $v_1,\dots,v_k$ of a subspace $W$ of an [[Inner Product Space]], produce an orthogonal / orthonormal basis of the same $W$.

**Algorithm.**
1. $w_1=v_1$.
2. For $j=2,\dots,k$: subtract from $v_j$ its [[Orthogonal Projection|projections]] onto the previous directions,
$$w_j=v_j-\sum_{i=1}^{j-1}\frac{\langle v_j,w_i\rangle}{\langle w_i,w_i\rangle}\,w_i .$$
3. Normalize: $u_j=w_j/\lVert w_j\rVert$.

## Properties
### Correctness
Invariant: after step $j$, $w_1,\dots,w_j$ are mutually orthogonal, nonzero, and $\operatorname{span}(w_1,\dots,w_j)=\operatorname{span}(v_1,\dots,v_j)$.
*Proof by induction.* Assume it holds for $j-1$. For $\ell<j$,
$$\langle w_j,w_\ell\rangle=\langle v_j,w_\ell\rangle-\sum_{i<j}\frac{\langle v_j,w_i\rangle}{\langle w_i,w_i\rangle}\langle w_i,w_\ell\rangle=\langle v_j,w_\ell\rangle-\langle v_j,w_\ell\rangle=0,$$
using orthogonality of the earlier $w_i$. $w_j\neq\mathbf 0$: otherwise $v_j\in\operatorname{span}(w_1,\dots,w_{j-1})=\operatorname{span}(v_1,\dots,v_{j-1})$, contradicting independence. Finally $w_j\in\operatorname{span}(v_1,\dots,v_j)$ and $v_j\in\operatorname{span}(w_1,\dots,w_j)$, so the spans agree.
If the input is dependent, some $w_j=\mathbf 0$; dropping it and continuing yields an orthogonal basis of the span.

### QR factorization
For $A=[v_1\cdots v_k]$ with independent columns, Gram-Schmidt gives $A=QR$ where $Q=[u_1\cdots u_k]$ has orthonormal columns and $R$ is upper triangular with $r_{ij}=\langle v_j,u_i\rangle$ ($i\le j$) and $r_{jj}=\lVert w_j\rVert>0$. Then least squares reduces to $R\hat x=Q^Tb$ (see [[Orthogonal Projection]]).

### Numerical note
Classical Gram-Schmidt loses orthogonality in floating point when the $v_j$ are nearly dependent. **Modified** Gram-Schmidt (subtract each projection from the running vector, one at a time) or Householder reflections are used in practice. Cost: about $2mk^2$ flops for $k$ vectors in $\mathbb{R}^m$.

### Function spaces
The same algorithm in $C[a,b]$ with $\langle f,g\rangle=\int_a^b fg\,w\,dx$, applied to $1,x,x^2,\dots$, produces families of [[Orthogonal Polynomials]] (Legendre for $w=1$ on $[-1,1]$).

## Examples
The course's Activity 2: orthonormalize $v_1=(1,-1,1)$, $v_2=(-2,3,-1)$, $v_3=(1,2,-4)$.
- $w_1=(1,-1,1)$, $\lVert w_1\rVert^2=3$.
- $\langle v_2,w_1\rangle=-2-3-1=-6$, so $w_2=v_2+2w_1=(0,1,1)$, $\lVert w_2\rVert^2=2$.
- $\langle v_3,w_1\rangle=1-2-4=-5$ and $\langle v_3,w_2\rangle=2-4=-2$, so
$$w_3=v_3+\tfrac53w_1+w_2=\left(\tfrac83,\tfrac43,-\tfrac43\right)=\tfrac43(2,1,-1).$$
- Normalized: $u_1=\tfrac1{\sqrt3}(1,-1,1)$, $u_2=\tfrac1{\sqrt2}(0,1,1)$, $u_3=\tfrac1{\sqrt6}(2,1,-1)$.
Check: $\langle w_1,w_3\rangle\propto2-1-1=0$, $\langle w_2,w_3\rangle\propto1-1=0$ ✓. Coordinates of $(5,6,2)$ in this basis are worked out in [[Orthonormal Basis]].

## See also
[[Orthonormal Basis]], [[Orthogonal Projection]], [[Orthogonal Polynomials]], [[Inner Product Space]], [[Linear Independence]]
