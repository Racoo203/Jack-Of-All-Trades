---
title: "Stochastic Discount Factor"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 2 - Portfolio Choice and State Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 2 slides and Lectures 8-9; Cochrane, Asset Pricing, ch. 1 and 6"
tags: [asset-pricing, stochastic-discount-factor]
---
## Definition
A **stochastic discount factor** (SDF, or *pricing kernel*) is a random variable $m$ that gives the price of **every** payoff:
$$
P=E[mX],\qquad\text{or for the gross return }R=X/P:\quad 1=E[mR].
$$
It is *stochastic* because its value depends on the state of the economy, and it is a *discount factor* because it takes future payoffs to today.

In the consumption model $m=\delta\frac{U'(\tilde c_1)}{U'(c_0)}$, the marginal rate of substitution between today and tomorrow ([[Consumption and Portfolio Choice]]).

## Properties
### It generalises ordinary discounting
Without risk, $P=\frac X{1+r_F}$. With risk, one would use a different rate for each asset. With $m$, the same factor serves for all, and the risk adjustment comes from the covariance:
$$
P=\frac{E[X]}{1+r_F}+\operatorname{Cov}(m,X).
$$
*Proof.* $E[mX]=E[m]E[X]+\operatorname{Cov}(m,X)$, and for the risk-free asset $1=E[m](1+r_F)$. $\blacksquare$

A payoff that arrives when $m$ is high (bad times) is worth more.

### Risk premium
From $1=E[m]E[R]+\operatorname{Cov}(m,R)$, with $R_F=1/E[m]$,
$$
E[R]-R_F=-R_F\operatorname{Cov}(m,R)=\underbrace{\frac{\operatorname{Cov}(m,R)}{\operatorname{Var}(m)}}_{\beta_{R,m}}\underbrace{\left(-\frac{\operatorname{Var}(m)}{E[m]}\right)}_{\lambda_m}.
$$

> [!warning] Course deck
> Lectures 8-9 end this formula in $E(R)=\beta_{i,m}\lambda_m$. The $R_F$ is missing: $E(R)=R_F+\beta_{i,m}\lambda_m$.

### States, state prices and risk-neutral probabilities
With discrete states of probability $\pi_s$, the state price is $\alpha_s=\pi_sm_s$ and the [[Risk-neutral pricing|risk-neutral probability]] is $\hat\pi_s=(1+r_F)\pi_sm_s$. So
$$
m_s=\frac{1}{1+r_F}\,\frac{\hat\pi_s}{\pi_s}.
$$
See [[Arrow Securities and State Prices]].

### Existence and uniqueness
- There is an $m$ if and only if the [[Law of One Price]] holds.
- There is an $m>0$ if and only if there is no arbitrage ([[Fundamental Theorem of Asset Pricing]]).
- It is unique if and only if the market is complete.

### Each model is a choice of $m$
| Model | $m$ |
|---|---|
| [[Consumption CAPM]] | $\delta U'(\tilde c_1)/U'(c_0)$ |
| [[CAPM]] | $a-b\,R_M$ |
| [[Factor model]] | $a+b_1f_1+\dots+b_Kf_K$ |

A linear $m$ is equivalent to $E[R_i]-R_F=\sum_k\beta_{ik}\lambda_k$. *Proof for one factor.* $E[R]-R_F=-R_F\operatorname{Cov}(a+bf,R)=\frac{\operatorname{Cov}(f,R)}{\operatorname{Var}(f)}\cdot\big(-R_Fb\operatorname{Var}(f)\big)=\beta\lambda$. $\blacksquare$ The coefficients $b_k$ of $m$ are not the betas of the assets. If the factor is itself an excess return, $\lambda=E[f]$.

### Bound on the Sharpe ratio
<!-- ADDED: canonical (Hansen and Jagannathan), not in source notes -->
$$
\frac{\lvert E[R]-R_F\rvert}{\sigma(R)}\le\frac{\sigma(m)}{E[m]}.
$$
*Proof.* $E[R]-R_F=-\rho_{m,R}\,\sigma(R)\frac{\sigma(m)}{E[m]}$ and $\lvert\rho\rvert\le1$. $\blacksquare$ A market with an annual [[Sharpe ratio]] of 0.4 requires an $m$ that varies a lot, and aggregate consumption varies little: this is the **equity premium puzzle**.

## Examples
**From prices** (course). An asset is worth 100 and will be worth 150 or 80, with probability ½ each; $r_F=2\%$. $\hat\pi_u=\frac{102-80}{70}=\frac{11}{35}$, so $m_u=\frac{0.3143}{1.02\cdot0.5}=0.616$ and $m_d=1.345$. A pound in the bad state is worth more than twice as much.

**From consumption.** $\delta=0.97$, $U'(c)=c^{-2}$, $c_0=1$ and $c_1=1.06$ or $0.96$, equally likely. $m=(0.863,\,1.053)$ and $R_F=1.0439$.

| Payoff | Price | $E[R]-R_F$ |
|---|---|---|
| (1, 1) bond | 0.958 | 0 |
| (1.2, 0.9) share | 0.992 | +1.5 % |
| (0, 1) insurance | 0.526 | −9.4 % |

The insurance is bought although it loses on average.

## See also
[[Consumption and Portfolio Choice]], [[Consumption CAPM]], [[Arrow Securities and State Prices]], [[Risk-neutral pricing]], [[Fundamental Theorem of Asset Pricing]], [[Factor model]], [[Equivalent Probability Measures]]
