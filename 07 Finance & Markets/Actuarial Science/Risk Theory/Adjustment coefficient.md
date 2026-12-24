---
title: "Adjustment coefficient"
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
For a [[Ruin Theory|ruin process]] with claims $X\ge0$, $E[X]=\mu_1>0$, the **adjustment coefficient** $R$ is the positive root of
$$
\lambda + cR = \lambda\, m_X(R)
$$
equivalently (writing $S$ for total claims in a unit interval, compound Poisson with mgf $m_S(R)=\exp\{\lambda(m_X(R)-1)\}$): $e^{Rc}=E[e^{RS}] \iff Rc=\log m_S(R) \iff \lambda+cR=\lambda m_X(R)$.

Its main use is the exponential bound on the ruin probability given by [[Lundberg's inequality]].

## Properties
### Existence of a positive root
Let $g(r)=\lambda m_X(r)-\lambda-cr$. Then $g(0)=0$ (since $m_X(0)=1$); $g'(0)=\lambda\mu_1-c<0$ (using the loading condition $c>\lambda\mu_1$); and $g''(r)=\lambda E[X^2e^{rX}]>0$, so $g$ is convex with $g'(0)<0$. Since $m_X(r)\to\infty$ as $r$ approaches the boundary $\gamma$ of its domain of existence, $g(r)\to\infty$ for some $r<\gamma$, so by continuity and convexity there is exactly one root $R>0$ (besides the trivial root at $0$).

## Examples
### Worked derivation: exponential claims
$X\sim\text{Exp}(\alpha)$: $\mu_1=1/\alpha$, $m_X(t)=\frac{\alpha}{\alpha-t}$. Substituting into $\lambda+cR=\lambda m_X(R)$:
$$
\lambda\alpha = (\lambda+cR)(\alpha-R) = \lambda\alpha + (c\alpha-\lambda)R - cR^2 \implies (c\alpha-\lambda)R - cR^2 = 0
$$
so $R=0$ or $R=\alpha-\lambda/c$. Since $c>\lambda\mu_1=\lambda/\alpha$, the second root is positive, so $R=\alpha-\lambda/c$.

## See also
[[Lundberg's inequality]], [[Ruin Theory]], [[Surplus Process]], [[Collective Risk Model]], [[Moment Generating Function]], [[Probability of ruin]]
