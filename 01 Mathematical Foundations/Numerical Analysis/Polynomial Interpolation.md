---
title: "Polynomial Interpolation"
domain: "Mathematical Foundations"
course: "Numerical Analysis"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Interpolacion; project stage 3"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B decks M3-02 and 04.Reto_ContornoSolido; Chapra & Canale, Numerical Methods for Engineers"
tags: [computational-mathematics, numerical-analysis, numerical-methods, interpolation]
---
## Definition
Given $n+1$ points $(x_0,y_0),\dots,(x_n,y_n)$ with all the $x_i$ different, find the polynomial $p$ of degree at most $n$ such that $p(x_i)=y_i$ for every $i$.

Unlike a regression, it goes *exactly* through the points.

## Properties
### It exists and is unique
*Uniqueness*: if $p$ and $q$ are both solutions, $p-q$ has degree at most $n$ and $n+1$ roots, so it is 0. *Existence*: Lagrange's formula, below. $\blacksquare$ So all the methods give the same polynomial written in different ways.

### Three ways to calculate it
**Linear system.** $p(x)=\sum_ja_jx^j$ gives $Va=y$ with $V_{ij}=x_i^{\,j}$ (Vandermonde matrix), and $\det V=\prod_{i<j}(x_j-x_i)\neq0$. It is the direct one, but $V$ is ill-conditioned ([[Condition Number]]).

**Lagrange.**
$$
p(x)=\sum_{i=0}^ny_i\,\ell_i(x),\qquad \ell_i(x)=\prod_{j\ne i}\frac{x-x_j}{x_i-x_j}.
$$
$\ell_i$ is 1 at $x_i$ and 0 at the others. There is no system to solve.

**Newton.** $p(x)=f[x_0]+f[x_0,x_1](x-x_0)+f[x_0,x_1,x_2](x-x_0)(x-x_1)+\cdots$, with the **divided differences**
$$
f[x_i]=y_i,\qquad f[x_i,\dots,x_k]=\frac{f[x_{i+1},\dots,x_k]-f[x_i,\dots,x_{k-1}]}{x_k-x_i}.
$$
Adding a point only adds a term.

### Error
If $y_i=f(x_i)$ and $f$ has $n+1$ continuous derivatives, for each $x$ there is a $\xi$ between the smallest and the largest of $x,x_0,\dots,x_n$ with
$$
f(x)-p(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}\prod_{i=0}^n(x-x_i).
$$
*Proof.* Fix $x$ that is not a node, and let $w(t)=\prod(t-x_i)$ and $g(t)=f(t)-p(t)-\frac{f(x)-p(x)}{w(x)}w(t)$. $g$ is 0 at the $n+1$ nodes and at $x$. By applying [[Rolle's Theorem]] $n+1$ times, $g^{(n+1)}$ has a zero $\xi$. As $p^{(n+1)}=0$ and $w^{(n+1)}=(n+1)!$, solving gives the formula. $\blacksquare$

Outside the interval of the nodes (**extrapolation**) the product grows quickly and the error with it.

### More points can be worse
**Runge's phenomenon**: for $f(x)=\frac1{1+25x^2}$ on $[-1,1]$, the maximum error is

| $n$ | Equally spaced | Chebyshev nodes |
|---|---|---|
| 4 | 0.438 | 0.402 |
| 10 | 1.92 | 0.109 |
| 20 | 59.8 | 0.0153 |

The Chebyshev nodes, $x_i=\cos\frac{(2i+1)\pi}{2n+2}$, gather at the ends and make $\max\lvert w\rvert$ as small as possible. If the points cannot be chosen, use pieces.

### Splines
A **cubic spline** uses one cubic for each interval, joined with equal first and second derivatives. There are $4n$ coefficients and $4n-2$ conditions; the missing two are, for example, second derivative 0 at the ends (*natural* spline). It does not oscillate, and it is the usual choice to draw a contour.

## Examples
**Velocity of a rocket** (course): $v(5)=106.8$, $v(8)=177.2$, $v(12)=279.2$. Estimate $v(6)$.
- Linear, with 5 and 8: $106.8+\frac{70.4}3(1)=130.27$.
- Quadratic, with Newton: $f[5,8]=23.4667$, $f[8,12]=25.5$, $f[5,8,12]=\frac{25.5-23.4667}{7}=0.290476$. Then
$$
v(6)=106.8+23.4667(1)+0.290476(1)(-2)=129.69 .
$$
The same polynomial in powers is $0.290476t^2+19.690476t+1.085714$.

**In Python.**
```python
import numpy as np
from scipy.interpolate import BarycentricInterpolator, CubicSpline

t = np.array([5., 8, 12]); v = np.array([106.8, 177.2, 279.2])
print(round(float(BarycentricInterpolator(t, v)(6)), 3))    # 129.686

x = np.linspace(-1, 1, 11); f = lambda s: 1 / (1 + 25 * s**2)
u = np.linspace(-1, 1, 2001)
print(round(abs(BarycentricInterpolator(x, f(x))(u) - f(u)).max(), 2))   # 1.92
print(round(abs(CubicSpline(x, f(x))(u) - f(u)).max(), 3))               # 0.022
```

## See also
[[System of Linear Equations]], [[Condition Number]], [[Numerical Integration]], [[Solid of Revolution]], [[Taylor's Theorem]], [[Orthogonal Polynomials]], [[Simple Linear Regression and Least Squares]]
