---
title: "Green's Theorem"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Integral Theorems"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Formulario P1 (7); Marsden & Tromba (3e) §8.1 exercise list (T3)"
tags: [vector-calculus, integral-theorems]
---
## Definition
Let $D\subset\mathbb{R}^2$ be a bounded region whose boundary $\partial D$ consists of finitely many piecewise-$C^1$ simple closed curves, **positively oriented** (the region stays on the left as you walk the boundary). If $P,Q$ are $C^1$ on an open set containing $D$, then
$$\oint_{\partial D}P\,dx+Q\,dy=\iint_D\left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right)dA .$$

## Properties
### Proof for a region that is both type I and type II
Split the statement into $\oint P\,dx=-\iint P_y\,dA$ and $\oint Q\,dy=\iint Q_x\,dA$. For the first, write $D=\{a\le x\le b,\ \varphi_1(x)\le y\le\varphi_2(x)\}$. By the fundamental theorem of calculus,
$$-\iint_DP_y\,dA=-\int_a^b\big[P(x,\varphi_2(x))-P(x,\varphi_1(x))\big]dx .$$
On the boundary, the bottom curve $y=\varphi_1(x)$ is traversed left to right and contributes $\int_a^bP(x,\varphi_1(x))\,dx$. The top curve is traversed right to left and contributes $-\int_a^bP(x,\varphi_2(x))\,dx$. The vertical sides have $dx=0$. The two expressions agree. The $Q$ part is symmetric, using the type II description. General regions are cut into such pieces: the integrals over the interior cuts cancel because each cut is traversed twice in opposite directions. This cancellation also proves the version for regions with holes (inner boundaries oriented clockwise).

### Vector forms
With $F=(P,Q,0)$: circulation form $\oint_{\partial D}F\cdot ds=\iint_D(\nabla\times F)\cdot e_3\,dA$ (the flat case of [[Stokes' Theorem]]). With the outward normal $n$: flux form $\oint_{\partial D}F\cdot n\,ds=\iint_D\nabla\cdot F\,dA$ (the 2D [[Divergence Theorem]]).

### Area formula
Choosing $Q_x-P_y=1$:
$$\operatorname{area}(D)=\oint_{\partial D}x\,dy=-\oint_{\partial D}y\,dx=\tfrac12\oint_{\partial D}(x\,dy-y\,dx).$$
(This is how a planimeter works, and gives the shoelace formula for polygons.)

### Role in complex analysis
Applied to $f=u+iv$ with the Cauchy–Riemann equations, Green's theorem gives a quick proof of [[Cauchy's Integral Theorem]] for $C^1$ derivatives.

## Examples
Area of the ellipse $x^2/a^2+y^2/b^2\le1$: with $x=a\cos t$, $y=b\sin t$,
$$\tfrac12\oint(x\,dy-y\,dx)=\tfrac12\int_0^{2\pi}(ab\cos^2t+ab\sin^2t)\,dt=\pi ab .$$

## See also
[[Stokes' Theorem]], [[Divergence Theorem]], [[Line Integral]], [[Curl]], [[Cauchy's Integral Theorem]]
