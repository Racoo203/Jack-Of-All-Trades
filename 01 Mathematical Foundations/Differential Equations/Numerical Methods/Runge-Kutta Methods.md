---
title: "Runge-Kutta Methods"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Módulo 4 - Solución numérica de ecuaciones diferenciales"
unit: "Numerical Methods"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B Act_ModuloSolNumED (classical Runge-Kutta), Resolución numérica de ED (assignment); Zill & Cullen §9.2"
tags: [differential-equations, numerical-methods]
---
## Definition
A **Runge–Kutta** method advances $y'=f(x,y)$ by one step using a weighted average of slopes sampled inside the step. The **classical fourth-order method (RK4):**
$$\begin{aligned}
k_1&=f(x_n,\,y_n),\\
k_2&=f\!\left(x_n+\tfrac h2,\,y_n+\tfrac h2k_1\right),\\
k_3&=f\!\left(x_n+\tfrac h2,\,y_n+\tfrac h2k_2\right),\\
k_4&=f\!\left(x_n+h,\,y_n+hk_3\right),\\
y_{n+1}&=y_n+\tfrac h6\left(k_1+2k_2+2k_3+k_4\right).
\end{aligned}$$
For systems, $y$ and every $k_i$ are vectors.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Order
RK4 has local truncation error $O(h^5)$ and global error $O(h^4)$: halving the step divides the error by about $16$. The weights are chosen so that the expansion of $y_{n+1}$ matches the Taylor series of the exact solution through $h^4$ without computing derivatives of $f$. When $f$ depends on $x$ only, RK4 reduces to **Simpson's rule** on $[x_n,x_{n+1}]$ (weights $\tfrac16,\tfrac46,\tfrac16$ with $k_2=k_3$).

### Family
- RK1 is [[Euler's Method]]; Heun (modified Euler) and the midpoint method are second-order RK methods.
- A general $s$-stage explicit method is $k_i=f(x_n+c_ih,\ y_n+h\sum_{j<i}a_{ij}k_j)$, $y_{n+1}=y_n+h\sum b_ik_i$ (Butcher tableau). Order conditions for order 2: $\sum b_i=1$, $\sum b_ic_i=\tfrac12$.
<!-- ADDED: canonical, not in source notes -->

### Cost versus accuracy
RK4 uses four evaluations of $f$ per step against one for Euler, but for a target accuracy it needs far fewer steps, so it is usually much cheaper. Adaptive variants (e.g. Runge–Kutta–Fehlberg 4(5), Dormand–Prince behind MATLAB's `ode45`) estimate the local error from two embedded orders and adjust $h$.
<!-- ADDED: canonical, not in source notes -->

## Examples
Same test problem as in [[Euler's Method]], $y'=2x-3y+1$, $y(0)=\tfrac19+\tfrac{38}{9}e^{3}$; global error at $x=1$: $1.1\times10^{-3}$ ($h=0.1$), $6.1\times10^{-5}$ ($h=0.05$), $8.8\times10^{-8}$ ($h=0.01$). The ratio for one halving is about $18$, close to $2^4$.

```python
def rk4(f, x, y, h, n):
    for _ in range(n):
        k1 = f(x, y); k2 = f(x + h/2, y + h/2*k1)
        k3 = f(x + h/2, y + h/2*k2); k4 = f(x + h, y + h*k3)
        y += h/6*(k1 + 2*k2 + 2*k3 + k4); x += h
    return y
```

## See also
[[Euler's Method]], [[Boundary Value Problem]], [[Ordinary Differential Equation]], [[Lotka-Volterra Predator-Prey Model]]
