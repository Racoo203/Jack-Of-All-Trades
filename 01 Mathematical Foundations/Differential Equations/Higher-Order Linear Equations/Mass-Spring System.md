---
title: "Mass-Spring System"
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
source_ref: "F1010 S3_A1 Masa resorte, Tarea 1 Masa resorte, Puente de Tacoma, Rascacielos; Zill & Cullen §5.1"
tags: [differential-equations, second-order-odes, modeling]
---
## Definition
A mass $m$ on a spring of stiffness $k$ (Hooke: $F=-kx$) with viscous damping $c$ ($F=-c\,x'$) and external force $G(t)$ obeys Newton's second law:
$$m\,x''+c\,x'+k\,x=G(t)\qquad\Longleftrightarrow\qquad x''+2\lambda x'+\omega_0^2x=\frac{G(t)}{m},$$
with $2\lambda=c/m$ and **natural frequency** $\omega_0=\sqrt{k/m}$. $x$ is measured from the equilibrium position, where gravity and the static spring stretch cancel.

## Properties
### Free undamped motion ($c=0$, $G=0$)
$x=c_1\cos\omega_0t+c_2\sin\omega_0t=A\sin(\omega_0t+\phi)$ with amplitude $A=\sqrt{c_1^2+c_2^2}$ and period $2\pi/\omega_0$.

### Free damped motion
Characteristic roots $-\lambda\pm\sqrt{\lambda^2-\omega_0^2}$ (see [[Homogeneous Linear ODE with Constant Coefficients]]):
| Case | Condition | Motion |
|---|---|---|
| overdamped | $c^2>4mk$ | $e^{-\lambda t}(c_1e^{\mu t}+c_2e^{-\mu t})$, no oscillation |
| critically damped | $c^2=4mk$ | $(c_1+c_2t)e^{-\lambda t}$, crosses equilibrium at most once |
| underdamped | $c^2<4mk$ | $e^{-\lambda t}(c_1\cos\omega_dt+c_2\sin\omega_dt)$, $\omega_d=\sqrt{\omega_0^2-\lambda^2}$ |
All three decay to $0$; this matches the damping-ratio picture $\zeta=\lambda/\omega_0$ of [[Second-Order System Response]].

### Forced motion and resonance
For $G=F_0\cos\gamma t$ the solution is transient (homogeneous part, decays if $c>0$) plus steady state.
- Undamped, $\gamma\neq\omega_0$: $x_p=\frac{F_0/m}{\omega_0^2-\gamma^2}\cos\gamma t$, large when $\gamma\approx\omega_0$; the sum of two cosines with close frequencies shows **beats**.
- Undamped, $\gamma=\omega_0$ (**pure resonance**): the forcing solves the homogeneous equation, so the [[Method of Undetermined Coefficients]] needs an extra $t$, $x_p=\frac{F_0}{2m\omega_0}\,t\sin\omega_0t$: unbounded growth.
- Damped: steady-state amplitude $\dfrac{F_0}{\sqrt{(k-m\gamma^2)^2+(c\gamma)^2}}$, maximal near $\omega_0$ but finite.

### Electrical analogue
$L\,q''+R\,q'+\frac1Cq=E(t)$ for a series circuit: $m\leftrightarrow L$, $c\leftrightarrow R$, $k\leftrightarrow1/C$. See [[RLC Circuit]].

### The Tacoma Narrows bridge (F1010 reading)
The 1940 collapse is often cited as resonance, but resonance needs the forcing frequency to match the natural frequency, and the wind did not supply that. The course reading follows Lazer and McKenna: a **nonlinear** restoring force (cables that resist stretching but not compression, $h(y)$ piecewise linear with different slopes for $y\ge0$ and $y<0$) with forcing $\sin4t$ can produce large oscillations that a linear model would not.

## Examples
$m=1$, $c=2$, $k=5$, $x(0)=1$, $x'(0)=0$: roots $-1\pm2i$, underdamped, $x=e^{-t}(\cos2t+\tfrac12\sin2t)$.
$x''+4x=\sin2t$, $x(0)=x'(0)=0$: $x=\tfrac18\sin2t-\tfrac14t\cos2t$, oscillation with linearly growing amplitude.

## See also
[[Homogeneous Linear ODE with Constant Coefficients]], [[Method of Undetermined Coefficients]], [[RLC Circuit]], [[Mechanical and Electrical System Models]], [[Second-Order System Response]], [[Laplace Transform]]
