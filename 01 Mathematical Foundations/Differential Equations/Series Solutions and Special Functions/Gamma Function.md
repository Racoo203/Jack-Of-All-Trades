---
title: "Gamma Function"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "4. Funciones especiales"
unit: "Series Solutions and Special Functions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 Funciones especiales - Bessel (handwritten lecture notes); canonical"
tags: [differential-equations, special-functions]
---
## Definition
For $\operatorname{Re}(x)>0$,
$$\Gamma(x)=\int_0^{\infty}t^{x-1}e^{-t}\,dt .$$
It is extended to all complex numbers except $0,-1,-2,\dots$ by the functional equation $\Gamma(x)=\Gamma(x+1)/x$.

## Properties
### Functional equation and factorials
Integrating by parts with $u=t^x$, $dv=e^{-t}dt$:
$$\Gamma(x+1)=\big[-t^xe^{-t}\big]_0^\infty+x\int_0^\infty t^{x-1}e^{-t}dt=x\,\Gamma(x).$$
Since $\Gamma(1)=\int_0^\infty e^{-t}dt=1$, induction gives $\Gamma(n)=(n-1)!$ for $n\in\mathbb N$. Iterating, $\Gamma(n+\nu+1)=(n+\nu)(n+\nu-1)\cdots(1+\nu)\,\Gamma(1+\nu)$, the identity that turns the Frobenius coefficients of [[Bessel Functions]] into closed form.

### Poles
From $\Gamma(x)=\Gamma(x+1)/x$, $\Gamma$ has simple poles at $0,-1,-2,\dots$, so $1/\Gamma$ is entire and equals $0$ at non-positive integers. This is why the first terms of $J_{-n}$ vanish for integer $n$.

### Half-integer values
<!-- ADDED: canonical, not in source notes -->
$\Gamma(\tfrac12)=\int_0^\infty t^{-1/2}e^{-t}dt=2\int_0^\infty e^{-u^2}du=\sqrt\pi$ (substitute $t=u^2$ and use the Gaussian integral). Then $\Gamma(\tfrac32)=\tfrac12\sqrt\pi$, $\Gamma(\tfrac52)=\tfrac34\sqrt\pi$, and so on.

### Other uses
<!-- ADDED: canonical, not in source notes -->
The [[Gamma distribution]] density is $\frac{x^{\alpha-1}e^{-x/\beta}}{\Gamma(\alpha)\beta^\alpha}$, normalized by this integral; the [[Laplace Transform]] of a power is $\mathcal L\{t^a\}=\Gamma(a+1)/s^{a+1}$ for $a>-1$; the Beta function satisfies $B(a,b)=\Gamma(a)\Gamma(b)/\Gamma(a+b)$.

## Examples
$\Gamma(5)=4!=24$. $\Gamma(\tfrac72)=\tfrac52\cdot\tfrac32\cdot\tfrac12\sqrt\pi=\tfrac{15}{8}\sqrt\pi$. $\Gamma(-\tfrac12)=\Gamma(\tfrac12)/(-\tfrac12)=-2\sqrt\pi$.

## See also
[[Bessel Functions]], [[Frobenius Method]], [[Gamma distribution]], [[Laplace Transform]]
