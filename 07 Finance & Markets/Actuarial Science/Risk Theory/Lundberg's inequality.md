---
title: "Lundberg's inequality"
domain: "Finance & Markets"
course: "Actuarial Science"
course_code: "MA318"
course_name: "Bayesian Statistics"
course_unit: "Chapter 8 - Risk Theory"
unit: "Risk Theory"
level: MSc
status: drafted
confidence: 0
tags: [bayesian-statistics, actuarial, risk-theory]
---
## Definition
**Theorem (Lundberg's inequality).** For a compound Poisson risk process with initial capital $u$, premium rate $c$, claim mgf $m_X$, and adjustment coefficient $R$,
$$
\psi(u) \le e^{-Ru}
$$

Here $R$ is the [[Adjustment coefficient]], the positive root of $\lambda+cR=\lambda m_X(R)$, and $\psi(u)$ is the infinite-horizon ruin probability of [[Ruin Theory]].

## Properties
### Proof of Lundberg's inequality (induction on claim number)
Let $\psi_k(u)$ be the probability of ruin at or before the $k$-th claim; $\psi_k(u)\uparrow\psi(u)$. Base case $k=0$: $\psi_0(u)=\mathbb 1[u<0] \le e^{-Ru}$ trivially (holds for $u\ge0$; for $u<0$ ruin is immediate and the bound is a convention). Conditioning on the time $t$ and size $x$ of the first claim:
$$
\psi_k(u) = \int_0^\infty\int_0^\infty \psi_{k-1}(u+ct-x)\,dP(x)\,\lambda e^{-\lambda t}\,dt
$$
Assuming the inductive hypothesis $\psi_{k-1}(u)\le e^{-Ru}$ for all $u$:
$$
\psi_k(u) \le \int_0^\infty\int_0^\infty e^{-R(u+ct-x)}\,dP(x)\,\lambda e^{-\lambda t}\,dt
= e^{-Ru}\int_0^\infty \lambda e^{-t(\lambda+Rc)}\,dt \int_0^\infty e^{Rx}\,dP(x)
= e^{-Ru}\cdot\frac{\lambda}{\lambda+cR}\,m_X(R) = e^{-Ru}
$$
using the defining equation $\lambda+cR=\lambda m_X(R)$ in the last step. By induction, $\psi_k(u)\le e^{-Ru}$ for all $k$, hence $\psi(u)=\lim_k\psi_k(u)\le e^{-Ru}$. $\blacksquare$

## Examples
### Exponential claims
With $X\sim\text{Exp}(\alpha)$ the [[Adjustment coefficient]] is $R=\alpha-\lambda/c$ (derived there), and using $c=(1+\theta)\lambda/\alpha$:
$$
\psi(u) \le e^{-(\alpha-\lambda/c)u} = e^{-\frac{\theta\alpha}{1+\theta}u}
$$
— the ruin-probability bound decays exponentially in both the initial capital $u$ and the premium loading $\theta$.

## See also
[[Adjustment coefficient]], [[Ruin Theory]], [[Probability of ruin]], [[Collective Risk Model]], [[Moment Generating Function]]
