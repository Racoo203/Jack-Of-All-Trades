---
title: "Orthonormal Basis"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Inner Product and Orthogonality"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 2.4, 2.6; MA1036 Actividad 2 (base ortonormal)"
tags: [linear-algebra, orthogonality]
---
## Definition
In an [[Inner Product Space]], a set $\{u_1,\dots,u_k\}$ is **orthogonal** if $\langle u_i,u_j\rangle=0$ for $i\neq j$, and **orthonormal** if moreover each $\lVert u_i\rVert=1$, i.e. $\langle u_i,u_j\rangle=\delta_{ij}$. An **orthonormal basis** is an orthonormal set that is a [[Basis and Dimension|basis]].

A square matrix $Q$ whose columns are an orthonormal basis of $\mathbb{R}^n$ is an **orthogonal matrix**: $Q^TQ=QQ^T=I$, i.e. $Q^{-1}=Q^T$.

## Properties
### Orthogonal sets of nonzero vectors are independent
If $\sum c_iu_i=\mathbf 0$, take the inner product with $u_j$: $\sum_i c_i\langle u_i,u_j\rangle=c_j\lVert u_j\rVert^2=0$, so $c_j=0$. Hence $n$ nonzero orthogonal vectors in an $n$-dimensional space are automatically a basis.

### Coordinates are inner products (Fourier coefficients)
If $\{u_1,\dots,u_n\}$ is an orthonormal basis, then for every $v$
$$v=\sum_{i=1}^n\langle v,u_i\rangle\,u_i.$$
*Proof.* Write $v=\sum c_iu_i$ and take the inner product with $u_j$: $\langle v,u_j\rangle=c_j$. For an orthogonal (not normalized) basis, $c_j=\langle v,u_j\rangle/\lVert u_j\rVert^2$. No linear system needs solving.

### Parseval's identity
$\lVert v\rVert^2=\sum_i\langle v,u_i\rangle^2$, and more generally $\langle v,w\rangle=\sum_i\langle v,u_i\rangle\langle w,u_i\rangle$: in orthonormal coordinates the inner product becomes the dot product.

### Orthogonal matrices preserve geometry
$\langle Qx,Qy\rangle=x^TQ^TQy=x^Ty$, so $Q$ preserves lengths, angles and distances (rotations and reflections). $\det Q=\pm1$ because $\det(Q^T)\det(Q)=\det I=1$. Every eigenvalue satisfies $\lvert\lambda\rvert=1$.

### Construction
Any basis can be converted into an orthonormal one with the [[Gram-Schmidt Process]]. For symmetric matrices, the [[Spectral Theorem]] provides an orthonormal basis of eigenvectors.

## Examples
From the course's activity: Gram-Schmidt applied to $(1,-1,1),(-2,3,-1),(1,2,-4)$ gives
$$u_1=\tfrac{1}{\sqrt3}(1,-1,1),\quad u_2=\tfrac{1}{\sqrt2}(0,1,1),\quad u_3=\tfrac{1}{\sqrt6}(2,1,-1).$$
Coordinates of $y=(5,6,2)$: $\langle y,u_1\rangle=\tfrac{5-6+2}{\sqrt3}=\tfrac{1}{\sqrt3}$, $\langle y,u_2\rangle=\tfrac{8}{\sqrt2}=4\sqrt2$, $\langle y,u_3\rangle=\tfrac{10+6-2}{\sqrt6}=\tfrac{14}{\sqrt6}$.
Check with Parseval: $\tfrac13+32+\tfrac{196}{6}=\tfrac{2+192+196}{6}=65=5^2+6^2+2^2$ ✓.

## See also
[[Inner Product Space]], [[Gram-Schmidt Process]], [[Orthogonal Projection]], [[Spectral Theorem]], [[Basis and Dimension]]
