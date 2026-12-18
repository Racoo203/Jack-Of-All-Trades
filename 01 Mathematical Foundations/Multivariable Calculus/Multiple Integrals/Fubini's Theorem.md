---
title: "Fubini's Theorem"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Multiple Integrals"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, multiple-integrals]
---
## Definition
**Fubini's theorem (Riemann form).** If $f$ is continuous on the rectangle $R=[a,b]\times[c,d]$, then
$$\iint_R f\,dA=\int_a^b\!\left(\int_c^d f(x,y)\,dy\right)dx=\int_c^d\!\left(\int_a^b f(x,y)\,dx\right)dy .$$
More generally, the conclusion holds if $f$ is bounded on $R$, is discontinuous only on finitely many smooth curves, and the iterated integrals exist. The same statement holds for boxes in $\mathbb R^n$ and for type I/II regions after zero extension.

**Measure-theoretic form (Fubini–Tonelli).** For measurable $f$ on a product of σ-finite measure spaces, the iterated integrals agree with the double integral if $f\ge0$ (Tonelli) or if $\iint\lvert f\rvert<\infty$ (Fubini).

## Properties
### Proof for continuous $f$
Let $F(x)=\int_c^df(x,y)\,dy$. Take any partition $a=x_0<\dots<x_m=b$, $c=y_0<\dots<y_k=d$, and let $m_{ij}$ and $M_{ij}$ be the minimum and maximum of $f$ on $R_{ij}$. For $x\in[x_{i-1},x_i]$, additivity of one-variable integrals gives
$$\sum_j m_{ij}\Delta y_j\le F(x)\le\sum_j M_{ij}\Delta y_j .$$
Integrating over $[x_{i-1},x_i]$ and summing over $i$:
$$\sum_{i,j}m_{ij}\Delta A_{ij}\le\int_a^bF(x)\,dx\le\sum_{i,j}M_{ij}\Delta A_{ij}.$$
So the iterated integral lies between the lower and upper sums of every partition. Since $f$ is integrable, both sums converge to $\iint_Rf\,dA$, which forces equality. The other order is symmetric. ($F$ is continuous, by uniform continuity of $f$ on $R$, so $\int F$ exists.)

### Product integrands
If $f(x,y)=g(x)h(y)$ on a rectangle, the integral factors: $\iint_R g(x)h(y)\,dA=\int_a^bg\,dx\cdot\int_c^dh\,dy$. This gives the Gaussian integral through polar coordinates, and independence of random variables with a product density.

### When the hypothesis fails
On $[0,1]^2$ let $f(x,y)=\dfrac{x^2-y^2}{(x^2+y^2)^2}$. Since $\frac{\partial}{\partial y}\frac{y}{x^2+y^2}=f$,
$$\int_0^1\!\!\int_0^1f\,dy\,dx=\int_0^1\frac{dx}{1+x^2}=\frac\pi4,\qquad\int_0^1\!\!\int_0^1f\,dx\,dy=-\frac\pi4 .$$
$f$ is unbounded near the origin and $\iint\lvert f\rvert=\infty$, so neither form of the theorem applies.

### Uses beyond computation
Interchanging integrals proves many identities: the [[Convolution Theorem (Laplace)]], $E[X]=\int_0^\infty P(X>t)\,dt$ for $X\ge0$, and differentiation under the integral sign.

## Examples
$\iint_R x^2y\,dA$ over $R=[0,3]\times[1,2]$: $\int_0^3x^2dx\cdot\int_1^2y\,dy=9\cdot\tfrac32=\tfrac{27}{2}$, the same in either order.

$\iint_R y\sin(xy)\,dA$ over $[1,2]\times[0,\pi]$ is easier with $x$ first: $\int_0^\pi\big[-\cos(xy)\big]_{x=1}^{2}dy=\int_0^\pi(\cos y-\cos2y)\,dy=0$.

## See also
[[Double Integral]], [[Triple Integral]], [[Improper Integral]], [[Joint distribution]], [[Convolution Theorem (Laplace)]]
