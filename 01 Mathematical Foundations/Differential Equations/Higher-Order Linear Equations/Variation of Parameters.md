---
title: "Variation of Parameters"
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
source_ref: "F1010 Método de variación de parámetros - orden dos, S2_A2 Teoría de las EDL, Quiz AC4; MA1002B ma1002b-13 (systems); Zill & Cullen §4.6"
tags: [differential-equations, linear-odes]
---
## Definition
Given a fundamental set $y_1,y_2$ of $y''+P(x)y'+Q(x)y=0$, a particular solution of $y''+P(x)y'+Q(x)y=R(x)$ is
$$y_p=u_1y_1+u_2y_2,\qquad u_1=-\int\frac{y_2R}{W}\,dx,\qquad u_2=\int\frac{y_1R}{W}\,dx,$$
where $W=W(y_1,y_2)=y_1y_2'-y_1'y_2$. The equation must be in normal form (leading coefficient 1); $P,Q$ need not be constant.

## Properties
### Derivation
Replace the constants of $y_h=c_1y_1+c_2y_2$ by functions: $y_p=u_1y_1+u_2y_2$. Then $y_p'=(u_1'y_1+u_2'y_2)+(u_1y_1'+u_2y_2')$. Only one condition (the ODE) is required of two unknown functions, so impose
$$u_1'y_1+u_2'y_2=0. \tag{1}$$
Then $y_p''=u_1'y_1'+u_2'y_2'+u_1y_1''+u_2y_2''$. Substituting and using that $y_1,y_2$ solve the homogeneous equation:
$$u_1'y_1'+u_2'y_2'=R. \tag{2}$$
(1)–(2) is a linear system with determinant $W\neq0$; Cramer's rule gives $u_1'=-y_2R/W$, $u_2'=y_1R/W$.

### First-order case
For $y'+Py=Q$, $y_p=u\,v$ with $u=e^{-\int P}$ and $v'=Q/u$: the formula of the [[First-Order Linear Differential Equation]].

### Systems (MA1002B)
For $\mathbf x'=A\mathbf x+\mathbf f(t)$ with fundamental matrix $\Phi(t)$ (columns = independent solutions), try $\mathbf x_p=\Phi(t)\mathbf u(t)$. Since $\Phi'=A\Phi$, the product rule leaves $\Phi\mathbf u'=\mathbf f$, so
$$\mathbf x_p=\Phi(t)\int\Phi(t)^{-1}\mathbf f(t)\,dt,$$
integrated component by component. With $\Phi=e^{At}$ this is the variation-of-constants formula of the [[Matrix Exponential]]. The scalar formula is the special case of the companion system.

<!-- ADDED: canonical, not in course sources -->
### Compared with undetermined coefficients
Works for any continuous $R$ and for variable coefficients, but needs $y_1,y_2$ and two integrals that may not be elementary. The [[Method of Undetermined Coefficients]] is quicker when it applies.

## Examples
$y''+y=\tan x$ on $(-\tfrac\pi2,\tfrac\pi2)$: $y_1=\cos x$, $y_2=\sin x$, $W=1$.
$u_1=-\int\sin x\tan x\,dx=\sin x-\ln\lvert\sec x+\tan x\rvert$, $u_2=\int\sin x\,dx=-\cos x$. So
$$y=c_1\cos x+c_2\sin x-\cos x\,\ln\lvert\sec x+\tan x\rvert .$$
$y''-y=e^{2x}$: $y_1=e^x$, $y_2=e^{-x}$, $W=-2$, $u_1=\tfrac12\int e^{x}dx$, $u_2=-\tfrac12\int e^{3x}dx$, giving $y_p=\tfrac12e^{2x}-\tfrac16e^{2x}=\tfrac13e^{2x}$.

## See also
[[Linear Ordinary Differential Equation]], [[Method of Undetermined Coefficients]], [[First-Order Linear Differential Equation]], [[Linear Systems of ODEs]], [[Matrix Exponential]]
