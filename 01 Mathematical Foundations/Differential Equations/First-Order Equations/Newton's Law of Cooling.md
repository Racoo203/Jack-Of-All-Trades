---
title: "Newton's Law of Cooling"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "1. Ecuaciones diferenciales ordinarias de primer orden"
unit: "First-Order Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 Act 01 Temperatura de un cuerpo, S1_A23 Actividad café y forense; Zill & Cullen §3.1"
tags: [differential-equations, modeling, first-order-odes]
---
## Definition
**Newton's law of cooling (or warming):** the rate of change of the temperature $T(t)$ of a body is proportional to the difference between $T$ and the ambient temperature $T_a$:
$$\frac{dT}{dt}=-k\,(T-T_a),\qquad k>0 .$$
With $T(0)=T_0$ the solution is
$$T(t)=T_a+(T_0-T_a)\,e^{-kt}.$$

## Properties
### Derivation of the solution
The equation is [[Separable Differential Equation|separable]] (and [[First-Order Linear Differential Equation|linear]]): $\int\frac{dT}{T-T_a}=-\int k\,dt\Rightarrow\ln\lvert T-T_a\rvert=-kt+C$. Exponentiating and using $T(0)=T_0$ gives the formula.

### Behaviour
$T\to T_a$ monotonically as $t\to\infty$; $T_a$ is a stable equilibrium. The time to close a fraction of the gap does not depend on $T_0$: $\frac{T(t)-T_a}{T_0-T_a}=e^{-kt}$. Two measurements determine $k$: if the gap goes from $d_0$ to $d_1$ in time $\Delta t$, then $k=\frac{1}{\Delta t}\ln\frac{d_0}{d_1}$.

### Stefan's law (radiation regime)
For hot bodies losing heat mainly by radiation the course contrasts Newton with **Stefan's law** $\frac{dT}{dt}=-k\,(T^4-T_a^4)$ (absolute temperatures). It is still separable, but the integral needs partial fractions of $\frac{1}{T^4-T_a^4}$; for $T$ close to $T_a$, $T^4-T_a^4\approx4T_a^3(T-T_a)$, which recovers Newton's law with $k_{\text{N}}=4kT_a^3$.

## Examples
**Coffee.** Served at 200 °F in a 65 °F room, it is 110 °F fifteen minutes later. Gap: $135\to45$, so $e^{-15k}=\tfrac13$, $k=\tfrac{\ln3}{15}$. It is drunk at 97 °F (gap 32): $t=\frac{15\ln(135/32)}{\ln3}\approx19.7$ min after serving.

**Forensic case.** Room at 70 °F; body at 85 °F when found and 80 °F an hour later. Gap $15\to10$ in one hour, so $k=\ln1.5$ per hour. From 98.6 °F (gap 28.6) to 85 °F (gap 15): $t=\frac{\ln(28.6/15)}{\ln1.5}\approx1.59$ h, i.e. death about 1 h 35 min before discovery.

## See also
[[Separable Differential Equation]], [[First-Order Linear Differential Equation]], [[Exponential and Logistic Growth Models]], [[Heat Equation]]
