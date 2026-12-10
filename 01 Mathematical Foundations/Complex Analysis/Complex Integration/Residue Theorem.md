---
title: "Residue Theorem"
domain: "Mathematical Foundations"
course: "Complex Analysis"
course_name: "Mathematical Methods for Physics"
unit: "Complex Integration"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Unit 2 contents (residuos); F1009 examen integrador (pregunta 3)"
tags: [complex-analysis, contour-integration, residues]
---
## Definition
Let $f$ be holomorphic on an open set containing a positively oriented simple closed curve $\gamma$ and its interior, except for finitely many isolated singularities $z_1,\dots,z_k$ inside $\gamma$ (none on $\gamma$). Then
$$\oint_\gamma f(z)\,dz=2\pi i\sum_{j=1}^k\operatorname{Res}(f,z_j),$$
where $\operatorname{Res}(f,z_j)$ is the coefficient $a_{-1}$ of the [[Laurent Series]] at $z_j$.

## Properties
### Proof
Surround each $z_j$ by a small circle $C_j$. By [[Cauchy's Integral Theorem]] (deformation), $\oint_\gamma f=\sum_j\oint_{C_j}f$. On $C_j$ integrate the Laurent series term by term: every power $(z-z_j)^n$ integrates to $0$ except $n=-1$, which gives $2\pi i\,a_{-1}$.
Cauchy's theorem (no singularities) and [[Cauchy's Integral Formula]] (a pole at $z_0$ of $f(z)/(z-z_0)^{n+1}$, with residue $f^{(n)}(z_0)/n!$) are special cases.

### Computing residues
See [[Laurent Series]]: $\lim(z-z_0)f$ for simple poles, $g/h'$ for quotients, the derivative formula for order $m$. The residue at infinity gives a shortcut: the sum of all residues including $\infty$ is $0$.

### Real integrals by contour integration
1. **Rational functions on $\mathbb{R}$.** If $P/Q$ has $\deg Q\ge\deg P+2$ and no real poles, then $\int_{-\infty}^\infty\frac{P}{Q}dx=2\pi i\sum_{\operatorname{Im}z_j>0}\operatorname{Res}$. Close with a large upper semicircle, whose contribution is at most $\pi R\cdot O(R^{-2})\to0$.
2. **Fourier-type** $\int_{-\infty}^\infty R(x)e^{iax}dx$ ($a>0$): close in the upper half-plane. Jordan's lemma kills the arc when $R\to0$. This is how many [[Fourier Transform]] pairs are computed.
3. **Trigonometric** $\int_0^{2\pi}F(\cos\theta,\sin\theta)\,d\theta$: substitute $z=e^{i\theta}$, $\cos\theta=\frac{z+z^{-1}}{2}$, $d\theta=\frac{dz}{iz}$, and integrate over $\lvert z\rvert=1$.
4. **Inverse Laplace transform** (Bromwich integral): $f(t)=\sum\operatorname{Res}\big(F(s)e^{st}\big)$ over the poles of $F$. This is why partial fractions work ([[Laplace Transform]]).

## Examples
$\int_{-\infty}^\infty\frac{dx}{1+x^2}$: the only pole in the upper half-plane is $z=i$, with residue $\frac{1}{2i}$ (from $g/h'=1/(2z)$). So the integral is $2\pi i\cdot\frac{1}{2i}=\pi$.
$\int_{-\infty}^\infty\frac{\cos x}{1+x^2}dx=\operatorname{Re}\int\frac{e^{ix}}{1+x^2}dx=\operatorname{Re}\left[2\pi i\cdot\frac{e^{-1}}{2i}\right]=\frac{\pi}{e}$.
A contour enclosing several singularities, in the style of the course's exam: $\oint\frac{\tan(iz)}{(z-x_0)^2}dz$ around the square $\pm2\pm2i$, with $-1<x_0<1$. Since $\tan(iz)=i\tanh z$, the singularities inside are the double pole at $x_0$ (residue $\frac{d}{dz}[i\tanh z]_{x_0}=i\operatorname{sech}^2x_0$) and the simple poles of $\tanh$ at $\pm i\pi/2$ (residue of $\tanh$ there is $1$, so the residue of the integrand is $\frac{i}{(\pm i\pi/2-x_0)^2}$). The integral is $2\pi i$ times their sum.

## See also
[[Laurent Series]], [[Cauchy's Integral Theorem]], [[Cauchy's Integral Formula]], [[Argument Principle]], [[Fourier Transform]], [[Laplace Transform]]
