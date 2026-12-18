---
title: "First-Order Linear Differential Equation"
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
source_ref: "F1010 S2_A2 Teoría de las EDL, S2_A0 Reconociendo ED lineales, Act 04 Circuitos eléctricos; Zill & Cullen §2.3"
tags: [differential-equations, first-order-odes]
---
## Definition
A first-order ODE is **linear** if it can be written in **standard form**
$$\frac{dy}{dx}+P(x)\,y=Q(x).$$
It is **homogeneous** when $Q\equiv0$. With $P,Q$ continuous on $I$, the general solution on $I$ is
$$y=e^{-\int P\,dx}\left[\int Q(x)\,e^{\int P\,dx}\,dx+C\right].$$

## Properties
### Integrating factor
Multiply by $\mu(x)=e^{\int P\,dx}$. Since $\mu'=P\mu$, the left side becomes an exact derivative: $\mu y'+\mu Py=(\mu y)'$. So $(\mu y)'=\mu Q$, integrate and divide by $\mu$.

### Variation of parameters (the course's first method)
Step 1: the homogeneous equation $y'+Py=0$ is [[Separable Differential Equation|separable]]; its solutions are $y_h=Cu$ with $u=e^{-\int P\,dx}$ and $u'+Pu=0$.
Step 2: look for $y=u\,v$. Then $u'v+uv'+Puv=Q$, and the bracket $u'+Pu$ vanishes, leaving $uv'=Q$, so $v=\int Q/u\,dx+C$ and $y=u\left(\int\frac{Q}{u}dx+C\right)$, the same formula. This is the first-order case of [[Variation of Parameters]].

### Structure of the solution
$y=Ce^{-\int P}+y_p$: the general solution is the homogeneous family plus one particular solution, the first instance of the superposition structure of [[Linear Ordinary Differential Equation|linear ODEs]]. When $P$ is a positive constant, the homogeneous part $Ce^{-Pt}$ is a **transient** and $y_p$ the **steady state**.

### Typical models
[[Mixing Problems]] (salt in a tank), RL and RC circuits ($L\,i'+Ri=E(t)$, $Rq'+q/C=E(t)$), [[Newton's Law of Cooling]] (also separable), and continuously compounded interest with deposits.

## Examples
**RL circuit (F1010 Act 04).** $L=0.02$ H, $R=1\,\Omega$, $E(t)=\sin100t$, $i(0)=0$. Standard form $i'+50i=50\sin100t$, $\mu=e^{50t}$:
$$i(t)=\tfrac15\sin100t-\tfrac25\cos100t+\tfrac25e^{-50t}.$$
The exponential is the transient; the steady state oscillates at the source frequency with amplitude $\tfrac{1}{\sqrt5}$ and lags the source.

## See also
[[Ordinary Differential Equation]], [[Separable Differential Equation]], [[Variation of Parameters]], [[Mixing Problems]], [[RLC Circuit]], [[First-Order System Response]]
