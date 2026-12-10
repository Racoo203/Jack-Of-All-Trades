---
title: "Normed Vector Space"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_name: "Mathematical Methods for Physics"
unit: "Vector Spaces"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Tarea 4 (espacios vectoriales normados de funciones)"
tags: [linear-algebra, functional-analysis, normed-spaces]
---
## Definition
A **norm** on a real or complex [[Vector Space]] $E$ is a function $\lVert\cdot\rVert:E\to[0,\infty)$ such that for all $v,w\in E$ and scalars $\lambda$:
1. $\lVert v\rVert=0\Rightarrow v=\mathbf 0$ (definiteness),
2. $\lVert\lambda v\rVert=\lvert\lambda\rvert\,\lVert v\rVert$ (homogeneity),
3. $\lVert v+w\rVert\le\lVert v\rVert+\lVert w\rVert$ (triangle inequality).

$(E,\lVert\cdot\rVert)$ is a **normed vector space**. It is a [[Metric Space]] with $d(v,w)=\lVert v-w\rVert$. A **Banach space** is a complete one (every Cauchy sequence converges).

Notation: homework 4's triangle inequality is printed as $\lVert v+w\rVert\le\lVert x\rVert+\lVert y\rVert$; that is a typo for $\lVert v\rVert+\lVert w\rVert$.

## Properties
### Spaces from homework 4
- **Sequences** $\ell=\{f:\mathbb{N}\to\mathbb{C}\}$ with entrywise operations form a vector space ("infinite vectors").
- **Functions** $\mathcal{F}(E)=\{f:E\to\mathbb{C}\}$ on an open $E\subseteq\mathbb{C}$ form a vector space under pointwise operations. The continuous functions $C(E)$ are a [[Subspace]] (sums and scalar multiples of continuous functions are continuous), and the polynomials $P[z](E)$ are a subspace of $C(E)$.
- **No finite basis.** $1,z,z^2,\dots$ are linearly independent on any open set (a nonzero polynomial has finitely many roots), so $P[z](E)$, and hence $C(E)$, are infinite-dimensional ([[Basis and Dimension]]).

### $\ell^2$ is a normed space
$\ell^2=\{(z_n):\sum\lvert z_n\rvert^2<\infty\}$ with $\lVert z\rVert_2=\left(\sum_{n=1}^\infty\lvert z_n\rvert^2\right)^{1/2}$.
*Closure under addition and the triangle inequality.* For finite sums, Cauchy–Schwarz ([[Inner Product Space]]) gives Minkowski's inequality $\left(\sum_{n\le N}\lvert z_n+w_n\rvert^2\right)^{1/2}\le\left(\sum_{n\le N}\lvert z_n\rvert^2\right)^{1/2}+\left(\sum_{n\le N}\lvert w_n\rvert^2\right)^{1/2}\le\lVert z\rVert_2+\lVert w\rVert_2$. The left side is increasing in $N$ and bounded, so letting $N\to\infty$ shows $z+w\in\ell^2$ and the triangle inequality. Homogeneity and definiteness are immediate. In fact $\ell^2$ is an inner product space with $\langle z,w\rangle=\sum z_n\bar w_n$, and it is complete (a Hilbert space).

### $L^2$
For square-integrable $f:\mathbb{R}\to\mathbb{R}$, $\lVert f\rVert_2=\left(\int_{\mathbb{R}}\lvert f\rvert^2dx\right)^{1/2}$ satisfies homogeneity and the triangle inequality by the same Cauchy–Schwarz argument. Definiteness fails for arbitrary functions: a function that is nonzero at a single point has norm $0$. So one either restricts to continuous functions (as homework 4 hints) or identifies functions that agree almost everywhere, which gives the Hilbert space $L^2$. Hence the homework's note that the norm is "the value of the integral" (more precisely, its square root).

### Other norms
$\lVert v\rVert_1=\sum\lvert v_i\rvert$, $\lVert v\rVert_\infty=\max\lvert v_i\rvert$, $\lVert v\rVert_p=(\sum\lvert v_i\rvert^p)^{1/p}$. Only $p=2$ comes from an inner product (parallelogram law). On a finite-dimensional space all norms are equivalent; on infinite-dimensional ones they are not. Compare [[Equivalent Metrics]].

### Why the course needs it
[[Fourier Series]] are best approximations in the $L^2$ norm, and their convergence is convergence in that norm.

## Examples
$z_n=1/n$ is in $\ell^2$ ($\sum1/n^2=\pi^2/6$, so $\lVert z\rVert_2=\pi/\sqrt6$) but not in $\ell^1$ ($\sum1/n$ diverges).

## See also
[[Inner Product Space]], [[Vector Space]], [[Metric Space]], [[Equivalent Metrics]], [[Fourier Series]]
