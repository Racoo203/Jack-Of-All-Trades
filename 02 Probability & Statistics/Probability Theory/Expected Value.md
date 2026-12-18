---
title: "Expected Value"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 1 - Prolegómenos y correlación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 1-1 La Esperanza Matemática; Devore, Probabilidad y Estadística para Ingeniería y Ciencias, §3.3, §4.2"
tags: [statistical-analysis, probability, moments]
---
## Definition
Let $X$ be a [[Random Variable]]. Its **expected value** (mathematical expectation, mean) is

$$
E[X]=\mu_X=\begin{cases}\displaystyle\sum_{x\in D} x\,p(x) & X \text{ discrete with PMF } p \text{ on support } D,\\[2ex] \displaystyle\int_{-\infty}^{\infty} x\,f(x)\,dx & X \text{ continuous with density } f,\end{cases}
$$

provided the sum or integral converges absolutely ($E\lvert X\rvert<\infty$). For a function $h$, the **law of the unconscious statistician** gives

$$
E[h(X)]=\sum_{x\in D} h(x)\,p(x)\qquad\text{or}\qquad E[h(X)]=\int_{-\infty}^{\infty} h(x)\,f(x)\,dx ,
$$

so the distribution of $h(X)$ never has to be found first: each value $h(x)$ simply inherits the probability of $x$.

## Properties
### From the average to the expectation
For data $x_1,\dots,x_n$ taking distinct values $x_1,\dots,x_k$ with frequencies $f_j$, the arithmetic mean regroups as a weighted mean:

$$
\bar x=\frac1n\sum_{i=1}^n x_i=\sum_{j=1}^k x_j\,\frac{f_j}{n}=\sum_{j=1}^k x_j\,fr_j ,
$$

where $fr_j=f_j/n$ is the relative frequency. Replacing relative frequencies by probabilities (the population version, or the long-run limit of $fr_j$ by the law of large numbers) turns $\bar x$ into $E[X]=\sum x\,p(x)$. The mean is the **balance point** of the distribution: $\sum_x (x-\mu)p(x)=0$.

### Linearity
For constants $a,b$ and random variables $X,Y$ (no independence needed):

$$
E[aX+b]=aE[X]+b,\qquad E[X+Y]=E[X]+E[Y].
$$

*Proof (discrete).* $E[aX+b]=\sum (ax+b)p(x)=a\sum x\,p(x)+b\sum p(x)=aE[X]+b$. For the sum, with joint PMF $p(x,y)$: $E[X+Y]=\sum_{x,y}(x+y)p(x,y)=\sum_x x\sum_y p(x,y)+\sum_y y\sum_x p(x,y)=\sum_x x\,p_X(x)+\sum_y y\,p_Y(y)$. The continuous case replaces sums by integrals. $\square$

In general $E[h(X)]\ne h(E[X])$; in the example below $E[20X^2]=103.6$ while $20(E[X])^2=84.87$.

### Variance as an expectation
The variance is the expected squared deviation from the mean:

$$
\operatorname{Var}(X)=\sigma_X^2=E\big[(X-\mu)^2\big]=E[X^2]-\mu^2 .
$$

*Proof.* Expand and use linearity: $E[X^2-2\mu X+\mu^2]=E[X^2]-2\mu E[X]+\mu^2=E[X^2]-\mu^2$. $\square$

Consequences: $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$ (shifts do not change spread), and for **independent** $X,Y$, $\operatorname{Var}(X\pm Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$, because the cross term $2\operatorname{Cov}(X,Y)$ vanishes (see [[Pearson Correlation Coefficient]]). These two facts give $\operatorname{Var}(\bar X)=\sigma^2/n$ in [[Sampling Distribution of the Sample Mean]]. The standard deviation $\sigma_X=\sqrt{\operatorname{Var}(X)}$ is in the units of $X$, hence easier to interpret.

### Expectation in the regression model
In $Y=\beta_0+\beta_1x+\varepsilon$ the line is the conditional mean, $E[Y\mid x]=\beta_0+\beta_1x$, exactly because the errors are assumed to satisfy $E[\varepsilon]=0$; their constant spread is $\operatorname{Var}(\varepsilon)=\sigma^2$. See [[Simple Linear Regression and Least Squares]].

## Examples
**A discrete distribution.** Let

| $x$ | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P(X=x)$ | 0.08 | 0.15 | 0.45 | 0.27 | 0.05 |

Then $E[X]=0(0.08)+1(0.15)+2(0.45)+3(0.27)+4(0.05)=2.06$. For $Y=20X^2$, each $y=20x^2\in\{0,20,80,180,320\}$ keeps the probability of its $x$: $E[Y]=0+3+36+48.6+16=103.6$. Also $E[X^2]=5.18$, so $\operatorname{Var}(X)=5.18-2.06^2=0.9364$.

**Fines and surcharges.** The number of yearly traffic fines $X$ has $P(X=0,\dots,6)=(0.2,0.25,0.2,0.15,0.1,0.05,0.05)$. Then $E[X]=2.05$ fines; a surcharge of $100X^2$ pesos has expected value $100\,E[X^2]=100(7.05)=705$ per driver, about 705 million for a million drivers.

**Pricing a policy.** Accident damages are $0, 1000, 5000, 10000$ dollars with probabilities $0.8,0.1,0.08,0.02$. With a 500-dollar deductible the insurer pays $h(x)=\max(x-500,0)$, so $E[h(X)]=0.1(500)+0.08(4500)+0.02(9500)=600$. For an expected profit of 100 the premium must be 700.

## See also
[[Random Variable]], [[Variance and semi-variance]], [[Normal distribution]], [[Sampling Distribution of the Sample Mean]], [[Moment generating function]], [[Law of Total Probability]]
