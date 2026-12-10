---
title: "Line Integral"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Integral Theorems"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario P1 (3)"
tags: [vector-calculus, integration]
---
## Definition
Let $c:[a,b]\to\mathbb{R}^n$ be a $C^1$ path.
- **Scalar line integral** (mass, arc length): $\displaystyle\int_cf\,ds=\int_a^bf(c(t))\,\lVert c'(t)\rVert\,dt$.
- **Vector line integral** (work, circulation): $\displaystyle\int_cF\cdot ds=\int_a^bF(c(t))\cdot c'(t)\,dt$, also written $\int_cF_1\,dx+F_2\,dy+F_3\,dz$.

A closed path is written $\oint_c$; $\oint_cF\cdot ds$ is the **circulation** of $F$ around $c$.

## Properties
### Reparametrization
The scalar integral does not depend on the parametrization. The vector integral is unchanged by orientation-preserving reparametrizations and changes sign if the orientation is reversed: $\int_{-c}F\cdot ds=-\int_cF\cdot ds$. By the chain rule, if $p=c\circ h$ with $h'>0$, then $\int F(p)\cdot p'\,dt=\int F(c(h))\cdot c'(h)h'\,dt$, which is the substitution $s=h(t)$.

### Fundamental theorem for gradients
If $F=\nabla f$ with $f\in C^1$, then
$$\int_c\nabla f\cdot ds=f(c(b))-f(c(a)).$$
*Proof.* $\frac{d}{dt}f(c(t))=\nabla f(c(t))\cdot c'(t)$; integrate from $a$ to $b$.
So for gradient fields the integral depends only on the endpoints, and $\oint\nabla f\cdot ds=0$.

### Conservative fields: equivalent conditions
On a connected open set, for a $C^1$ field $F$ the following are equivalent: (i) $F=\nabla f$; (ii) $\oint_cF\cdot ds=0$ for every closed curve; (iii) $\int_cF\cdot ds$ is path-independent. If the domain is simply connected, they are also equivalent to (iv) $\nabla\times F=0$ (see [[Curl]]). To find the potential, integrate $f_x=F_1$ in $x$ and match the other components.

### Link to the integral theorems
[[Green's Theorem]] and [[Stokes' Theorem]] convert a closed line integral into a surface integral of the curl, which is the standard way to evaluate hard circulations.

## Examples
$F=(y,x,0)$ along the helix $c(t)=(\cos t,\sin t,t)$, $t\in[0,\pi]$:
$$\int_cF\cdot ds=\int_0^\pi(\sin t,\cos t,0)\cdot(-\sin t,\cos t,1)\,dt=\int_0^\pi(\cos^2t-\sin^2t)\,dt=\int_0^\pi\cos2t\,dt=0.$$
Check with a potential: $F=\nabla(xy)$, and $xy$ is $0$ at both endpoints $(1,0,0)$ and $(-1,0,\pi)$ ✓.

## See also
[[Gradient]], [[Curl]], [[Green's Theorem]], [[Stokes' Theorem]], [[Surface Integral]], [[Cauchy's Integral Theorem]]
