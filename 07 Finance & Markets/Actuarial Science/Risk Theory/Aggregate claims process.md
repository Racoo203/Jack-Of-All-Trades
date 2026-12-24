---
title: "Aggregate claims process"
domain: "Finance & Markets"
course: "Actuarial Science"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 6 (Ruin Theory)"
unit: "Risk Theory"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 6 slides (Ruin theory); problem sheet 7"
tags: [mathematics-of-portfolios, ruin-theory, actuarial]
---
## Definition
$N(t)$ is the number of claims up to $t$ and $X_i$ the amount of the $i$-th. The **aggregate claims process** is
$$
S(t)=\sum_{i=1}^{N(t)}X_i,\qquad S(t)=0\text{ if }N(t)=0 .
$$
The $X_i$ are positive, i.i.d. and independent of $N$. If $N$ is a [[Poisson Process]] of rate $\lambda$, $S$ is a **compound Poisson process**.

With premiums at rate $c$ and initial capital $u$, the [[Surplus Process]] is $U(t)=u+ct-S(t)$.

## Properties
### Moments
With $m_k=E[X^k]$,
$$
E[S(t)]=\lambda t\,m_1,\qquad\operatorname{Var}(S(t))=\lambda t\,m_2 .
$$
*Proof.* Conditioning on $N=N(t)$: $E[S]=E[N]m_1$. And $\operatorname{Var}(S)=E[N]\operatorname{Var}(X)+\operatorname{Var}(N)m_1^2=\lambda t(m_2-m_1^2)+\lambda tm_1^2$. $\blacksquare$

The variance uses the *second moment* of $X$, and not its variance.

### Moment generating function
$$
M_{S(t)}(r)=e^{\lambda t(M_X(r)-1)}.
$$
*Proof.* $E[e^{rS}\mid N]=M_X(r)^N$, and for a Poisson $E[z^N]=e^{\lambda t(z-1)}$. $\blacksquare$

> [!warning] Course deck
> A table gives the mean and the function without $t$, as $\lambda m_1$. That is the value for $t=1$.

### Independent increments and sums
It has stationary and independent increments. The sum of two independent compound Poisson processes is another, of rate $\lambda_1+\lambda_2$ and with amounts of the mixture $\frac{\lambda_1F_1+\lambda_2F_2}{\lambda_1+\lambda_2}$.

### Normal approximation
For large $\lambda t$, $S(t)\approx N(\lambda tm_1,\lambda tm_2)$. It is asymmetric to the right for finite $t$ (third central moment $\lambda tm_3>0$), so in the tail the approximation underestimates.

### Premium with loading
$c=(1+\theta)\lambda m_1$, with $\theta>0$ the **safety loading**. If $\theta\le0$, ruin is certain ([[Probability of ruin]]).

## Examples
**From the course.** $\lambda=30$ a year, amounts exponential of rate 0.02 (mean 50, $m_2=2\cdot50^2=5000$), $u=1000$, $c=1200$. At $t=2$: $E[S]=3000$, $\operatorname{Var}(S)=300{,}000$, and
$$
P(U(2)<0)=P(S(2)>3400)\approx1-\Phi\Big(\frac{400}{547.7}\Big)=0.23 .
$$
The solution of the sheet prints a variance of 3,000,000, but its result corresponds to 300,000. This is the probability of being insolvent **at** $t=2$, less than that of having been so at some time before.

## See also
[[Collective Risk Model]], [[Poisson Process]], [[Surplus Process]], [[Probability of ruin]], [[Ruin Theory]], [[Reinsurance]]
