---
title: "Absolute Risk Aversion"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk); problem sheet for topic 2"
tags: [mathematics-of-portfolios, utility-theory]
---
## Definition
For a twice differentiable [[Utility function]] with $U'>0$, the **absolute risk aversion** (Arrow-Pratt measure) is
$$
A(W)=-\frac{U''(W)}{U'(W)} .
$$

| $A'(W)$ | Name | When wealth grows, the amount in risky assets |
|---|---|---|
| $>0$ | increasing (IARA) | falls |
| $=0$ | constant (CARA) | stays the same |
| $<0$ | decreasing (DARA) | rises |

## Properties
### Why divide by $U'$
$U$ and $aU+b$ with $a>0$ represent the same preferences ([[Expected utility]]), but $U''$ is multiplied by $a$. In the quotient it cancels, so $A$ depends only on the preferences. It even determines them: from $A=-(\ln U')'$, integrating twice recovers $U$ up to two constants.

### Premium for a small risk
For $\varepsilon$ with mean 0 and small variance $\sigma^2$, the risk premium is
$$
\pi\approx\tfrac12\sigma^2A(W).
$$
*Derivation.* $U(W-\pi)=E[U(W+\varepsilon)]$. On the left, $U(W-\pi)\approx U-\pi U'$. On the right, $E[U+\varepsilon U'+\frac12\varepsilon^2U'']=U+\frac12\sigma^2U''$. Equate and solve for $\pi$. $\blacksquare$

### Decreasing aversion makes the investor put in more
<!-- ADDED: canonical (Arrow), not in source notes -->
One risky asset with return $R$, amount $a$ and final wealth $W=W_0(1+R_F)+a(R-R_F)$. The optimum satisfies $E[U'(W)(R-R_F)]=0$. Differentiating with respect to $W_0$,
$$
\frac{da}{dW_0}=-\frac{(1+R_F)\,E[U''(W)(R-R_F)]}{E[U''(W)(R-R_F)^2]} .
$$
The denominator is negative, so the sign is that of $E[U''(R-R_F)]=-E[A(W)\,U'(W)(R-R_F)]$. Suppose $E[R]>R_F$, so $a>0$, and that $A$ is decreasing. Let $W^*=W_0(1+R_F)$. If $R>R_F$, $W>W^*$ and $A(W)<A(W^*)$; if $R<R_F$ the opposite. In both cases $A(W)(R-R_F)\le A(W^*)(R-R_F)$, so
$$
E[A(W)U'(W)(R-R_F)]\le A(W^*)\,E[U'(W)(R-R_F)]=0,
$$
and $\frac{da}{dW_0}\ge0$. $\blacksquare$ With $A$ increasing or constant, the inequality is reversed or is an equality.

### Common utilities
| $U(W)$ | $A(W)$ | Type |
|---|---|---|
| $\ln W$ | $1/W$ | DARA |
| $\frac{W^\gamma-1}\gamma$, $\gamma<1$ | $(1-\gamma)/W$ | DARA |
| $1-e^{-aW}$ | $a$ | CARA |
| $aW-bW^2$ | $\frac{2b}{a-2bW}$ | IARA |

The quadratic is increasing, which is not realistic: a richer investor would put less money at risk. It is the usual objection to justifying the [[Markowitz model]] by it.

### Exponential utility and normal returns
<!-- ADDED: canonical, not in source notes -->
If $W\sim N(\mu,\sigma^2)$ and $U=-e^{-aW}$, $E[U]=-e^{-a(\mu-a\sigma^2/2)}$. So the certainty equivalent is exactly $\mu-\frac a2\sigma^2$, a mean-variance objective.

### Constant aversion: an amount that does not change
<!-- ADDED: from BE352 Asset Pricing -->
With $A(W)=c$ the amount in the risky asset is independent of wealth. For an asset with two results and $U=-e^{-cW}$ the solution is explicit: [[Optimal Portfolio Choice under Expected Utility]].

## Examples
**From the course.** $U=W+\ln W$: $U'=1+\frac1W$, $U''=-\frac1{W^2}$, and
$$
A(W)=\frac{1/W^2}{1+1/W}=\frac1{W(W+1)},
$$
which decreases with $W$: DARA.

**The approximation.** $U=\ln W$, $W=100$, a gamble of $\pm10$. $CE=\sqrt{90\cdot110}=99.499$, so $\pi=0.501$. The formula gives $\frac12\cdot100\cdot\frac1{100}=0.5$.

## See also
[[Relative Risk Aversion]], [[Risk Aversion]], [[Utility function]], [[Expected utility]], [[Markowitz model]], [[Optimal Portfolio Choice under Expected Utility]]
