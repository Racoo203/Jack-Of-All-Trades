---
title: "Risk Aversion"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk)"
tags: [mathematics-of-portfolios, utility-theory]
---
## Definition
A **fair gamble** leaves expected wealth unchanged: $W+\varepsilon$ with $E[\varepsilon]=0$. For an investor with [[Utility function]] $U$:

| Attitude | Fair gamble | Condition | $U$ |
|---|---|---|---|
| **Risk averse** | rejects it | $U(W)>E[U(W+\varepsilon)]$ | strictly concave, $U''<0$ |
| **Risk neutral** | is indifferent | $U(W)=E[U(W+\varepsilon)]$ | linear, $U''=0$ |
| **Risk seeking** | accepts it | $U(W)<E[U(W+\varepsilon)]$ | strictly convex, $U''>0$ |

How *much* aversion there is depends on wealth, and is measured in two ways.

Absolute Risk Aversion, $A(W)=-\frac{U''(W)}{U'(W)}$ ([[Absolute Risk Aversion]]): how the **amount** invested in risky assets changes when wealth grows.
- IARA: increasing, $A'(W)>0$. The amount falls.
- CARA: constant, $A'(W)=0$. The amount stays the same.
- DARA: decreasing, $A'(W)<0$. The amount rises.

Relative Risk Aversion, $R(W)=W\,A(W)$ ([[Relative Risk Aversion]]): how the **proportion** invested changes.
- IRRA: increasing, $R'(W)>0$. The proportion falls.
- CRRA: constant, $R'(W)=0$. The proportion stays the same.
- DRRA: decreasing, $R'(W)<0$. The proportion rises.

## Properties
### Risk aversion is concavity
*Proof.* If $U$ is strictly concave, Jensen's inequality gives $E[U(W+\varepsilon)]<U(E[W+\varepsilon])=U(W)$ for every fair gamble that is not zero. Conversely, a gamble with values $x$ and $y$ and probabilities $p$ and $1-p$ is fair around $W=px+(1-p)y$, and rejecting it says
$$
U(px+(1-p)y)>p\,U(x)+(1-p)\,U(y).
$$
If this holds for every $x\ne y$ and $p\in(0,1)$, it is the definition of a strictly concave function ([[Convex Function]]). $\blacksquare$

For twice differentiable $U$, $U''<0$ is sufficient for strict concavity.

### Certainty equivalent and risk premium
The **certainty equivalent** $CE$ is the sure amount that is worth the same as the gamble: $U(CE)=E[U(W+\varepsilon)]$. The **risk premium** $\pi=E[W+\varepsilon]-CE$ is what the investor would give up to avoid the risk. With $U$ increasing, risk averse means $\pi>0$.

### Decreasing absolute, whatever the relative
$R'=A+WA'$. With constant relative aversion, $A'=-A/W<0$: CRRA implies DARA. The usual empirical assumption is DARA, with relative aversion more or less constant.

### Risk averse does not mean avoiding all risk
<!-- ADDED: canonical, not in source notes -->
With $W=W_0(1+R_F)+a(R-R_F)$, the derivative of $E[U(W)]$ at $a=0$ is $U'(W_0(1+R_F))\,E[R-R_F]$. It is positive if the risky asset has a positive expected excess return. So any risk-averse investor puts *something* in it. Aversion determines how much.

## Examples
**The three attitudes.** A coin pays 2 or 0, and costs 1.
- $U=\sqrt W$: $E[U]=0.707<U(1)=1$, rejects. $CE=0.5$, premium $0.5$.
- $U=W$: $1=1$, indifferent.
- $U=W^2$: $2>1$, accepts. $CE=1.414$.

## See also
[[Absolute Risk Aversion]], [[Relative Risk Aversion]], [[Utility function]], [[Expected utility]], [[Second-order stochastic dominance]], [[Prospect Theory]], [[Convex Function]], [[Optimal Portfolio Choice under Expected Utility]]
