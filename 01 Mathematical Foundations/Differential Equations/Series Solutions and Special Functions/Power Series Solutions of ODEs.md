---
title: "Power Series Solutions of ODEs"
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
source_ref: "F1010 SeriesDePotencias (notes), Solución de ED por el método de series de potencias, F1010 EDOs y series de potencias (handwritten), Quiz AC6; Zill & Cullen §6.1–6.2"
tags: [differential-equations, series-solutions]
---
## Definition
Near an **ordinary point** $x_0$ of $y''+P(x)y'+Q(x)y=0$ (see [[Ordinary and Singular Points]]), look for
$$y=\sum_{n=0}^{\infty}c_n(x-x_0)^n .$$
**Method.** Differentiate term by term, $y'=\sum_{n\ge1}nc_nx^{n-1}$, $y''=\sum_{n\ge2}n(n-1)c_nx^{n-2}$ (take $x_0=0$), substitute, **shift indices** so every sum runs over the same power $x^n$, and set each coefficient to zero. The result is a **recurrence relation** for $c_n$; $c_0=y(0)$ and $c_1=y'(0)$ stay free and give two independent solutions.

**Theorem (Fuchs).** If $P$ and $Q$ are analytic at $x_0$, every solution is analytic there, and its series converges at least on $\lvert x-x_0\rvert<\rho$, where $\rho$ is the distance from $x_0$ to the nearest (possibly complex) singular point of $P$ or $Q$.

## Properties
### Index shifting
In $\sum_{n\ge2}n(n-1)c_nx^{n-2}$ put $k=n-2$: $\sum_{k\ge0}(k+2)(k+1)c_{k+2}x^k$. All sums must start at the same power before coefficients are compared; leftover low-order terms give separate equations (e.g. the $x^0$ coefficient alone).

### Why it works and when it fails
A convergent power series can be differentiated term by term inside its radius, and two power series are equal iff all coefficients agree, so the formal manipulation is rigorous inside the radius. At a singular point the ansatz can fail (the solution may behave like $x^r$ with non-integer $r$, or like $\ln x$), which is why the [[Frobenius Method]] is needed there.

<!-- ADDED: canonical, not in course sources -->
### Radius from complex singularities
For $(1+x^2)y''+y=0$, $Q=1/(1+x^2)$ is singular at $\pm i$, so series about $0$ converge at least for $\lvert x\rvert<1$, although the coefficients are smooth on all of $\mathbb R$.

### Variable-coefficient forcing
If a coefficient is itself a known series ($\cos x$, $e^x$), multiply series with the Cauchy product and collect powers, computing as many terms as needed (the handwritten example $y''+xy'+(\cos x)y=0$).

## Examples
**$y''+y=0$.** Recurrence $(n+2)(n+1)c_{n+2}+c_n=0$, i.e. $c_{n+2}=-\frac{c_n}{(n+2)(n+1)}$. Even terms: $c_{2k}=\frac{(-1)^kc_0}{(2k)!}$; odd terms: $c_{2k+1}=\frac{(-1)^kc_1}{(2k+1)!}$. So $y=c_0\cos x+c_1\sin x$.

**Hermite equation** $y''-2xy'+2\alpha y=0$ (F1010 homework): $c_{n+2}=\frac{2(n-\alpha)}{(n+2)(n+1)}c_n$. If $\alpha$ is a non-negative integer $N$, $c_{N+2}=0$ and the series with the parity of $N$ **truncates** to a polynomial (an even $\alpha$ truncates the even series, an odd $\alpha$ the odd one). These polynomials are the Hermite polynomials of [[Orthogonal Polynomials]] (physicists' scaling).

**Airy-type** $y''-(1+x)y=0$ about $0$: $2c_2=c_0$ and $(n+2)(n+1)c_{n+2}=c_n+c_{n-1}$ for $n\ge1$, so every $c_n$ with $n\ge2$ is fixed by $c_0,c_1$.

## See also
[[Ordinary and Singular Points]], [[Frobenius Method]], [[Bessel Functions]], [[Orthogonal Polynomials]], [[Linear Ordinary Differential Equation]]
