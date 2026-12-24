---
title: "Optimal Portfolio Choice under Expected Utility"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 2 - Portfolio Choice and State Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 2 slides, exercises and past tests; Pennacchi, Theory of Asset Pricing, ch. 1.3"
tags: [asset-pricing, utility-theory, portfolio-theory]
---
## Definition
An investor with wealth $W_0$ and a concave [[Utility function]] $U$ splits it between a [[Risk-free asset]] with return $r_F$ and a risky one with return $\tilde r$. With $x$ the **amount** in the risky asset,
$$
\max_x\ E[U(\tilde W_1)],\qquad\tilde W_1=W_0(1+r_F)+x(\tilde r-r_F).
$$
The first-order condition is
$$
E\big[U'(\tilde W_1)(\tilde r-r_F)\big]=0 .
$$
With $x$ as a **proportion**, $\tilde W_1=W_0\big[(1+r_F)+x(\tilde r-r_F)\big]$ and the condition is the same.

## Properties
### It is a maximum
The second derivative is $E[U''(\tilde W_1)(\tilde r-r_F)^2]<0$ if $U''<0$. For a risk seeker it is a minimum.

### Reading the condition
The last pound invested in the risky asset adds, on average and weighted by marginal utility, the same as in the risk-free one. As $U'$ is large when wealth is low, losses weigh more than gains.

### No premium, no risk
If $E[\tilde r]=r_F$, the optimum is $x=0$. *Proof.* The condition becomes $\operatorname{Cov}\big(U'(\tilde W_1),\tilde r\big)=0$. $U'$ is decreasing, so for $x>0$ the covariance is negative and for $x<0$ positive. Only $x=0$ remains. $\blacksquare$

In the same way, $E[\tilde r]>r_F$ implies $x>0$: every risk-averse investor puts something in an asset with a positive premium ([[Risk Aversion]]).

### CARA: a fixed amount
If $U''=-\rho U'$, $\frac{dx}{dW_0}=0$ for the amount $x$. *Proof.* Let $Y(x,W_0)=E[U'(\tilde W_1)(\tilde r-r_F)]=0$. By the implicit function theorem $\frac{dx}{dW_0}=-\frac{\partial Y/\partial W_0}{\partial Y/\partial x}$. The denominator is negative, and
$$
\frac{\partial Y}{\partial W_0}=(1+r_F)E[U''(\tilde W_1)(\tilde r-r_F)]=-\rho(1+r_F)\,Y=0.\qquad\blacksquare
$$

### CRRA: a fixed proportion
If $WU''=-\rho U'$, the proportion $x$ does not depend on $W_0$. *Proof.* With $Y=E[U'(\tilde W_1)(\tilde r-r_F)]$ and $\frac{\partial\tilde W_1}{\partial W_0}=\frac{\tilde W_1}{W_0}$,
$$
\frac{\partial Y}{\partial W_0}=\frac1{W_0}E[U''(\tilde W_1)\tilde W_1(\tilde r-r_F)]=-\frac\rho{W_0}Y=0.\qquad\blacksquare
$$

The general case, with $A$ increasing or decreasing, is in [[Absolute Risk Aversion]].

### Log utility with two results
If the excess returns are $a>0$ with probability $p$ and $-b<0$ with $1-p$, solving $\frac{pa}{1+r_F+xa}=\frac{(1-p)b}{1+r_F-xb}$ gives
$$
x=(1+r_F)\,\frac{pa-(1-p)b}{ab}.
$$
The numerator is the expected excess return. With $r_F=0$ it is the Kelly fraction ([[Kelly Criterion & Risk Parity]]).

$\ln(3W)$ or $8\ln(3W)-10$ give the same $x$: they are positive affine transformations of $\ln W$.

## Examples
**Log utility** (course). $r_F=5\%$; the asset returns 14 % or $-3\%$ with probability ½. $a=0.09$, $b=0.08$ and $x=1.05\cdot\frac{0.005}{0.0072}=0.729$. With wealth 1 one invests 0.73, and with 100, 73: the same proportion.

**It may exceed 1** (course). $r_F=2\%$; 15 % with probability 0.7 and $-3\%$ with 0.3. $x=11.9$: one borrows almost 11 times one's wealth. It is a warning about the model: with an assumed worst case of only $-3\%$, leverage looks harmless.

**Exponential utility** (course). $U=-e^{-cW}$, $r_F=5\%$; the asset returns 0 with probability $p$ and 20 % with $1-p$. The condition gives
$$
x=\frac5c\ln\frac{3(1-p)}p ,
$$
an amount without $W_0$. With $c=2$ and $p=0.4$, $x=3.76$. If $p=0.75$ the premium is zero and so is $x$.

## See also
[[Expected utility]], [[Risk Aversion]], [[Absolute Risk Aversion]], [[Relative Risk Aversion]], [[Consumption and Portfolio Choice]], [[Optimal risky portfolio]], [[Kelly Criterion & Risk Parity]]
