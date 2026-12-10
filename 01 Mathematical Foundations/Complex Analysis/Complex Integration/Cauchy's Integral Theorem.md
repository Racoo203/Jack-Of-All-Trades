---
title: "Cauchy's Integral Theorem"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Integration"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 2 contents; F1009 examen integrador (pregunta 2, parafraseada)"
tags: [complex-analysis, contour-integration]
---
## Definition
**Contour integral.** For a piecewise-$C^1$ curve $\gamma:[a,b]\to\mathbb{C}$ and continuous $f$:
$$\int_\gamma f(z)\,dz=\int_a^bf(\gamma(t))\,\gamma'(t)\,dt .$$

**Cauchy's integral theorem.** If $f$ is holomorphic on a simply connected open set $U$ and $\gamma$ is a closed piecewise-$C^1$ curve in $U$, then
$$\oint_\gamma f(z)\,dz=0 .$$
Equivalent form for a region: if $f$ is holomorphic on an open set containing a bounded region $D$ and its boundary, with $\partial D$ positively oriented (outer boundary counterclockwise, holes clockwise), then $\oint_{\partial D}f\,dz=0$.

## Properties
### Proof via Green (assuming $f'$ continuous)
With $f=u+iv$ and $dz=dx+i\,dy$,
$$\oint f\,dz=\oint(u\,dx-v\,dy)+i\oint(v\,dx+u\,dy).$$
By [[Green's Theorem]] these become $\iint_D(-v_x-u_y)\,dA+i\iint_D(u_x-v_y)\,dA$, and both integrands vanish by the Cauchy–Riemann equations ([[Holomorphic Function]]). (Goursat's proof removes the continuity assumption on $f'$.)

### Basic estimate and the key example
ML-inequality: $\left\lvert\int_\gamma f\,dz\right\rvert\le\max_\gamma\lvert f\rvert\cdot\operatorname{length}(\gamma)$.
$\oint_{\lvert z-z_0\rvert=r}(z-z_0)^n\,dz=2\pi i$ if $n=-1$, and $0$ for every other integer $n$. (Parametrize $z=z_0+re^{it}$: the integral is $ir^{n+1}\int_0^{2\pi}e^{i(n+1)t}dt$.) Here $1/(z-z_0)$ is not holomorphic at $z_0$, so the theorem does not apply. The theorem fails exactly because of singularities enclosed.

### Consequences
- **Path independence and primitives.** On a simply connected domain, $\int_\gamma f\,dz$ depends only on the endpoints, and $F(z)=\int_{z_0}^zf$ is a holomorphic antiderivative (compare conservative fields, [[Line Integral]]).
- **Deformation of contours.** If $f$ is holomorphic in the region between two closed curves, their integrals are equal. So a contour can be shrunk onto small circles around the singularities. This is the bridge to [[Cauchy's Integral Formula]] and the [[Residue Theorem]].
- **Morera's theorem (converse).** If $f$ is continuous and $\oint_\gamma f\,dz=0$ for every closed curve, then $f$ is holomorphic.

## Examples
The course's exam asked why $\oint_{\partial D}\frac{(z+2)^2}{\cosh z}\,dz=0$ when $D$ is the ring between the square with vertices $\pm2\pm2i$ and the circle $\lvert z\rvert=4$. The integrand fails to be holomorphic only where $\cosh z=0$, i.e. at $z=i\pi(k+\tfrac12)$. The ones closest to the origin, $\pm i\pi/2\approx\pm1.57i$, lie **inside the square**, so they are not in $D$. The next ones, $\pm3\pi i/2\approx\pm4.71i$, lie **outside the circle**. So the integrand is holomorphic on a neighbourhood of $\overline D$, and the theorem (region form, with the square traversed clockwise) gives $0$. Equivalently, the integral over the circle equals the integral over the square.

## See also
[[Holomorphic Function]], [[Cauchy's Integral Formula]], [[Residue Theorem]], [[Green's Theorem]], [[Line Integral]]
