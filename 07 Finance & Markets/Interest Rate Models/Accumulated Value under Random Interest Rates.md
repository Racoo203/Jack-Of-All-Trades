---
title: "Accumulated Value under Random Interest Rates"
domain: "Finance & Markets"
course: "Interest Rate Models"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Postgraduate lecture, week 4 (Stochastic Interest Rate Models)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 week 4 PG slides (Stochastic interest rate models)"
tags: [mathematics-of-portfolios, interest-rate-models, actuarial]
---
## Definition
Let $i_t$ be the effective interest rate of year $t$, random. The accumulated value after $n$ years of 1 invested now, and that of an annuity-due of 1 a year, are
$$
S_n=\prod_{t=1}^n(1+i_t),\qquad A_n=(1+i_n)(1+A_{n-1}),\ A_0=0 .
$$
Two models:
- **Fixed rate**: one rate $i$ is drawn and kept all the years.
- **Varying rates**: the $i_t$ are independent, one per year.

## Properties
### Moments with independent rates
With $j=E[i_t]$ and $s^2=\operatorname{Var}(i_t)$,
$$
E[S_n]=(1+j)^n,\qquad\operatorname{Var}(S_n)=\big((1+j)^2+s^2\big)^n-(1+j)^{2n}.
$$
*Proof.* By independence, the expectation of the product is the product of the expectations, and $E[(1+i_t)^2]=(1+j)^2+s^2$. $\blacksquare$

### Annuities
With $m_1=1+j$ and $m_2=(1+j)^2+s^2$,
$$
E[A_n]=m_1(1+E[A_{n-1}]),\qquad E[A_n^2]=m_2\big(1+2E[A_{n-1}]+E[A_{n-1}^2]\big),
$$
since $i_n$ is independent of $A_{n-1}$. The first gives $\ddot s_{\overline n\rvert}$ at rate $j$.

### With a fixed random rate the mean is greater
$E[(1+i)^n]\ge(1+j)^n$ for $n\geq1$, by Jensen's inequality, since $x^n$ is convex. The variance is also much greater: a bad rate is not offset by others.

### Lognormal model
If $\ln(1+i_t)\sim N(\mu,\sigma^2)$ independent, $\ln S_n\sim N(n\mu,n\sigma^2)$ and $S_n$ is [[Lognormal distribution|lognormal]]. From $j$ and $s$,
$$
\sigma^2=\ln\Big(1+\frac{s^2}{(1+j)^2}\Big),\qquad\mu=\ln(1+j)-\tfrac12\sigma^2,
$$
and the probability of not reaching an amount is
$$
P(S_n\le x)=\Phi\Big(\frac{\ln x-n\mu}{\sigma\sqrt n}\Big).
$$

### Limits of the model
Real rates depend on the previous ones. The [[Interest rate models]] with mean reversion describe that dependence, but the simple formulas of here are lost.

## Examples
**The two models** (course). Rate 2, 4 or 6 % with probability ⅓ each, £1000 for 10 years.
- Fixed: $\frac{1000}3(1.02^{10}+1.04^{10}+1.06^{10})=1496.70$.
- Independent: $1000(1.04)^{10}=1480.24$, with deviation 73.5.

**Lognormal** (course). $j=5\%$, $s=10\%$, £2000 for 10 years. $\sigma^2=\ln\big(1+\frac{0.01}{1.1025}\big)=0.00903$, $\sigma=0.0950$ and $\mu=0.04428$. $E=2000(1.05)^{10}=3257.79$, and the probability of ending with less than 90 % of that is
$$
\Phi\Big(\frac{\ln(2932.01/2000)-0.4428}{0.0950\sqrt{10}}\Big)=\Phi(-0.200)=0.42 .
$$

> [!warning] Course deck
> The slide prints $\sigma^2=0.0952$. That is about the value of $\sigma$; its final result is correct.

## See also
[[Interest rate models]], [[Lognormal distribution]], [[Central Limit Theorem (CLT)]], [[Portfolio expected return]], [[Expected Value]]
