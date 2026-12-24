---
title: "Law of Large Numbers"
domain: "Probability & Statistics"
course: "Probability Theory"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [probability, limit-theorems]
---
## Definition
Let $X_1,X_2,\dots$ be [[Independent and Identically Distributed (i.i.d)|i.i.d.]] with $E\lvert X_1\rvert<\infty$ and mean $\mu$, and $\bar X_n=\frac1n\sum_{i=1}^nX_i$.

- **Weak law**: $\bar X_n\to\mu$ in probability: for every $\varepsilon>0$, $P(\lvert\bar X_n-\mu\rvert>\varepsilon)\to0$.
- **Strong law**: $\bar X_n\to\mu$ almost surely: $P\big(\lim_n\bar X_n=\mu\big)=1$.

The strong law implies the weak one. The weak law speaks about each large $n$ separately; the strong law speaks about the whole path.

## Properties
### Proof of the weak law (finite variance)
If $\mathrm{Var}(X_1)=\sigma^2<\infty$, then $\mathrm{Var}(\bar X_n)=\sigma^2/n$, and [[Chebyshev's Theorem]] gives

$$
P(\lvert\bar X_n-\mu\rvert>\varepsilon)\le\frac{\sigma^2}{n\varepsilon^2}\longrightarrow0 .\qquad\blacksquare
$$

Only zero correlation was used, so uncorrelated variables with bounded variance are enough here.

### Proof of the strong law (finite fourth moment)
Take $\mu=0$ and $S_n=\sum_iX_i$. In $E[S_n^4]$, every term containing some $X_i$ exactly once vanishes, leaving

$$
E[S_n^4]=nE[X_1^4]+3n(n-1)\,(E[X_1^2])^2\le Cn^2 .
$$

So $\sum_nE[(S_n/n)^4]\le\sum_nC/n^2<\infty$. Then $\sum_n(S_n/n)^4$ has finite expectation, hence is finite almost surely, and its terms must tend to $0$. $\blacksquare$

The fourth moment is a convenience: the theorem is true with only $E\lvert X_1\rvert<\infty$ (Kolmogorov), with a longer proof.

### The mean must exist
For the standard Cauchy distribution $E\lvert X\rvert=\infty$, and $\bar X_n$ is again standard Cauchy for every $n$. Averaging does nothing.

### What it does not say
- **No compensation.** After ten heads the next toss is still fair. The proportion tends to $\tfrac12$ because the early excess is diluted by $n$, not cancelled. The *count* difference typically grows, like $\sqrt n$.
- **No rate.** For that, use the [[Central Limit Theorem (CLT)]] (typical error $\sigma/\sqrt n$) or [[Hoeffding's Inequality]] (guaranteed bounds).

### Consequences
- Relative frequencies converge to probabilities: apply the law to indicator variables.
- The [[Monte Carlo Method]] works: $\frac1n\sum h(X_i)\to E[h(X)]$.
- For dependent data the analogue is the [[Ergodic theorem]].

## Examples
Fair die: $\mu=3.5$, $\sigma^2=35/12\approx2.917$. For $\varepsilon=0.1$ and $n=10\,000$, Chebyshev bounds the probability of missing $3.5$ by more than $0.1$ by $2.917/(10^4\times0.01)=0.029$. The normal approximation gives $\sigma/\sqrt n=0.0171$, so $0.1$ is almost six standard errors and the true probability is far smaller.

## See also
[[Expected Value]], [[Central Limit Theorem (CLT)]], [[Chebyshev's Theorem]], [[Hoeffding's Inequality]], [[Monte Carlo Method]], [[Ergodic theorem]], [[Monte Carlo Learning]], [[Stochastic Approximation]]
