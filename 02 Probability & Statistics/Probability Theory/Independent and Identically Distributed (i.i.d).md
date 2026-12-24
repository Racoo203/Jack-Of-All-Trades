---
title: Independent and Identically Distributed (i.i.d)
domain: Probability & Statistics
course: Probability Theory
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, foundations]
---
## Definition
[[Random Variable|Random variables]] $X_1,X_2,\dots$ are **i.i.d.** if

1. they are mutually [[Stochastic Independence|independent]]: every finite subcollection has a joint CDF equal to the product of the marginals; and
2. they share one distribution: $P(X_i\le x)=F(x)$ for all $i$.

So for any $n$,

$$
P(X_1\le x_1,\dots,X_n\le x_n)=\prod_{i=1}^nF(x_i).
$$

A **random sample** of size $n$ from $F$ is an i.i.d. collection $X_1,\dots,X_n$.

## Properties
### The likelihood factorises
With density or PMF $f_\theta$, $L(\theta)=\prod_if_\theta(x_i)$ and $\ell(\theta)=\sum_i\ln f_\theta(x_i)$. This sum is what makes the [[Maximum Likelihood Estimate]] tractable.

### Mean and variance of sums
With mean $\mu$ and variance $\sigma^2<\infty$, $S_n=\sum_iX_i$ satisfies $E[S_n]=n\mu$ and $\mathrm{Var}(S_n)=n\sigma^2$, because independent variables have zero covariance. Hence $\mathrm{Var}(\bar X_n)=\sigma^2/n$. The [[Law of Large Numbers]] and the [[Central Limit Theorem (CLT)]] build on this.

### The two conditions are separate
- *Identical, not independent*: $X_1=X_2=X$. Here $\mathrm{Var}(\bar X)=\sigma^2$, so averaging gains nothing.
- *Independent, not identical*: measurements from instruments of different precision.

### i.i.d. implies exchangeable, not the converse
The joint CDF above is unchanged by permuting indices, so i.i.d. variables are exchangeable. Draws without replacement from an urn are exchangeable but dependent.

### Where it fails in data
- **Time**: consecutive observations are correlated. See [[Autocorrelation Function]].
- **Groups**: several rows from the same person.
- **Drift**: the distribution changes between training and use.

With positive correlation $\rho$ between every pair, $\mathrm{Var}(\bar X_n)=\frac{\sigma^2}{n}\big(1+(n-1)\rho\big)\to\rho\sigma^2$. Standard errors computed as if i.i.d. are then too small, and shuffled [[Cross-Validation]] is too optimistic.

## Examples
- Repeated rolls of the same die: i.i.d.
- A [[Random Walk]] $S_n$ has i.i.d. *steps*, but its *positions* are neither independent nor identically distributed: $\mathrm{Var}(S_n)=n\sigma^2$ and $\mathrm{Cov}(S_m,S_n)=\min(m,n)\sigma^2$.
- 25 observations with $\rho=0.1$: the variance factor is $1+24(0.1)=3.4$, so they are worth about $25/3.4\approx7$ independent ones.

## See also
[[Stochastic Independence]], [[Random Variable]], [[Joint distribution]], [[Law of Large Numbers]], [[Central Limit Theorem (CLT)]], [[Sampling Distribution of the Sample Mean]], [[White Noise]]
