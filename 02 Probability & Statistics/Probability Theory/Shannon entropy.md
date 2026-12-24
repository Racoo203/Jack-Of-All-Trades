---
title: Shannon entropy
domain: Probability & Statistics
course: Probability Theory
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [probability, information-theory]
---
## Definition
For a discrete [[Random Variable]] $X$ with probabilities $p_1,\dots,p_n$, the **Shannon entropy** is

$$
H(X)=-\sum_{i=1}^np_i\log p_i=E\big[-\log p(X)\big],\qquad0\log0=0 .
$$

Base 2 gives bits; natural logs give nats. The term $-\log p_i$ is the **surprise** of outcome $i$: rare outcomes are more surprising, and the surprises of independent outcomes add. Entropy is the average surprise.

## Properties
### Bounds
$0\le H(X)\le\log n$. $H=0$ iff one outcome is certain. $H=\log n$ iff $X$ is uniform.

*Proof.* Each term $-p_i\log p_i\ge0$ and vanishes only if $p_i\in\{0,1\}$. For the upper bound, let $U$ be uniform on the $n$ outcomes: $0\le D_{KL}(P\Vert U)=\sum p_i\log(np_i)=\log n-H(X)$, by Gibbs' inequality. $\blacksquare$ See [[KL-divergence]].

### Chain rule
With $H(Y\mid X)=\sum_xp(x)H(Y\mid X=x)$,

$$
H(X,Y)=H(X)+H(Y\mid X),
$$

from $\log p(x,y)=\log p(x)+\log p(y\mid x)$ and taking expectations.

### Mutual information
$I(X;Y)=H(Y)-H(Y\mid X)=D_{KL}\big(p_{XY}\Vert p_Xp_Y\big)\ge0$. So conditioning cannot increase entropy *on average*, and $H(X,Y)\le H(X)+H(Y)$ with equality iff $X$ and $Y$ are independent. In a [[Decision Tree]], the information gain of a split is this quantity.

### Coding meaning
Any uniquely decodable binary code has expected length $L\ge H_2(X)$, and some prefix code achieves $L<H_2(X)+1$ (Shannon's source coding theorem). The entropy is therefore the limit of lossless compression.

### Continuous variables
The **differential entropy** $h(X)=-\int f\ln f$ behaves differently: it can be negative and it changes with units, $h(aX)=h(X)+\ln\lvert a\rvert$. For $N(\mu,\sigma^2)$ it is $\tfrac12\ln(2\pi e\sigma^2)$, the maximum among all densities with variance $\sigma^2$.

## Examples
$P=(\tfrac12,\tfrac14,\tfrac18,\tfrac18)$: $H=\tfrac12(1)+\tfrac14(2)+\tfrac18(3)+\tfrac18(3)=1.75$ bits, against $2$ bits for the uniform. The code $0,\,10,\,110,\,111$ has exactly this average length.

A coin with $P(\text{heads})=0.9$: $H=0.469$ bits. It is far more predictable than a fair coin ($1$ bit).

## See also
[[KL-divergence]], [[Cross-Entropy Loss]], [[Decision Tree]], [[Information Criteria (AIC and BIC)]], [[Soft-Q-learning]], [[Clustering Evaluation Metrics]], [[Normal distribution]]
