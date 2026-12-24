---
title: "Coherent Risk Measure"
domain: "Finance & Markets"
course: "Risk Measures"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Artzner, Delbaen, Eber & Heath (1999), Coherent Measures of Risk"
tags: [risk-measures]
---
## Definition
A **risk measure** $\rho$ assigns to each random result $X$ (gain positive) the capital that must be added for it to be acceptable. It is **coherent** if, for all $X,Y$:

| Axiom | Statement | Meaning |
|---|---|---|
| Monotonicity | $X\le Y\Rightarrow\rho(X)\ge\rho(Y)$ | always worse, more capital |
| Translation invariance | $\rho(X+c)=\rho(X)-c$ | cash reduces the capital one for one |
| Positive homogeneity | $\rho(\lambda X)=\lambda\rho(X)$, $\lambda\geq0$ | double position, double risk |
| Subadditivity | $\rho(X+Y)\le\rho(X)+\rho(Y)$ | joining does not create risk |

## Properties
### Which ones are
| Measure | Fails | Coherent |
|---|---|---|
| [[Value at Risk]] | subadditivity | no |
| [[Tail Value at Risk]] (conditional, average of VaRs) | none | yes |
| Standard deviation | translation, monotonicity | no |
| [[Variance and semi-variance]] | also homogeneity | no |
| [[Shortfall probability]] | translation, homogeneity | no |

### TVaR is subadditive
*Proof.* For any $X$, $q\operatorname{TVaR}(X)=\max\{E[-X\,\xi]:0\le\xi\le1,\ E[\xi]=q\}$: the best $\xi$ puts all its weight on the worst cases. Let $\xi^*$ be the best for $X+Y$. Then
$$
q\operatorname{TVaR}(X+Y)=E[-X\xi^*]+E[-Y\xi^*]\le q\operatorname{TVaR}(X)+q\operatorname{TVaR}(Y).\qquad\blacksquare
$$

### Convex, and with worst-case scenarios
Homogeneity and subadditivity give convexity, so minimising $\rho$ over portfolios is a convex problem. On a finite probability space, $\rho$ is coherent if and only if $\rho(X)=\max_{Q\in\mathcal Q}E_Q[-X]$ for some set $\mathcal Q$ of probabilities: the worst expected loss among several models.

### The axioms are debatable
Homogeneity ignores liquidity: selling a position 100 times larger costs more than 100 times as much. *Convex* risk measures replace homogeneity and subadditivity by convexity.

## Examples
Two independent loans, each losing 100 with probability 0.04. At 95 %:

| | One | Sum of the two separate ones | Together |
|---|---|---|---|
| VaR | 0 | 0 | 100 |
| TVaR | 80 | 160 | 103.2 |

For the pair, 200 is lost with probability 0.0016 and 100 with 0.0768, so the worst 5 % has mean $\frac{0.0016(200)+0.0484(100)}{0.05}=103.2$. The VaR says that joining them creates risk, and the TVaR that it reduces it.

## See also
[[Value at Risk]], [[Tail Value at Risk]], [[Diversification]], [[Risk-Averse Stochastic Programming]], [[Convex Function]]
