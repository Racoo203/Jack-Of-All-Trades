---
title: "Maximum Domain of Attraction"
domain: "Probability & Statistics"
course: "Extreme Value Theory"
course_code: "MA216"
course_name: "Survival Analysis"
course_unit: "Chapter 9 - Extreme Value Theory"
level: MSc
status: drafted
confidence: 0
tags: [survival-analysis, extreme-value-theory, gev]
---
## Definition
A distribution $F$ lies in the **maximum domain of attraction** of a limiting law $H$ if its normalised block maxima converge to $H$ (see [[Generalised Extreme Value Distribution]]). The shape parameter $\gamma$ determines which family $H$ belongs to:
- **Weibull-type** ($\gamma<0$): underlying distributions with a **finite upper limit** (e.g. Uniform, worked in [[Generalised Extreme Value Distribution]]).
- **Gumbel-type** ($\gamma=0$): **light-tailed** underlying distributions (e.g. Exponential, worked in [[Generalised Extreme Value Distribution]]; also Normal, Gamma, Log-normal).
- **Fréchet-type** ($\gamma>0$): **heavy-tailed** underlying distributions with polynomial tail decay (e.g. Pareto, Cauchy, Student-$t$).

Densities of the three limiting families (location-scale form, $\mu,\beta$):
$$
\text{Gumbel: } f(x)=\frac{1}{\beta}e^{-\frac{x-\mu}{\beta}}e^{-e^{-\frac{x-\mu}{\beta}}}, \qquad \text{Fréchet: } f(x)=\frac{\alpha}{s}\left(\frac{x-m}{s}\right)^{-(1+\alpha)}e^{-(\frac{x-m}{s})^{-\alpha}},\ x>m
$$
$$
\text{Weibull: } f(x)=\frac{k}{\lambda}\left(\frac{x}{\lambda}\right)^{k-1}e^{-(x/\lambda)^k},\ x\geq 0
$$
Note the naming clash: this "Weibull" *domain of attraction* is a distinct object from the [[Weibull distribution|Weibull distribution]] used elsewhere in the course as a lifetime model (a Weibull-distributed lifetime does not itself belong to the Weibull maximum-domain; rather it is the *limiting law of maxima* for distributions with a finite right endpoint).

## Properties
How heavy a distribution's tail is decides its domain; see [[Tail Weight of Distributions]] for the comparison tools and a reference table of common distributions.

## See also
[[Generalised Extreme Value Distribution]], [[Tail Weight of Distributions]], [[Weibull distribution]], [[Extreme Value Theory]]
