---
title: "Generalised Extreme Value Distribution"
domain: "Probability & Statistics"
course: "Extreme Value Theory"
course_code: "MA216"
course_name: "Survival Analysis"
course_unit: "Chapter 9 - Extreme Value Theory"
level: MSc
status: drafted
confidence: 0
tags: [survival-analysis, extreme-value-theory, gev]
---
## Definition
The **Generalised Extreme Value (GEV) distribution** is the limiting law of normalised block maxima in [[Extreme Value Theory]].

### Distribution of the block maximum
For i.i.d. $X_1,\dots,X_n$ with common cdf $F$, and $X_M=\max\{X_1,\dots,X_n\}$:
$$
P(X_M\leq x) = P(X_1\leq x,\dots,X_n\leq x) = P(X_1\leq x)\cdots P(X_n\leq x) = [F(x)]^n
$$
Since $[F(x)]^n\to 0$ or $1$ pointwise as $n\to\infty$ (a degenerate limit), we instead standardise: find sequences $\alpha_n$ and $\beta_n>0$ such that
$$
\lim_{n\to\infty} P\left(\frac{X_M-\alpha_n}{\beta_n}\leq x\right) = \lim_{n\to\infty}[F(\beta_n x+\alpha_n)]^n
$$
converges to a non-degenerate distribution depending only on $x$.

## Properties
### Extreme Value Theorem (Fisher–Tippett–Gnedenko)
There exist constants $\alpha_n,\beta_n$ such that the standardised maximum converges to
$$
\lim_{n\to\infty}[F(\beta_n x+\alpha_n)]^n = H(x)
$$
where
$$
H(x) = \begin{cases} \exp\left[-\left(1+\gamma\dfrac{x-\alpha}{\beta}\right)^{-1/\gamma}\right] & \gamma\neq 0 \\[4pt] \exp\left[-\exp\left(-\dfrac{x-\alpha}{\beta}\right)\right] & \gamma=0 \end{cases}
$$
with **location** $\alpha$, **scale** $\beta>0$, and **shape** $\gamma$ — the **Generalised Extreme Value (GEV)** distribution. In practice, $X_M\approx \alpha_n+\beta_n\,\mathrm{GEV}(\alpha,\beta,\gamma)$, so maxima can be modelled via the GEV without knowing the distribution of the individual claims.

### Worked derivation: Exponential ($\to$ Gumbel, $\gamma=0$)
For $F(x)=1-e^{-\lambda x}$, choose $\alpha_n=\frac{1}{\lambda}\ln n$, $\beta_n=\frac{1}{\lambda}$:
$$
\lim_{n\to\infty}[F(\beta_n x+\alpha_n)]^n = \lim_{n\to\infty}\left[1-\exp\left(-\lambda\left(\tfrac{1}{\lambda}x+\tfrac{1}{\lambda}\ln n\right)\right)\right]^n = \lim_{n\to\infty}\{1-\exp(-x-\ln n)\}^n = \lim_{n\to\infty}\left(1-\frac{e^{-x}}{n}\right)^n = e^{-e^{-x}}
$$
using $\lim_{n\to\infty}(1+x/n)^n=e^x$. This is the $\gamma=0$ (Gumbel) case.

### Worked derivation: Uniform ($\to$ Weibull-type, $\gamma=-1$)
For $F(x)=x$ on $[0,1]$, choose $\alpha_n=1$, $\beta_n=1/n$:
$$
\lim_{n\to\infty}[F(\beta_n x+\alpha_n)]^n = \lim_{n\to\infty}\left[\frac{x}{n}+1\right]^n = e^x
$$
which is a GEV with $\alpha=0,\beta=1,\gamma=-1$ (finite upper endpoint at $x=0$, since the standardised variable cannot exceed $0$).

The value of $\gamma$ sorts distributions into the three [[Maximum Domain of Attraction|maximum domains of attraction]] (Weibull-type, Gumbel, Fréchet).

### GEV scaling laws
Since $\alpha_n,\beta_n$ depend on the block size $n$, choosing a different block size $M^*=kM$ requires rescaling rather than refitting from scratch: if $X_M\sim\mathrm{GEV}(\mu,\sigma,\xi)$, then $X_{M^*}\sim\mathrm{GEV}(\mu^*,\sigma^*,\xi)$ with
$$
\mu^* = \begin{cases}\mu+\sigma\dfrac{k^\xi-1}{\xi} & \xi\neq 0\\ \mu+\sigma\log(k) & \xi=0\end{cases}, \qquad \sigma^*=\sigma k^\xi
$$
(the shape $\xi$ is unchanged by rescaling the block size). Choosing block size in practice is a bias-variance trade-off: too large (few blocks) leaves too little data to fit the GEV; too small, and the asymptotic GEV approximation no longer holds.

## Examples
**Pareto claims, GEV (Fréchet) approximation.** Claims follow $\mathrm{Pareto}(\kappa=50,\alpha=2)$. $P(X>400)=1-(1-(50/400)^2)=1/64$. For the maximum of 100 claims, the exact probability is $1-(1-1/64)^{100}=0.7929$; the Fréchet-GEV approximation (using $a_{100}=1/\alpha=0.5$, $b_{100}=\kappa\cdot100^{1/\alpha}=500$, $c_{100}=\kappa\cdot100^{1/\alpha}/\alpha=250$) gives $0.7904$ — close agreement even at $n=100$.

**Exponential claims, GEV (Gumbel) approximation.** Claims follow Exponential with mean $1/\lambda=100$. $P(X>400)=e^{-4}=0.0183$. The exact probability the maximum of 100 claims exceeds 400 is $1-(1-e^{-4})^{100}=0.8425$; the Gumbel-GEV approximation (using $\alpha_{100}=\frac{1}{\lambda}\ln100=460.517$, $\beta_{100}=1/\lambda=100$) gives $0.8398$.

## See also
[[Extreme Value Theory]], [[Maximum Domain of Attraction]], [[Generalised Pareto Distribution]], [[Exponential distribution]], [[Pareto distribution]], [[Central Limit Theorem (CLT)]]
