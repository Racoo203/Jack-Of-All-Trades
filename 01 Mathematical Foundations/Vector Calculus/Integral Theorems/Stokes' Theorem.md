---
title: "Stokes' Theorem"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Integral Theorems"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario P1 (8); Marsden & Tromba (3e) §8.2 exercise list (T3)"
tags: [vector-calculus, integral-theorems]
---
## Definition
Let $S$ be an oriented, piecewise-smooth surface with boundary $\partial S$ a piecewise-$C^1$ closed curve, oriented compatibly with $S$ (right-hand rule: walking along $\partial S$ with your head along the normal, $S$ is on your left). If $F$ is $C^1$ on an open set containing $S$,
$$\iint_S(\nabla\times F)\cdot dS=\oint_{\partial S}F\cdot ds .$$

## Properties
### Proof for a graph surface (reduction to Green)
Let $S$ be the graph $z=g(x,y)$ over a region $D$ to which [[Green's Theorem]] applies, with upward normal, so $dS=(-g_x,-g_y,1)\,dx\,dy$. Do the $F=(F_1,0,0)$ part (the others are analogous). The left side: $\nabla\times F=(0,\partial_zF_1,-\partial_yF_1)$, so
$$\iint_S(\nabla\times F)\cdot dS=\iint_D\big(-\partial_zF_1\,g_y-\partial_yF_1\big)\,dx\,dy=-\iint_D\frac{\partial}{\partial y}\big[F_1(x,y,g(x,y))\big]\,dx\,dy$$
by the chain rule. The right side: if $(x(t),y(t))$ traces $\partial D$, then $\partial S$ is $(x,y,g(x,y))$ and $\oint_{\partial S}F_1\,dx=\oint_{\partial D}F_1(x,y,g(x,y))\,dx$, which by Green equals $-\iint_D\partial_y[F_1(x,y,g)]\,dx\,dy$. Equal. General surfaces are pieced together from graphs, and the integrals along the interior seams cancel.

### Consequences
- **Surface independence.** The flux of $\nabla\times F$ through $S$ depends only on $\partial S$. Choose the easiest surface with the same boundary (often a flat disc).
- **Closed surfaces.** If $S$ has no boundary (a sphere), $\iint_S(\nabla\times F)\cdot dS=0$, consistent with $\nabla\cdot(\nabla\times F)=0$ and the [[Divergence Theorem]].
- **Irrotational ⇒ conservative** on simply connected domains: every closed curve bounds a surface, on which $\nabla\times F=0$ gives zero circulation (see [[Line Integral]]).
- **Meaning of curl.** Shrinking $S$ to a point gives the circulation-per-area interpretation of [[Curl]].
- Physics: Ampère's law $\oint B\cdot ds=\mu_0I$ is the integral form of $\nabla\times B=\mu_0J$; Faraday's law likewise.

## Examples
$F=(-y,x,z)$, $S$ the upper hemisphere $x^2+y^2+z^2=1$, $z\ge0$, outward normal. Boundary: the unit circle $c(t)=(\cos t,\sin t,0)$, counterclockwise.
$$\oint_cF\cdot ds=\int_0^{2\pi}(-\sin t,\cos t,0)\cdot(-\sin t,\cos t,0)\,dt=2\pi .$$
Via the flat disc with the same boundary: $\nabla\times F=(0,0,2)$, flux through the unit disc with normal $e_3$ is $2\cdot\pi=2\pi$ ✓.

## See also
[[Green's Theorem]], [[Divergence Theorem]], [[Curl]], [[Surface Integral]], [[Line Integral]], [[Helmholtz Decomposition]]
