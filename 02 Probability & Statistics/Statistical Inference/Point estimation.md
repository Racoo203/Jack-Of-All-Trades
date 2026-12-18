---
title: "Point estimation"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA318"
course_name: "Bayesian Statistics"
course_unit: "Chapter 2 - Classical Methods of Statistics"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA318 Ch. 2 slides (Classical Methods of Statistics); MA1001B slides 2.1 Teoría de la estimación puntual"
tags: [bayesian-statistics, classical-statistics, foundations]
---
## Definition
In the frequentist perspective, $\theta$ is not random: a distinct distribution $f(x;\theta^*)$, with unknown true value $\theta^*$, generates the observed data. A **point estimate** $\hat\theta \in \Theta$ is a single value, computed as a function of the data, used as the "best guess" of $\theta^*$. The most common way to construct one is the [[Maximum Likelihood Estimate]].

## Properties
### Bias
The bias of an estimator $\hat\theta$ of $\theta$ is
$$
\text{Bias}(\hat\theta,\theta) = E[\hat\theta|\theta] - \theta
$$
$\hat\theta$ is **unbiased** if $\text{Bias}(\hat\theta,\theta)=0$ for all $\theta$.

### Worked example: a biased MLE (Uniform$(0,\theta)$)
Let $X_1,\dots,X_n$ be i.i.d. $\text{Uniform}(0,\theta)$. The [[Maximum Likelihood Estimate]] is $\hat\theta = \max\{X_i\}$ (the likelihood $L(\theta)=\theta^{-n}$ is decreasing in $\theta$, so it is maximized by taking $\theta$ as small as possible subject to $\theta \ge \max\{x_i\}$). The cdf of $\max\{X_i\}$ is $P[\max\{X_i\}\le x] = (x/\theta)^n$, so its density is $n x^{n-1}/\theta^n$, giving
$$
E[\max\{X_i\}] = \int_0^\theta x \cdot n\frac{x^{n-1}}{\theta^n}\,dx = \frac{n\theta}{n+1}
$$
so $\hat\theta$ is **biased** (downward), with bias $-\theta/(n+1)$, though it is asymptotically unbiased as $n\to\infty$.

### Worked example: constructing an unbiased estimator (marathon runner problem)
Given a single observation $T$, the runner's number, uniform on $\{1,\dots,N\}$, the MLE of $N$ is $\hat N = T$. Its expectation is $E[T|N] = \frac{N+1}{2}$, so $\text{Bias}(\hat N,N) = -\frac{N-1}{2}$. Since $E[2T-1|N]=N$, $\tilde N = 2T-1$ is unbiased. This illustrates that the MLE need not be unbiased, and that unbiased estimators are not unique or automatically "best" (an estimator can be unbiased and still take absurd or out-of-range values).

<!-- ADDED: MA1001B (Statistical Modeling for Decision Making) material, slides 2.1 Teoría de la estimación puntual -->
### Unbiasedness of the sample mean and sample variance
For a random sample with mean $\mu$ and variance $\sigma^2$: $E[\bar X]=\mu$ by linearity of [[Expected Value]]. For $S^2=\frac{1}{n-1}\sum(X_i-\bar X)^2$, expand $\sum(X_i-\bar X)^2=\sum X_i^2-n\bar X^2$ and use $E[X_i^2]=\sigma^2+\mu^2$, $E[\bar X^2]=\sigma^2/n+\mu^2$:
$$
E\Big[\sum(X_i-\bar X)^2\Big]=n(\sigma^2+\mu^2)-n\Big(\frac{\sigma^2}{n}+\mu^2\Big)=(n-1)\sigma^2 ,
$$
so $E[S^2]=\sigma^2$. Dividing by $n$ instead gives a downward bias of $-\sigma^2/n$; the $n-1$ compensates for measuring deviations from $\bar X$ rather than from $\mu$. ($S$ itself is still slightly biased for $\sigma$, since $E[S]<\sqrt{E[S^2]}$ by Jensen's inequality.)

### Efficiency and mean squared error
Among unbiased estimators, the one with the smallest variance is the most **efficient** (minimum-variance unbiased). To compare estimators that may be biased, use the **mean squared error**
$$
\text{MSE}(\hat\theta)=E\big[(\hat\theta-\theta)^2\big]=\operatorname{Var}(\hat\theta)+\text{Bias}(\hat\theta,\theta)^2 ,
$$
obtained by adding and subtracting $E[\hat\theta]$ inside the square (the cross term has expectation 0). A small bias can be worth a large drop in variance. The Cramér–Rao bound $\operatorname{Var}(\hat\theta)\ge 1/(n\,I(\theta))$ ([[Fisher Information]]) is the best any unbiased estimator can do.

### Consistency
$\hat\theta_n$ is **consistent** if $\hat\theta_n\to\theta$ in probability as $n\to\infty$. A sufficient condition is $\text{MSE}(\hat\theta_n)\to0$ (Chebyshev's inequality, see [[Chebyshev's Theorem]]): e.g. $\bar X$ has MSE $\sigma^2/n\to0$. The biased MLE $\max X_i$ above is consistent because its bias and variance both vanish.

### Worked comparison (MA1001B)
Twenty dielectric breakdown voltages of epoxy-resin pieces look Normal, so the mean, median, midrange and trimmed mean all estimate the same $\mu$: $\bar x=27.793$, $\tilde x=27.960$, midrange $27.670$, 10% trimmed mean $27.838$. All are unbiased under symmetry; for Normal data $\bar x$ has the smallest variance, while the trimmed mean and median are safer when outliers or heavy tails are possible.

## See also
[[Maximum Likelihood Estimate]], [[Likelihood function]], [[Bayes estimate]], [[Sampling Distribution of the Sample Mean]], [[Sample Size Determination]]
