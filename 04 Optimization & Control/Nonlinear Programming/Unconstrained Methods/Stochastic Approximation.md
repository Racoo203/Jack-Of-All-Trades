---
title: "Stochastic Approximation"
domain: "Optimization & Control"
course: "Nonlinear Programming"
unit: "Unconstrained Methods"
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [non-linear-optimization, stochastic-approximation]
---
## Definition
**Stochastic approximation** finds a root $\theta^*$ of $h(\theta)=0$ when $h$ cannot be evaluated, only observed with noise. The **Robbins–Monro** recursion is

$$
\theta_{n+1}=\theta_n-a_nY_n,\qquad E[Y_n\mid\mathcal F_n]=h(\theta_n),
$$

where $\mathcal F_n$ is the history up to $\theta_n$ (a [[Filtration]]) and the step sizes satisfy

$$
a_n>0,\qquad\sum_na_n=\infty,\qquad\sum_na_n^2<\infty .
$$

The first sum lets the iterates travel any distance; the second makes the accumulated noise finite. $a_n=c/n$ satisfies both; a constant step fails the second; $1/n^2$ fails the first.

## Properties
### Mean-square convergence
**Suppose, for some $c,\sigma^2>0$, $(\theta-\theta^*)\,h(\theta)\ge c\,(\theta-\theta^*)^2$ and $E[Y_n^2\mid\mathcal F_n]\le\sigma^2\big(1+(\theta_n-\theta^*)^2\big)$. Then $E[(\theta_n-\theta^*)^2]\to0$.**

*Proof.* Let $b_n=E[(\theta_n-\theta^*)^2]$. Expanding the square and conditioning on $\mathcal F_n$,

$$
b_{n+1}\le b_n-2c\,a_nb_n+\sigma^2a_n^2(1+b_n).
$$

Since $a_n\to0$, for $n$ large $\sigma^2a_n^2\le c\,a_n$ and $c\,a_n<1$, so $b_{n+1}\le(1-c\,a_n)b_n+\sigma^2a_n^2$. Unrolling from such an $m$,

$$
b_n\le b_m\prod_{k=m}^{n-1}(1-c\,a_k)+\sigma^2\sum_{k\ge m}a_k^2 .
$$

The product is at most $e^{-c\sum_{k=m}^{n-1}a_k}\to0$ as $n\to\infty$, because $\sum a_k=\infty$. The last sum is a tail of a convergent series, so it is as small as desired for $m$ large. $\blacksquare$

Both step-size conditions are used, one in each term. Almost sure convergence also holds under these assumptions, by a supermartingale argument.

### Special cases
| Method | $h(\theta)$ |
|---|---|
| running average | $\theta-\mu$ |
| [[Stochastic Gradient Descent]] | $\nabla f(\theta)$ |
| [[Temporal-Difference Learning]] | value minus expected bootstrapped target |
| [[Q-learning]] | $Q-\mathcal TQ$, with $\mathcal T$ the Bellman operator |

In the last two the root is the fixed point of a [[Contraction Mapping]]. That replaces the monotonicity condition in the proof.

### Constant steps
With $a_n=a$ fixed, the iterates do not converge. They settle into fluctuations around $\theta^*$ with mean-square size of order $a$. This is preferred when the target itself moves. See [[Stationary & Non-stationary Environments]].

## Examples
**The sample mean.** Let $Y_n=\theta_n-X_{n}$ with $X_n$ i.i.d. of mean $\mu$, and $a_n=1/n$ for $n\ge1$. Then $\theta_{n+1}=\theta_n+\frac1n(X_n-\theta_n)$, whose solution is $\theta_{n+1}=\frac1n\sum_{i\le n}X_i$. Robbins–Monro contains the [[Law of Large Numbers]] in mean square.

With $X=4,8,6$ and any $\theta_1$: $\theta_2=4$, $\theta_3=4+\tfrac12(4)=6$, $\theta_4=6+\tfrac13(0)=6$, the running averages.

**A quantile.** To find the $q$-quantile of a continuous $X$, use $h(\theta)=F(\theta)-q$ and $Y_n=\mathbf 1_{\{X_n\le\theta_n\}}-q$. No data needs to be stored. (Here $h$ is bounded, so the global condition above fails, but the method still converges under weaker conditions.)

## See also
[[Steepest Descent]], [[Stochastic Gradient Descent]], [[Law of Large Numbers]], [[Martingale]], [[Temporal-Difference Learning]], [[Q-learning]], [[Asymptotic Convergence]], [[Linear MDPs & Linear Functional Approximation]], [[Contraction Mapping]]
