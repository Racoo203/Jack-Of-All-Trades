---
title: "Mixing Problems"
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
source_ref: "F1010 Act 03 Mezclas, S2 Actividad de mezclas; MA1002B sistemas ED Laplace (two tanks); Zill & Cullen §3.1"
tags: [differential-equations, modeling, first-order-odes]
---
## Definition
A tank holds $V(t)$ litres of a well-stirred solution containing $A(t)$ units of solute. Solution with concentration $c_{in}$ enters at rate $r_{in}$ and the mixture leaves at rate $r_{out}$. Conservation of solute (rate in minus rate out) gives
$$\frac{dA}{dt}=r_{in}\,c_{in}-r_{out}\,\frac{A(t)}{V(t)},\qquad V(t)=V_0+(r_{in}-r_{out})\,t .$$
"Well stirred" is the modelling assumption that the outflow concentration equals the tank concentration $A/V$.

## Properties
### It is a linear first-order ODE
In standard form $A'+\frac{r_{out}}{V(t)}A=r_{in}c_{in}$, solved with the integrating factor of a [[First-Order Linear Differential Equation]].
- Equal rates ($V$ constant): $A'+\frac{r}{V}A=rc_{in}$, so $A(t)=c_{in}V+(A_0-c_{in}V)e^{-rt/V}$. The amount tends to $c_{in}V$, the level at which the tank concentration equals the inflow concentration.
- Unequal rates: $V$ changes linearly, $\mu=\exp\int\frac{r_{out}}{V_0+(r_{in}-r_{out})t}dt$ is a power of $V(t)$, and the model only holds until the tank empties or overflows.

### Several tanks
Connected tanks give a [[Linear Systems of ODEs|linear system]] for the amounts $x_1,x_2,\dots$. MA1002B solves two-tank systems with the [[Laplace Transform]]: transforming each equation gives a linear algebraic system for $X_1(s),X_2(s)$, solved by elimination or Cramer's rule and inverted with [[Partial Fraction Decomposition|partial fractions]].

## Examples
**Draining with fresh water.** 300 gal of brine with 50 lb of salt; fresh water in at 3 gal/min, mixture out at 3 gal/min. Then $A'=-\frac{3}{300}A$ and $A(t)=50e^{-t/100}$ lb; half the salt is gone after $100\ln2\approx69$ min.

**Draining only.** Same tank, no inflow, outflow 3 gal/min: $V=300-3t$ and $A'=-\frac{3A}{300-3t}$, so $A=50\,\frac{300-3t}{300}$. The concentration stays $\tfrac16$ lb/gal: draining a well-mixed tank does not change its concentration.

## See also
[[First-Order Linear Differential Equation]], [[Linear Systems of ODEs]], [[Laplace Transform]], [[Exponential and Logistic Growth Models]]
