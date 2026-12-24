---
title: KL-divergence
domain: Probability & Statistics
course: Probability Theory
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, information-theory]
---
## Definition
The **Kullback–Leibler divergence** (relative entropy) of $Q$ from $P$ is

$$
D_{KL}(P\Vert Q)=\sum_xp(x)\ln\frac{p(x)}{q(x)}\qquad\text{or}\qquad\int p(x)\ln\frac{p(x)}{q(x)}\,dx ,
$$

with $0\ln0=0$, and $D_{KL}=\infty$ if $P$ gives positive probability to a set where $Q$ gives none. It is the expected log-likelihood ratio when $P$ is true. Natural logs give nats; base 2 gives bits.

## Properties
### Gibbs' inequality
**$D_{KL}(P\Vert Q)\ge0$, with equality iff $P=Q$.**

*Proof.* $\ln t\le t-1$, with equality only at $t=1$. So, summing where $p>0$,

$$
-D_{KL}(P\Vert Q)=\sum p\ln\frac qp\le\sum p\Big(\frac qp-1\Big)=\sum_{p>0}q-1\le0 .
$$

Equality requires $q=p$ wherever $p>0$, and then $Q$ has no mass left elsewhere. $\blacksquare$

### Not a distance
It is not symmetric and does not satisfy the triangle inequality. The direction matters when fitting $Q$ to $P$:

- minimising $D_{KL}(P\Vert Q)$ punishes $q\approx0$ where $p>0$, so $Q$ spreads to **cover** all of $P$;
- minimising $D_{KL}(Q\Vert P)$ punishes $q>0$ where $p\approx0$, so $Q$ **concentrates** on one mode. Variational inference uses this direction.

### Entropy and maximum likelihood
$D_{KL}(P\Vert Q)=H(P,Q)-H(P)$, cross-entropy minus [[Shannon entropy]]. For data with empirical distribution $\hat P$ and a model $Q_\theta$, $H(\hat P)$ does not depend on $\theta$, so

$$
\arg\min_\theta D_{KL}(\hat P\Vert Q_\theta)=\arg\max_\theta\frac1n\sum_i\ln q_\theta(x_i),
$$

the [[Maximum Likelihood Estimate]].

### Additivity
For independent components, $D_{KL}(P_1\otimes P_2\Vert Q_1\otimes Q_2)=D_{KL}(P_1\Vert Q_1)+D_{KL}(P_2\Vert Q_2)$, since the log of a product is a sum.

### Two normal distributions
$$
D_{KL}\big(N(\mu_1,\sigma_1^2)\Vert N(\mu_2,\sigma_2^2)\big)=\ln\frac{\sigma_2}{\sigma_1}+\frac{\sigma_1^2+(\mu_1-\mu_2)^2}{2\sigma_2^2}-\frac12 .
$$

*Derivation.* The log-ratio is $\ln\frac{\sigma_2}{\sigma_1}-\frac{(x-\mu_1)^2}{2\sigma_1^2}+\frac{(x-\mu_2)^2}{2\sigma_2^2}$. Under $P$ the second term averages $-\tfrac12$, and $E[(X-\mu_2)^2]=\sigma_1^2+(\mu_1-\mu_2)^2$. $\blacksquare$

With $\mu_2=0$, $\sigma_2=1$ this is the regulariser of the [[Variational Autoencoder]].

## Examples
$P=(0.5,0.5)$, $Q=(0.9,0.1)$:

- $D_{KL}(P\Vert Q)=0.5\ln\frac{0.5}{0.9}+0.5\ln\frac{0.5}{0.1}=0.511$ nats;
- $D_{KL}(Q\Vert P)=0.9\ln1.8+0.1\ln0.2=0.368$ nats.

## See also
[[Shannon entropy]], [[Cross-Entropy Loss]], [[Maximum Likelihood Estimate]], [[Likelihood Ratio Test]], [[Variational Autoencoder]], [[t-SNE]], [[Information Criteria (AIC and BIC)]], [[Convex Function]]
