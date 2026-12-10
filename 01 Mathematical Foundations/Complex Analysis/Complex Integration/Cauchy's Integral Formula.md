---
title: "Cauchy's Integral Formula"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Integration"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 2 contents; F1009 examen integrador (pregunta 4, parafraseada)"
tags: [complex-analysis, contour-integration]
---
## Definition
Let $f$ be holomorphic on an open set containing a closed disc (or any region bounded by a positively oriented simple closed curve $\gamma$ together with its interior), and let $z_0$ be inside $\gamma$. Then
$$f(z_0)=\frac{1}{2\pi i}\oint_\gamma\frac{f(z)}{z-z_0}\,dz,$$
and more generally, for every $n\ge0$,
$$f^{(n)}(z_0)=\frac{n!}{2\pi i}\oint_\gamma\frac{f(z)}{(z-z_0)^{n+1}}\,dz .$$

## Properties
### Proof of the basic formula
By deformation ([[Cauchy's Integral Theorem]]) replace $\gamma$ by a small circle $C_r$ of radius $r$ around $z_0$. Then
$$\oint_{C_r}\frac{f(z)}{z-z_0}dz=f(z_0)\oint_{C_r}\frac{dz}{z-z_0}+\oint_{C_r}\frac{f(z)-f(z_0)}{z-z_0}dz=2\pi i\,f(z_0)+\oint_{C_r}\frac{f(z)-f(z_0)}{z-z_0}dz .$$
The last integrand is bounded near $z_0$ (it tends to $f'(z_0)$), so by the ML-inequality the integral is at most $M\cdot2\pi r\to0$. The left side does not depend on $r$, so it equals $2\pi i\,f(z_0)$.

### Derivatives
Differentiating under the integral sign with respect to $z_0$ gives the $n$-th derivative formula. Consequence: **a holomorphic function has derivatives of all orders**, all holomorphic. Nothing like this holds for real differentiable functions.

### Taylor series
Expanding $\frac{1}{z-z_0}$ as a geometric series shows $f(z)=\sum_{n\ge0}\frac{f^{(n)}(z_0)}{n!}(z-z_0)^n$ on the largest open disc around $z_0$ inside the domain. The radius of convergence is the distance to the nearest singularity. This explains why $\frac{1}{1+x^2}$ has radius $1$ at $x=0$ as a real function: the singularities are at $\pm i$.

### Cauchy estimates and Liouville
If $\lvert f\rvert\le M$ on $\lvert z-z_0\rvert=R$, then $\lvert f^{(n)}(z_0)\rvert\le n!M/R^n$. For a bounded entire function, let $R\to\infty$ with $n=1$: $f'\equiv0$, so $f$ is constant (**Liouville**). This proves the fundamental theorem of algebra ([[Complex Numbers]]).

### Mean value property
With $\gamma$ the circle $z_0+re^{it}$: $f(z_0)=\frac{1}{2\pi}\int_0^{2\pi}f(z_0+re^{it})\,dt$. The value at the centre is the average over the circle, which gives the maximum modulus principle.

## Examples
From the course's exam: $\oint_{\lvert z\rvert=2}\frac{\cos(z-1)}{(z-1)^3}\,dz$. Take $f(z)=\cos(z-1)$ (entire), $z_0=1$ (inside), $n=2$:
$$\oint\frac{f(z)}{(z-1)^3}dz=\frac{2\pi i}{2!}f''(1)=\pi i\cdot(-\cos0)=-\pi i .$$
$\oint_{\lvert z\rvert=2}\frac{e^z}{z^3}dz=\frac{2\pi i}{2!}e^0=\pi i$.

## See also
[[Cauchy's Integral Theorem]], [[Holomorphic Function]], [[Laurent Series]], [[Residue Theorem]], [[Complex Numbers]]
