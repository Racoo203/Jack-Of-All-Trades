---
title: "Ordinary and Singular Points"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "3. Método de series de potencias"
unit: "Series Solutions and Special Functions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 SeriesDePotencias §1 Clasificación de singularidades, SeriesFrobeniusYFuncBessel (homework 1), Quiz AC7; Zill & Cullen §6.2–6.3"
tags: [differential-equations, series-solutions]
---
## Definition
Write the equation in normal form $y''+P(x)y'+Q(x)y=0$.
- $x_0$ is an **ordinary point** if $P$ and $Q$ are analytic at $x_0$ (finite and expandable in a power series).
- Otherwise $x_0$ is a **singular point**. It is **regular** if both
$$(x-x_0)\,P(x)\quad\text{and}\quad(x-x_0)^2\,Q(x)$$
are analytic at $x_0$, and **irregular** (essential) if either one is not.
<!-- CORRECTED: original said "if P or Q diverges but (x−x0)P or (x−x0)²Q remains finite"; changed because regularity needs BOTH products to stay finite (analytic), otherwise the point is irregular. -->

**Point at infinity.** Put $x=1/z$. Then $y'' + Py'+Qy=0$ becomes
$$\frac{d^2y}{dz^2}+\frac{2z-P(1/z)}{z^2}\frac{dy}{dz}+\frac{Q(1/z)}{z^4}y=0,$$
and $x=\infty$ is classified by $z=0$: ordinary if both coefficients are analytic at $z=0$; **regular singular** if they diverge no faster than $1/z$ and $1/z^2$ respectively; irregular otherwise.
<!-- CORRECTED: original said that diverging no faster than 1/z and 1/z² makes x=∞ "ordinario"; changed because that is the regular-singular case, which is also the conclusion the notes reach for Legendre's equation. -->

## Properties
### What the classification decides
- Ordinary point: two independent [[Power Series Solutions of ODEs|power series solutions]].
- Regular singular point: at least one solution of the form $x^r\sum c_nx^n$ ([[Frobenius Method]]); exponents $r$ from the indicial equation.
- Irregular singular point: no general series method; solutions can have essential singularities.

### The Cauchy–Euler model
$x^2y''+axy'+by=0$ has $P=a/x$, $Q=b/x^2$, so $xP=a$, $x^2Q=b$: $0$ is the prototype regular singular point ([[Cauchy-Euler Equation]]).

## Examples
| Equation | Singular points |
|---|---|
| Legendre $(1-x^2)y''-2xy'+p(p+1)y=0$ | $\pm1$ regular; $\infty$ regular |
| Bessel $x^2y''+xy'+(x^2-\nu^2)y=0$ | $0$ regular; $\infty$ irregular |
| Laguerre $xy''+(1-x)y'+my=0$ | $0$ regular; $\infty$ irregular |
| Chebyshev $(1-x^2)y''-xy'+n^2y=0$ | $\pm1$ regular; $\infty$ regular |
| Hypergeometric $x(1-x)y''+[c-(a+b+1)x]y'-aby=0$ | $0,1,\infty$ all regular |

Legendre at $x=1$: $P=-\frac{2x}{1-x^2}$, $(x-1)P=\frac{2x}{x+1}\to1$, and $(x-1)^2Q=-\frac{p(p+1)(x-1)}{x+1}\to0$: both analytic, so regular. At infinity: $\frac{2z-P(1/z)}{z^2}=\frac2z-\frac{1}{z(z^2-1)}$ behaves like $\frac1z$ and $\frac{Q(1/z)}{z^4}=\frac{p(p+1)}{z^2(z^2-1)}$ like $\frac{1}{z^2}$, so $\infty$ is regular singular.

## See also
[[Power Series Solutions of ODEs]], [[Frobenius Method]], [[Cauchy-Euler Equation]], [[Bessel Functions]], [[Laurent Series]]
