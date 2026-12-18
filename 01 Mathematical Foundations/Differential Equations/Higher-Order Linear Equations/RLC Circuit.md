---
title: "RLC Circuit"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Reto - Circuito RLC como filtros"
unit: "Higher-Order Linear Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B Reto RLC como filtro (phases I–III), Introducción a los sistemas de ED (slides); F1010 Act 04 Circuitos eléctricos; Zill & Cullen §5.1"
tags: [differential-equations, modeling, circuits]
---
## Definition
A series circuit with inductance $L$, resistance $R$, capacitance $C$ and source $E(t)$. Kirchhoff's voltage law, with $i=q'$:
$$L\,\frac{d^2q}{dt^2}+R\,\frac{dq}{dt}+\frac1C\,q=E(t),\qquad\text{equivalently}\quad L\,i''+R\,i'+\frac1Ci=E'(t).$$
It is the electrical twin of the [[Mass-Spring System]] ($L\leftrightarrow m$, $R\leftrightarrow c$, $1/C\leftrightarrow k$, $q\leftrightarrow x$, $E\leftrightarrow G$). With only $R$ and $L$ (or $R$ and $C$) it is a [[First-Order Linear Differential Equation]].

## Properties
### Natural response
Characteristic equation $Lm^2+Rm+\tfrac1C=0$. Undamped natural (resonant) frequency $\omega_0=\frac{1}{\sqrt{LC}}$; the circuit is **overdamped** if $R^2>4L/C$, **critically damped** if $R^2=4L/C$, **underdamped** (decaying oscillation) if $R^2<4L/C$. With $R>0$ the homogeneous part is a transient; the forced part is the **steady-state** response.

### Transfer functions and filters (the reto)
With zero initial conditions the [[Laplace Transform]] turns the circuit into impedances $R$, $Ls$, $\frac{1}{Cs}$ in series (see [[Mechanical and Electrical System Models]]). Taking the output across different elements gives the three basic passive filters:
$$H_C(s)=\frac{1}{LCs^2+RCs+1}\ \text{(low-pass)},\quad H_L(s)=\frac{LCs^2}{LCs^2+RCs+1}\ \text{(high-pass)},\quad H_R(s)=\frac{RCs}{LCs^2+RCs+1}\ \text{(band-pass)}.$$
Evaluating at $s=i\omega$ gives the [[Frequency Response]]: the steady-state output to $\sin\omega t$ is $\lvert H(i\omega)\rvert\sin(\omega t+\arg H(i\omega))$.

### Band-pass characteristics
<!-- ADDED: canonical, not in source notes -->
For the output across $R$, $\lvert H_R(i\omega)\rvert=\dfrac{R}{\sqrt{R^2+\left(\omega L-\frac{1}{\omega C}\right)^2}}$, which equals $1$ exactly at the **centre (resonant) frequency** $\omega_0=1/\sqrt{LC}$, where the inductive and capacitive reactances cancel. The **cut-off frequencies** $\omega_{1,2}$ are where the gain drops to $1/\sqrt2$ ($-3$ dB, half power); the **bandwidth** is $\omega_2-\omega_1=R/L$, and the quality factor $Q=\frac{\omega_0}{R/L}=\frac1R\sqrt{\frac LC}$ measures selectivity: small $R$ gives a narrow, sharp peak (radio tuning). Real filters have a transition band instead of the ideal brick-wall cut-off; active filters add amplifiers, passive ones (like this) do not.

### Systems of circuits
Circuits with several loops give [[Linear Systems of ODEs]] for the loop currents, solved by the [[Eigenvalue Method for Linear Systems]] or with Laplace (Module 2).

## Examples
$L=1$ H, $R=2\,\Omega$, $C=0.2$ F, $E=0$, $q(0)=1$, $i(0)=0$: $q''+2q'+5q=0$, $m=-1\pm2i$, underdamped, $q=e^{-t}\left(\cos2t+\tfrac12\sin2t\right)$.
Band-pass with $L=10$ mH, $C=1\,\mu$F, $R=10\,\Omega$: $\omega_0=10^4$ rad/s ($\approx1.59$ kHz), bandwidth $R/L=10^3$ rad/s, $Q=10$.

## See also
[[Mass-Spring System]], [[Homogeneous Linear ODE with Constant Coefficients]], [[Laplace Transform]], [[Transfer Function]], [[Frequency Response]], [[Bode Diagram]], [[Mechanical and Electrical System Models]], [[First-Order Linear Differential Equation]]
