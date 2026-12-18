---
title: "Reduction of Order"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "2. Ecuaciones diferenciales ordinarias de segundo orden"
unit: "Higher-Order Linear Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 Reducción de orden (worksheet), Quiz AC2; Zill & Cullen §4.2"
tags: [differential-equations, second-order-odes]
---
## Definition
"Reduction of order" names two techniques that turn a second-order problem into a first-order one.

**(a) Substitution when $y$ or $x$ is missing** (the F1010 worksheet).
- **$y$ absent**, $F(x,y',y'')=0$: set $z=y'$, so $y''=z'$ and the equation is first order in $(x,z)$. Solve for $z$, then integrate $y=\int z\,dx$.
- **$x$ absent**, $F(y,y',y'')=0$: set $z=y'$ and treat $y$ as the independent variable. By the chain rule $y''=\frac{dz}{dx}=\frac{dz}{dy}\frac{dy}{dx}=z\frac{dz}{dy}$, a first-order equation in $(y,z)$. Solve for $z(y)$, then $\frac{dy}{dx}=z(y)$ is separable.

**(b) A second solution from a known one** (Zill & Cullen §4.2). If $y_1\neq0$ solves $y''+P(x)y'+Q(x)y=0$, a second, independent solution is
$$y_2=y_1\int\frac{e^{-\int P\,dx}}{y_1^2}\,dx .$$
<!-- ADDED: canonical, not in source notes -->

## Properties
### Derivation of (b)
Try $y=u\,y_1$. Then $y'=u'y_1+uy_1'$ and $y''=u''y_1+2u'y_1'+uy_1''$. Substituting and using $y_1''+Py_1'+Qy_1=0$:
$$y_1u''+(2y_1'+Py_1)u'=0 .$$
This has no $u$ term, so $w=u'$ satisfies the first-order linear equation $w'+\left(\frac{2y_1'}{y_1}+P\right)w=0$, whence $w=\frac{e^{-\int P}}{y_1^2}$ and $u=\int w$. Independence: $W(y_1,y_2)=y_1^2u'=e^{-\int P}\neq0$.

### Where (b) is used
It explains the "extra $x$" in repeated roots: for $y''-2ry'+r^2y=0$ with $y_1=e^{rx}$, $P=-2r$ gives $u'=\frac{e^{2rx}}{e^{2rx}}=1$, so $y_2=xe^{rx}$ (see [[Homogeneous Linear ODE with Constant Coefficients]]), and similarly $x^m\ln x$ for the [[Cauchy-Euler Equation]] and the logarithmic second solution in the [[Frobenius Method]].

## Examples
**$y$ absent:** $xy''-y'=x$. With $z=y'$: $z'-\frac1xz=1$, integrating factor $\frac1x$, so $z=x\ln x+C_1x$ and $y=\int(x\ln x+C_1x)dx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C_1\frac{x^2}{2}+C_2$.

**$x$ absent:** $yy''+(y')^2=0$. With $y''=z\frac{dz}{dy}$: $yz\frac{dz}{dy}+z^2=0\Rightarrow\frac{dz}{z}=-\frac{dy}{y}\Rightarrow z=\frac{C_1}{y}$. Then $y\,dy=C_1dx$, so $y^2=2C_1x+C_2$.

**Second solution:** $x^2y''-3xy'+4y=0$ has $y_1=x^2$. In normal form $P=-3/x$, so $e^{-\int P}=x^3$ and $u'=\frac{x^3}{x^4}=\frac1x$; hence $y_2=x^2\ln x$.

## See also
[[Linear Ordinary Differential Equation]], [[Separable Differential Equation]], [[First-Order Linear Differential Equation]], [[Homogeneous Linear ODE with Constant Coefficients]], [[Cauchy-Euler Equation]]
