---
title: "Lotka-Volterra Predator-Prey Model"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "1. Ecuaciones diferenciales ordinarias de primer orden"
unit: "Autonomous Systems and Stability"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 Modelo Presa Depredador (worksheet, zorros y conejos); MA1002B ma1002b-21 (autonomous systems); Zill & Cullen §3.3, §10.4"
tags: [differential-equations, modeling, dynamical-systems]
---
## Definition
Prey $R(t)$ (rabbits) and predators $F(t)$ (foxes):
$$\frac{dR}{dt}=aR-bRF,\qquad\frac{dF}{dt}=-cF+dRF,\qquad a,b,c,d>0 .$$
Without predators the prey grows exponentially ($aR$); without prey the predators die out ($-cF$); encounters, proportional to $RF$, reduce prey and feed predators. It is a nonlinear plane autonomous system ([[Phase Plane]]).

## Properties
### Critical points
$R(a-bF)=0$ and $F(-c+dR)=0$ give $(0,0)$ and $\left(\frac cd,\frac ab\right)$. The Jacobian is $\begin{pmatrix}a-bF&-bR\\dF&-c+dR\end{pmatrix}$.
- At $(0,0)$: eigenvalues $a,-c$, a saddle (unstable).
- At $(c/d,a/b)$: $\begin{pmatrix}0&-bc/d\\ad/b&0\end{pmatrix}$, eigenvalues $\pm i\sqrt{ac}$: a linear centre, so [[Linearization]] is inconclusive.

<!-- ADDED: canonical, not in course sources -->
### Closed orbits from a conserved quantity
Divide the equations: $\frac{dF}{dR}=\frac{F(-c+dR)}{R(a-bF)}$ is [[Separable Differential Equation|separable]]: $\int\frac{a-bF}{F}dF=\int\frac{-c+dR}{R}dR$, so
$$H(R,F)=dR-c\ln R+bF-a\ln F=\text{const}$$
along trajectories. $H$ has a strict minimum at $(c/d,a/b)$, so its level curves near it are closed: the interior point is a true **centre** and populations oscillate periodically, predators lagging prey.

### Average populations
Over one period $T$, $\frac{1}{T}\int_0^T\frac{R'}{R}dt=0$ (since $\ln R$ is periodic), and $\frac{R'}{R}=a-bF$ gives $\bar F=a/b$; likewise $\bar R=c/d$. The time averages equal the equilibrium values.
<!-- ADDED: canonical, not in source notes -->

### Logistic prey
Replacing $aR$ by $aR(1-R/K)$ (the second part of the worksheet) breaks the conserved quantity: the interior equilibrium becomes a stable spiral and oscillations die out (worked in [[Linearization]]).

## Examples
Course values $a=2$, $b=1.2$, $c=1$, $d=0.9$, with $R(0)=10$, $F(0)=2$: interior equilibrium $(10/9,\,5/3)\approx(1.11,1.67)$; the solution cycles around it forever. The worksheet integrates it with [[Euler's Method]] and $h=0.01$; plain Euler slowly spirals outward on a centre because its error adds energy, so a higher-order method ([[Runge-Kutta Methods]]) keeps the orbit closed much better.

## See also
[[Phase Plane]], [[Linearization]], [[Stability of Critical Points]], [[Exponential and Logistic Growth Models]], [[Euler's Method]]
