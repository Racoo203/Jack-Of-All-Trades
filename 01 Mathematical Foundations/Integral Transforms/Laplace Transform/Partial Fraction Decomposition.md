---
title: "Partial Fraction Decomposition"
domain: "Mathematical Foundations"
course: "Integral Transforms"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Módulo 2 - Transformadas de Laplace"
unit: "Laplace Transform"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B La T de Laplace resolviendo ED, T Laplace (2da parte) uso de teoremas, Sistemas ED con Laplace (slides); canonical"
tags: [differential-equations, laplace-transform]
---
## Definition
A proper rational function $F(s)=\dfrac{N(s)}{D(s)}$ ($\deg N<\deg D$) can be written as a sum of simple fractions, one group per factor of $D$ over $\mathbb R$:

| Factor of $D(s)$ | Terms |
|---|---|
| $(s-a)$, simple | $\dfrac{A}{s-a}$ |
| $(s-a)^m$ | $\dfrac{A_1}{s-a}+\dfrac{A_2}{(s-a)^2}+\dots+\dfrac{A_m}{(s-a)^m}$ |
| $(s-\alpha)^2+\beta^2$, irreducible | $\dfrac{B(s-\alpha)+C\beta}{(s-\alpha)^2+\beta^2}$ |
| $\left[(s-\alpha)^2+\beta^2\right]^m$ | one such term for each power $1,\dots,m$ |

If $\deg N\ge\deg D$, divide first. Writing the quadratic numerator as $B(s-\alpha)+C\beta$ makes each term an exact entry of the [[Laplace Transform]] table: $e^{\alpha t}\cos\beta t$ and $e^{\alpha t}\sin\beta t$.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Existence and uniqueness
Over $\mathbb C$, $D(s)=\prod(s-p_k)^{m_k}$ and the space of proper fractions with denominator $D$ has dimension $\deg D$; the simple fractions $(s-p_k)^{-j}$ are $\deg D$ linearly independent elements, so they form a basis and the coefficients are unique. Pairing conjugate poles gives the real form.

### Finding coefficients
- **Cover-up (Heaviside):** for a simple pole, $A=\lim_{s\to a}(s-a)F(s)=\dfrac{N(a)}{D'(a)}$.
- **Repeated pole of order $m$:** $A_{m-j}=\dfrac{1}{j!}\dfrac{d^j}{ds^j}\left[(s-a)^mF(s)\right]_{s=a}$.
- **General:** multiply out and match coefficients of powers of $s$, or substitute convenient values of $s$.

### Use with Laplace
Solving an IVP by Laplace leaves $Y(s)$ as a rational function; partial fractions plus the table and the first translation theorem give $y(t)$. The poles of $Y(s)$ are the characteristic roots of the ODE plus the poles of the forcing, which is why the terms of $y(t)$ mirror the cases of [[Homogeneous Linear ODE with Constant Coefficients]].

## Examples
$\dfrac{s+1}{s(s+2)(s-1)}$: cover-up gives $A_0=\frac{1}{(2)(-1)}=-\tfrac12$, $A_{-2}=\frac{-1}{(-2)(-3)}=-\tfrac16$, $A_1=\frac{2}{(1)(3)}=\tfrac23$. So $\mathcal L^{-1}=-\tfrac12-\tfrac16e^{-2t}+\tfrac23e^{t}$.

$\dfrac{2s+3}{s^2+2s+5}=\dfrac{2(s+1)+\tfrac12\cdot2}{(s+1)^2+2^2}$, whose inverse is $e^{-t}\left(2\cos2t+\tfrac12\sin2t\right)$.

$\dfrac{1}{s^2(s+1)}=\dfrac{-1}{s}+\dfrac{1}{s^2}+\dfrac{1}{s+1}$, inverse $t-1+e^{-t}$.

## See also
[[Laplace Transform]], [[Unit Step and Dirac Delta Functions]], [[Convolution Theorem (Laplace)]], [[Transfer Function]], [[Exponential and Logistic Growth Models]]
