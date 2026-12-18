---
title: "Method of Undetermined Coefficients"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "2. Ecuaciones diferenciales ordinarias de segundo orden"
unit: "Higher-Order Linear Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 S3_A2 Coeficientes indeterminados (teoría), S3_A4 Actividad EDCC H y NH; MA1002B ma1002b-13 (systems); Zill & Cullen §4.4"
tags: [differential-equations, second-order-odes, linear-odes]
---
## Definition
For $y''+ay'+by=R(x)$ with constant $a,b$ and a forcing $R$ built from polynomials, exponentials, sines and cosines (and their products and sums), guess a particular solution $y_p$ of the same shape with unknown coefficients, substitute, and match coefficients. Then $y=y_h+y_p$.

| $R(x)$ | trial $y_p$ | root to check |
|---|---|---|
| $P_n(x)=a_nx^n+\dots+a_0$ | $A_nx^n+\dots+A_0$ | $0$ |
| $Ce^{kx}$ | $Ae^{kx}$ | $k$ |
| $C\cos qx$ or $D\sin qx$ (or both) | $A\cos qx+B\sin qx$ | $\pm qi$ |
| $e^{px}(C\cos qx+D\sin qx)$ | $e^{px}(A\cos qx+B\sin qx)$ | $p\pm qi$ |
| $P_n(x)e^{kx}$ | $(A_nx^n+\dots+A_0)e^{kx}$ | $k$ |

**Modification rule.** If the root in the last column is a root of the characteristic equation of multiplicity $r$, multiply the trial by $x^r$ (for a sine/cosine pair, by $x$ when $\pm qi$ or $p\pm qi$ is a simple root).
<!-- CORRECTED: original said the pure sine/cosine row should be checked against "p ± qi"; changed because for R = C cos(qx) the relevant root is ±qi (p = 0); p ± qi is the check for e^{px} times sine/cosine. -->

## Properties
<!-- ADDED: canonical, not in course sources -->
### Why it works
Each admissible $R$ is annihilated by a constant-coefficient operator $M(D)$ (e.g. $(D-k)$ for $e^{kx}$, $D^2+q^2$ for $\cos qx$, $D^{n+1}$ for $P_n$). Applying $M(D)$ to $L(D)y=R$ gives the homogeneous equation $M(D)L(D)y=0$, whose solutions are known from the [[Homogeneous Linear ODE with Constant Coefficients|characteristic roots]]. Dropping the terms already in $y_h$ leaves exactly the trial form above; the factor $x^r$ appears when $M$ and $L$ share a root.

### Limits
It needs constant coefficients and a forcing of the listed type. For $R=\tan x$, $\sec x$, $\ln x$, $e^{x}/x$, or for variable coefficients, use [[Variation of Parameters]].

### Systems
MA1002B uses the same idea for $\mathbf x'=A\mathbf x+\mathbf f(t)$: guess $\mathbf x_p$ with the shape of $\mathbf f$ but with unknown constant **vectors** (e.g. $\mathbf f=\mathbf b\,t+\mathbf c$ gives $\mathbf x_p=\mathbf a_1t+\mathbf a_0$), with the same caution when $\mathbf f$ contains terms already in $\mathbf x_h$.

## Examples
$y''-3y'-4y=3e^{2x}$: trial $Ae^{2x}$ gives $(4-6-4)A=3$, $A=-\tfrac12$.
$y''-3y'-4y=e^{-x}$: $-1$ is a simple characteristic root, so try $Axe^{-x}$: $y_p''-3y_p'-4y_p=-5Ae^{-x}$, $A=-\tfrac15$.
$y''+4y=\sin2x$ (resonance): $\pm2i$ are roots, try $x(A\cos2x+B\sin2x)$, giving $y_p=-\tfrac14x\cos2x$, which grows linearly (see [[Mass-Spring System]]).

## See also
[[Homogeneous Linear ODE with Constant Coefficients]], [[Variation of Parameters]], [[Linear Ordinary Differential Equation]], [[Mass-Spring System]], [[Laplace Transform]]
