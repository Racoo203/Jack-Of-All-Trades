---
title: Dirichlet Distribution
domain: Probability & Statistics
course: Probability Theory
unit: Distributions
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, distributions, bayesian]
---
## Definition
The **Dirichlet distribution** with parameters $\alpha_1,\dots,\alpha_K>0$ is a distribution over probability vectors $\theta=(\theta_1,\dots,\theta_K)$, $\theta_k\ge0$, $\sum_k\theta_k=1$. With $\alpha_0=\sum_k\alpha_k$, its density with respect to $(\theta_1,\dots,\theta_{K-1})$ is

$$
f(\theta)=\frac{\Gamma(\alpha_0)}{\prod_{k=1}^K\Gamma(\alpha_k)}\prod_{k=1}^K\theta_k^{\alpha_k-1}.
$$

For $K=2$ it is the [[Beta distribution]] of $\theta_1$, with parameters $(\alpha_1,\alpha_2)$.

## Properties
### Moments
$$
E[\theta_k]=\frac{\alpha_k}{\alpha_0},\qquad \mathrm{Var}(\theta_k)=\frac{\alpha_k(\alpha_0-\alpha_k)}{\alpha_0^2(\alpha_0+1)},\qquad \mathrm{Cov}(\theta_j,\theta_k)=-\frac{\alpha_j\alpha_k}{\alpha_0^2(\alpha_0+1)}\ (j\ne k).
$$

*Derivation.* Multiplying the density by $\theta_k$ raises $\alpha_k$ by one, so the integral is a ratio of normalising constants: $E[\theta_k]=\frac{\Gamma(\alpha_0)}{\Gamma(\alpha_0+1)}\cdot\frac{\Gamma(\alpha_k+1)}{\Gamma(\alpha_k)}=\frac{\alpha_k}{\alpha_0}$. In the same way $E[\theta_k^2]=\frac{\alpha_k(\alpha_k+1)}{\alpha_0(\alpha_0+1)}$ and $E[\theta_j\theta_k]=\frac{\alpha_j\alpha_k}{\alpha_0(\alpha_0+1)}$; subtract products of means. $\blacksquare$

The means depend only on the proportions $\alpha_k/\alpha_0$. The total $\alpha_0$ sets the **concentration**: larger $\alpha_0$, tighter around the mean. If all $\alpha_k<1$, mass moves to the corners of the simplex and draws tend to be sparse.

### Conjugate to the multinomial
If $\theta\sim\text{Dir}(\alpha)$ and the counts $n=(n_1,\dots,n_K)$ given $\theta$ follow a [[Multinomial distribution]], then

$$
f(\theta\mid n)\propto\prod_k\theta_k^{n_k}\prod_k\theta_k^{\alpha_k-1}=\prod_k\theta_k^{\alpha_k+n_k-1},
$$

so $\theta\mid n\sim\text{Dir}(\alpha+n)$. Each $\alpha_k$ acts as a pseudo-count. With $N=\sum_k n_k$, the posterior mean is $\dfrac{\alpha_k+n_k}{\alpha_0+N}$. Taking every $\alpha_k=1$ gives Laplace smoothing. See [[Conjugate prior]].

### Construction from gammas
If $G_k\sim\text{Gamma}(\alpha_k,1)$ are independent, then $(G_1,\dots,G_K)/\sum_jG_j\sim\text{Dir}(\alpha)$. This is the standard way to simulate it. It also shows **aggregation**: merging categories adds their parameters, so the marginal of $\theta_k$ is $\text{Beta}(\alpha_k,\alpha_0-\alpha_k)$.

## Examples
A die-like machine has three outcomes, prior $\text{Dir}(1,1,1)$ (uniform on the simplex), and observed counts $(5,3,0)$. The posterior is $\text{Dir}(6,4,1)$ with mean $(6/11,\,4/11,\,1/11)$. The outcome never seen keeps positive probability, whereas maximum likelihood would assign it $0$.

## See also
[[Beta distribution]], [[Gamma distribution]], [[Multinomial distribution]], [[Conjugate prior]], [[Joint distribution]], [[Bayesian Network]]
