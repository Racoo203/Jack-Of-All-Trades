---
title: "Inner Product Space"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Inner Product and Orthogonality"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 2.1–2.4, 2.7"
tags: [linear-algebra, inner-product, orthogonality]
---
## Definition
An **inner product** on a real [[Vector Space]] $V$ is a function $\langle\cdot,\cdot\rangle:V\times V\to\mathbb{R}$ such that for all $u,v,w\in V$, $c\in\mathbb{R}$:
1. $\langle u,v\rangle=\langle v,u\rangle$ (symmetry)
2. $\langle u+v,w\rangle=\langle u,w\rangle+\langle v,w\rangle$ and $\langle cu,v\rangle=c\langle u,v\rangle$ (linearity in the first argument; with 1, bilinearity)
3. $\langle v,v\rangle\ge0$, with equality iff $v=\mathbf 0$ (positive definiteness)

$V$ with an inner product is an **inner product space**. It induces:
- **norm** $\lVert v\rVert=\sqrt{\langle v,v\rangle}$; a **unit vector** has $\lVert v\rVert=1$, and $v/\lVert v\rVert$ normalizes $v\neq\mathbf 0$;
- **distance** $d(u,v)=\lVert u-v\rVert$ (making $V$ a [[Metric Space]]);
- **angle** $\cos\theta=\dfrac{\langle u,v\rangle}{\lVert u\rVert\,\lVert v\rVert}$;
- **orthogonality** $u\perp v\iff\langle u,v\rangle=0$.

Standard examples: the dot product $\langle u,v\rangle=u^Tv=\sum u_iv_i$ on $\mathbb{R}^n$; a weighted product $u^TMv$ with $M$ symmetric positive definite; $\langle f,g\rangle=\int_a^b f(x)g(x)\,dx$ on $C[a,b]$ (and with a weight $w(x)>0$, $\int_a^b f g\,w\,dx$, which generates [[Orthogonal Polynomials]]).

## Properties
### Cauchy–Schwarz inequality
$\lvert\langle u,v\rangle\rvert\le\lVert u\rVert\,\lVert v\rVert$, with equality iff $u,v$ are dependent.
*Proof.* If $v=\mathbf 0$ both sides are 0. Otherwise, for all $t\in\mathbb{R}$,
$$0\le\lVert u-tv\rVert^2=\lVert u\rVert^2-2t\langle u,v\rangle+t^2\lVert v\rVert^2.$$
A quadratic in $t$ that is never negative has discriminant $\le0$: $4\langle u,v\rangle^2-4\lVert u\rVert^2\lVert v\rVert^2\le0$. Equality means the quadratic has a root $t_0$, i.e. $u=t_0v$.
This is what makes the angle formula legitimate ($\lvert\cos\theta\rvert\le1$); for random variables it is $\lvert\operatorname{Cov}(X,Y)\rvert\le\sigma_X\sigma_Y$, i.e. $\lvert\rho\rvert\le1$.

### Triangle inequality
$\lVert u+v\rVert\le\lVert u\rVert+\lVert v\rVert$.
*Proof.* $\lVert u+v\rVert^2=\lVert u\rVert^2+2\langle u,v\rangle+\lVert v\rVert^2\le\lVert u\rVert^2+2\lVert u\rVert\lVert v\rVert+\lVert v\rVert^2=(\lVert u\rVert+\lVert v\rVert)^2$ by Cauchy–Schwarz.

### Pythagorean theorem
If $u\perp v$ then $\lVert u+v\rVert^2=\lVert u\rVert^2+\lVert v\rVert^2$ (the cross term vanishes). It drives the best-approximation property of the [[Orthogonal Projection]].

### Norm properties
$\lVert cv\rVert=\lvert c\rvert\lVert v\rVert$; $\lVert v\rVert=0\iff v=\mathbf 0$; and the triangle inequality. Every inner-product norm also satisfies the parallelogram law $\lVert u+v\rVert^2+\lVert u-v\rVert^2=2\lVert u\rVert^2+2\lVert v\rVert^2$ (the $\ell_1$ and $\ell_\infty$ norms do not, so they come from no inner product).

## Examples
In $C[-1,1]$ with $\langle f,g\rangle=\int_{-1}^1 fg\,dx$: $\langle x,x^2\rangle=\int_{-1}^1x^3dx=0$, so $x\perp x^2$; $\lVert x\rVert^2=\int_{-1}^1x^2dx=\tfrac23$, so $x/\sqrt{2/3}$ is a unit vector. But $\langle 1,x^2\rangle=\tfrac23\neq0$, which is why Gram-Schmidt replaces $x^2$ by $x^2-\tfrac13$ (the Legendre direction, see [[Orthogonal Polynomials]]).

## See also
[[Orthonormal Basis]], [[Orthogonal Projection]], [[Gram-Schmidt Process]], [[Orthogonal Polynomials]], [[Metric Space]], [[Distance and Similarity Measures in Data Science]]
