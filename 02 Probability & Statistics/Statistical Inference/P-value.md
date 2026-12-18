---
title: "P-value"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Módulo 1 - Prolegómenos y correlación"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 slides 1-4 Pruebas de hipótesis; Devore §8.4"
tags: [statistical-analysis, hypothesis-testing, foundations]
---
## Definition
In a test of $H_0$ with test statistic $T$ whose distribution under $H_0$ is known, the **p-value** of an observed value $t^*$ is the probability, computed assuming $H_0$ is true, of obtaining a value of the statistic **at least as extreme as** $t^*$ in the direction(s) of $H_1$:

$$
p=\begin{cases}P_{H_0}(T\le t^*) & H_1 \text{ left-tailed } (\theta<\theta_0),\\ P_{H_0}(T\ge t^*) & H_1 \text{ right-tailed } (\theta>\theta_0),\\ 2\,P_{H_0}(T\ge \lvert t^*\rvert) & H_1 \text{ two-sided } (\theta\ne\theta_0),\ T \text{ symmetric about } 0.\end{cases}
$$

**Decision rule:** reject $H_0$ at significance level $\alpha$ if and only if $p<\alpha$. A result with $p<\alpha$ is called **statistically significant**.

## Properties
### Equivalence with the critical-value rule
The classical rule rejects when $t^*$ falls in the rejection region, i.e. beyond the critical value $t_0$ that cuts off area $\alpha$ (or $\alpha/2$ per tail). For a right-tailed test, $t^*>t_0 \iff P_{H_0}(T\ge t^*)<P_{H_0}(T\ge t_0)=\alpha \iff p<\alpha$, because the tail probability is decreasing in its argument. The other cases are identical. So the two rules always agree; the p-value additionally says *how far* inside or outside the region the result is.

### Under $H_0$ the p-value is Uniform(0,1)
For a continuous statistic, $P_{H_0}(p\le\alpha)=\alpha$ for every $\alpha$. This is precisely why "reject when $p<\alpha$" has Type I error probability $\alpha$ (see [[Classical Hypothesis Testing#Type I and Type II error]]).

*Proof (right-tailed).* With $G(t)=P_{H_0}(T\ge t)$ continuous and decreasing, $p=G(T)$ and $P(G(T)\le\alpha)=P(T\ge G^{-1}(\alpha))=G(G^{-1}(\alpha))=\alpha$. $\square$

### What it is not
- Not the probability that $H_0$ is true; it is computed assuming $H_0$ is true.
- Not a measure of effect size: with $n$ in the tens of thousands, trivially small differences give $p\approx0$ (see the proportion example in [[Z-Test for Proportions]]).
- A large p-value is **not evidence for $H_0$**. "Fail to reject" means the data are compatible with $H_0$, not that $H_0$ has been shown. This matters for assumption checks: a non-significant Shapiro–Wilk test does not prove the residuals are Normal (see [[Residual Analysis]]).

### The four-step procedure (MA1031)
1. **Hypotheses**: $H_0$ (the claim presumed true, "the accused is innocent") and $H_1$ (what the investigator wants to show; it fixes the tails).
2. **Decision rule**, built assuming $H_0$ in the sampling distribution of the statistic: significance level $\alpha$ (usually 0.10, 0.05 or 0.01), critical value(s), rejection region.
3. **Analysis of the result**: compute the statistic $t^*$ (or $z^*$) and its p-value.
4. **Decision and conclusion**: "$H_0$ is rejected at significance level $\alpha$", or "the evidence was not significant to reject $H_0$ at level $\alpha$", followed by the interpretation in context.

## Examples
Mean lamp life, $H_0:\mu=70000$ h vs $H_1:\mu<70000$ (left-tailed): if the standardized sample mean is $z^*=-1.9$ then $p=\Phi(-1.9)=0.029$, significant at $\alpha=0.05$ but not at $\alpha=0.01$. For $H_1:\mu\ne70000$ the same $z^*$ gives $p=0.057$, not significant at 0.05: the two-sided test pays for looking in both directions.

## See also
[[Classical Hypothesis Testing]], [[Confidence Interval]], [[One-Sample t-Test]], [[Bayesian hypothesis testing]], [[Likelihood Ratio Test]]
