---
title: "Numerical Integration"
domain: "Mathematical Foundations"
course: "Numerical Analysis"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Project stage 3, volumen"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC1003B project deck 04.Reto_ContornoSolido; Chapra & Canale, Numerical Methods for Engineers"
tags: [computational-mathematics, numerical-analysis, numerical-methods, integration]
---
## Definition
**Numerical integration** (quadrature) approximates $\int_a^bf(x)\,dx$ with a weighted sum of values of $f$. With $h=\frac{b-a}n$ and $x_i=a+ih$:

**Composite trapezoid**
$$
T_n=\frac h2\big(f(x_0)+2f(x_1)+\dots+2f(x_{n-1})+f(x_n)\big).
$$
**Composite Simpson** ($n$ even)
$$
S_n=\frac h3\big(f(x_0)+4f(x_1)+2f(x_2)+4f(x_3)+\dots+4f(x_{n-1})+f(x_n)\big).
$$
It is used when there is no elementary antiderivative, or when $f$ is known only at some points.

## Properties
### Where they come from
Replace $f$ by a polynomial and integrate it ([[Polynomial Interpolation]]): a line on each interval gives the trapezoid, and a parabola on each pair of intervals gives Simpson.

### Error
If $f$ has the necessary continuous derivatives, for some $\xi\in[a,b]$:
$$
\int_a^bf-T_n=-\frac{(b-a)h^2}{12}f''(\xi),\qquad
\int_a^bf-S_n=-\frac{(b-a)h^4}{180}f^{(4)}(\xi).
$$
*Proof for the trapezoid.* On one interval, the interpolation error is $\frac{f''(\xi_x)}2(x-x_i)(x-x_{i+1})$. The product does not change sign, so by the mean value theorem for integrals its integral is $\frac{f''(\xi_i)}2\cdot\left(-\frac{h^3}6\right)=-\frac{h^3}{12}f''(\xi_i)$. Adding the $n=\frac{b-a}h$ intervals and using that $f''$ takes its average value at some point gives the formula. $\blacksquare$

Halving $h$ divides the error by about 4 with the trapezoid and by about 16 with Simpson. **Simpson is exact for cubics**, although it is built with parabolas.

### Combining two trapezoids
$S_{2n}=\frac{4T_{2n}-T_n}3$: the terms in $h^2$ cancel (**Richardson**). Repeating it is Romberg's method.

### Gauss quadrature
<!-- ADDED: canonical, not in source notes -->
If the points can also be chosen, $n$ points are exact up to degree $2n-1$. On $[-1,1]$ they are the roots of the Legendre polynomial ([[Orthogonal Polynomials]]). With two points: $f(-1/\sqrt3)+f(1/\sqrt3)$, exact for cubics.

### Precautions
- With a singularity or a corner the orders are lost. Split there.
- Integrate a **table** with the points there are. If they are not equally spaced, use the trapezoid with each width.
- In many dimensions a grid needs $n^d$ points. There the [[Monte Carlo Method]] is used, whose error $O(1/\sqrt N)$ does not depend on $d$.

## Examples
$\int_0^1e^x\,dx=e-1=1.718282$.

| $n$ | Error of $T_n$ | Error of $S_n$ |
|---|---|---|
| 2 | 0.0356 | 0.000579 |
| 4 | 0.00894 | 0.0000370 |
| 8 | 0.00224 | 0.00000233 |
| 16 | 0.000559 | 0.000000146 |

The ratios are 4 and 16. With 4 intervals Simpson is already better than the trapezoid with 16.

```python
import numpy as np

def simpson(f, a, b, n):
    if n % 2:
        raise ValueError("n must be even")
    x = np.linspace(a, b, n + 1); y = f(x)
    return (b - a) / (3 * n) * (y[0] + 4*y[1:-1:2].sum() + 2*y[2:-1:2].sum() + y[-1])

print(simpson(np.exp, 0, 1, 4) - (np.e - 1))      # 3.70e-05
```

## See also
[[Polynomial Interpolation]], [[Solid of Revolution]], [[Monte Carlo Method]], [[Improper Integral]], [[Orthogonal Polynomials]], [[Euler's Method]]
