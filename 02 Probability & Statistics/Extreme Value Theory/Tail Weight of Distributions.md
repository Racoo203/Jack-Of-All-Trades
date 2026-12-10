---
title: "Tail Weight of Distributions"
domain: "Probability & Statistics"
course: "Extreme Value Theory"
course_code: "MA216"
course_name: "Survival Analysis"
course_unit: "Chapter 9 - Extreme Value Theory"
level: MSc
status: drafted
confidence: 0
tags: [survival-analysis, extreme-value-theory, tail-risk]
---
## Definition
**Tail weight** describes how slowly a density decays as $x\to\infty$, which decides how likely extreme values are and which [[Maximum Domain of Attraction|domain of attraction]] the distribution belongs to. Two standard ways to compare tails are the existence of moments and limiting density ratios.

## Properties
### Existence of moments
A distribution's tail is "light" if all its moments $E[X^k]=\int_0^\infty x^k f(x)\,dx$ are finite; a distribution with some moments infinite has a heavier tail.

**Gamma$(\alpha,\lambda)$: all moments finite.** With $f(x)=\frac{\lambda^\alpha}{\Gamma(\alpha)}x^{\alpha-1}e^{-\lambda x}$:
$$
E(X^k) = \int_0^\infty x^k\frac{\lambda^\alpha}{\Gamma(\alpha)}x^{\alpha-1}e^{-\lambda x}dx = \frac{\Gamma(k+\alpha)}{\Gamma(\alpha)\lambda^k}\int_0^\infty \frac{\lambda^{k+\alpha}}{\Gamma(k+\alpha)}x^{k+\alpha-1}e^{-\lambda x}dx = \frac{\Gamma(k+\alpha)}{\Gamma(\alpha)\lambda^k}
$$
recognising the integrand (after rescaling) as a $\Gamma(k+\alpha,\lambda)$ density integrating to 1. Finite for every $k=1,2,3,\dots$ — a light tail.

**Pareto: only finitely many moments finite.** With $f(x;\alpha,x_m)=\alpha x_m^\alpha/x^{\alpha+1}$, $x\geq x_m$:
$$
E(X^k) = \int_{x_m}^\infty x^k\frac{\alpha x_m^\alpha}{x^{\alpha+1}}dx = \alpha x_m^\alpha\int_{x_m}^\infty x^{k-\alpha-1}dx = \alpha x_m^\alpha\left[\frac{x^{k-\alpha}}{k-\alpha}\right]_{x_m}^{\infty}
$$
which is **finite only if $k<\alpha$** — a heavy tail: e.g. $\alpha\leq 2$ means the Pareto distribution has infinite variance.

### Limiting density ratios
An alternative comparison: for two densities $f_1,f_2$, examine $\lim_{x\to\infty} f_1(x)/f_2(x)$. If the limit is $+\infty$, $f_1$ has the thicker tail; if $0$ (equivalently $f_2(x)/f_1(x)\to\infty$), $f_2$ has the thicker tail.

**Pareto($\alpha=2$) vs. Pareto($\alpha=3$), same $x_m$:**
$$
\lim_{x\to\infty}\frac{f_{\alpha=2}(x)}{f_{\alpha=3}(x)} = \lim_{x\to\infty}\frac{2x_m^2/x^3}{3x_m^3/x^4} = \lim_{x\to\infty}\frac{2x}{3x_m}=\infty
$$
confirming the smaller shape parameter ($\alpha=2$) gives the thicker tail (consistent with the moment result above: $\alpha=2$ has infinite variance, $\alpha=3$ does not).

**Gamma$(0.5,0.005)$ vs. Pareto$(4,300)$** (matched to have the same mean 100 and variance 20000):
$$
\lim_{x\to\infty}\frac{f_{\text{gamma}}(x)}{f_{\text{Pareto}}(x)} = \lim_{x\to\infty} C\cdot\frac{x^{-0.5}e^{-0.005x}}{(300+x)^5} = 0
$$
since the exponential decay dominates any polynomial growth or decay — the Gamma (Gumbel-type, light-tailed) has a strictly lighter tail than the Pareto (Fréchet-type, heavy-tailed) despite matching mean and variance, illustrating that first and second moments alone do not characterise tail weight.

### Tails of common distributions (reference table)
| Distribution | Tail behaviour as $x\to\infty$ | EVT domain |
|---|---|---|
| Pareto | $\propto x^{-\alpha-1}$ | Fréchet |
| Fréchet | $\propto x^{-\alpha-1}$ | Fréchet |
| Cauchy | $\propto x^{-2}$ | Fréchet |
| Log-normal | $\propto x^{-3}$ (super-exponential decay, but polynomial-*like* comparison) | Gumbel |
| Exponential | $\propto e^{-\lambda x}$ | Gumbel |
| Chi-squared | $\propto e^{-x/2}$ | Gumbel |
| Gumbel | $\propto e^{-x}$ | Gumbel |
| Normal | $\propto e^{-x^2}$ | Gumbel |
| Gamma | $\propto e^{-x/\beta}$ | Gumbel |
| Weibull (as a lifetime model) | $\propto e^{-(x/\beta)^\alpha}$ | Weibull-type (bounded case aside) |

## Examples
**Ratio-limit exam questions.** Typical question: compute $\lim_{x\to\infty} f_1(x)/f_2(x)$ for two named densities (e.g. $t_3$ vs. Normal: the $t_3$ density decays polynomially ($\sim x^{-5}$) against the Normal's $e^{-x^2/2}$, so the ratio $\to\infty$, confirming $t_3$ has the heavier tail; or Gamma($k{=}2,\lambda{=}1$) vs. Exponential($\lambda{=}1$): ratio $=xe^{-x}/e^{-x}=x\to\infty$, so the Gamma has the heavier tail here).

## See also
[[Maximum Domain of Attraction]], [[Extreme Value Theory]], [[Gamma distribution]], [[Pareto distribution]], [[Normal distribution]], [[Student's t distribution]]
