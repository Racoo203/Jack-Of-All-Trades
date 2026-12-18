---
title: "Euler's Method"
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
source_ref: "MA1002B Act_ModuloSolNumED (explicit and modified Euler); F1010 Método de Euler y análisis cualitativo (Canvas page), Modelo Presa Depredador; Zill & Cullen §2.6, §9.1"
tags: [differential-equations, numerical-methods]
---
## Definition
For the IVP $y'=f(x,y)$, $y(x_0)=y_0$ and step $h$, with $x_{n+1}=x_n+h$:

**Explicit (forward) Euler:**
$$y_{n+1}=y_n+h\,f(x_n,y_n).$$
**Modified (improved) Euler / Heun:** predict with Euler, then average the slopes at both ends:
$$y^*_{n+1}=y_n+hf(x_n,y_n),\qquad y_{n+1}=y_n+\frac h2\left[f(x_n,y_n)+f(x_{n+1},y^*_{n+1})\right].$$
For a system $\mathbf y'=\mathbf f(x,\mathbf y)$ the same formulas apply componentwise; a second-order equation is first rewritten as a system ([[Ordinary Differential Equation]]).

## Properties
### Geometric meaning and local error
Euler follows the tangent line for one step. Taylor's expansion $y(x_n+h)=y(x_n)+hy'(x_n)+\frac{h^2}{2}y''(\xi)$ shows the **local truncation error** (LTE) is $O(h^2)$. Heun's average of two slopes is the trapezoid rule with a predicted endpoint and has LTE $O(h^3)$.

### Global error and order
Over a fixed interval $[x_0,X]$ one takes $N=(X-x_0)/h$ steps, and the local errors accumulate (amplified at most by $e^{L(X-x_0)}$, $L$ a Lipschitz constant of $f$), so the **global error** is one power of $h$ lower than the LTE: Euler is **first order**, $O(h)$; Heun is **second order**, $O(h^2)$. Halving $h$ roughly halves Euler's error and quarters Heun's. The order is estimated from two runs as $p\approx\log_2\frac{E(h)}{E(h/2)}$.
<!-- ADDED: canonical, not in source notes -->

### Stability
<!-- ADDED: canonical, not in source notes -->
On the test equation $y'=\lambda y$ ($\lambda<0$), Euler gives $y_{n+1}=(1+h\lambda)y_n$, which decays only if $\lvert1+h\lambda\rvert<1$, i.e. $h<2/\lvert\lambda\rvert$. Larger steps produce growing oscillations although the true solution decays (stiffness). For an oscillation ($\lambda=\pm i\omega$) $\lvert1+h\lambda\rvert>1$ always, so Euler spirals outward on a centre.

## Examples
Test problem of the MA1002B activity: $y'=2x-3y+1$ with exact solution $y=\tfrac19+\tfrac23x+\tfrac{38}{9}e^{-3(x-1)}$. Global error at $x=1$:

| $h$ | Euler | Heun |
|---|---|---|
| $0.1$ | $1.83$ | $0.244$ |
| $0.05$ | $0.935$ | $0.0535$ |
| $0.01$ | $0.190$ | $0.00194$ |

Euler's error falls by about 2 per halving (order 1) and Heun's by about 4.6, approaching the asymptotic 4 (order 2). The large initial slope ($y(0)\approx85$) makes the errors big at coarse steps.

## See also
[[Runge-Kutta Methods]], [[Ordinary Differential Equation]], [[Existence and Uniqueness Theorem (ODE)]], [[Phase Plane]], [[Boundary Value Problem]]
