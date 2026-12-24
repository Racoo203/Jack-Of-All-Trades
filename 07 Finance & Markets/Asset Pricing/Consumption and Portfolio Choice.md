---
title: "Consumption and Portfolio Choice"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 2 - Portfolio Choice and State Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 2 slides and past tests; Pennacchi, Theory of Asset Pricing, ch. 4.1; Cochrane, Asset Pricing, ch. 1"
tags: [asset-pricing, consumption]
---
## Definition
A person with wealth $W_0$ decides how much to consume today, $c_0$, and how to invest the rest among $N$ assets with returns $\tilde r_i$. Everything is consumed at the end:
$$
\max_{c_0,\,w}\ U(c_0)+\delta E[U(\tilde c_1)],\qquad\tilde c_1=(W_0-c_0)\sum_iw_i(1+\tilde r_i),\quad\sum_iw_i=1 .
$$
$\delta<1$ is the subjective discount factor: impatience.

## Properties
### First-order conditions
With multiplier $\lambda$ for the constraint ([[Lagrange Multipliers]]):
$$
\begin{aligned}
c_0:&\quad U'(c_0)=\delta E\Big[U'(\tilde c_1)\sum_iw_i(1+\tilde r_i)\Big]\\
w_i:&\quad \delta E\big[U'(\tilde c_1)(1+\tilde r_i)\big]=\frac\lambda{W_0-c_0}\quad\text{for every }i .
\end{aligned}
$$

### Euler equation
$$
U'(c_0)=\delta E\big[U'(\tilde c_1)(1+\tilde r_i)\big]\quad\text{for each asset }i .
$$
*Proof.* The right side of the second condition is the same for all assets. Multiply by $w_i$ and add, using $\sum w_i=1$: the first condition says that this common value is $U'(c_0)$. $\blacksquare$

### What it says
- **Today against tomorrow.** Consuming a pound less costs $U'(c_0)$, and investing it adds $\delta E[U'(\tilde c_1)(1+\tilde r_i)]$. If the first is greater, one consumes more today, which lowers $U'(c_0)$ and raises $U'(\tilde c_1)$ until they are equal.
- **One asset against another.** The last pound yields the same in each. If $i$ yields more than $j$, one moves money from $j$ to $i$. Consumption then depends more on $i$, so its results come when $U'$ is lower, and the difference closes.

### It gives the central pricing formula
With payoff $\tilde X_i$ and price $P_i$, $1+\tilde r_i=\tilde X_i/P_i$, so
$$
P_i=E\left[\frac{\delta U'(\tilde c_1)}{U'(c_0)}\,\tilde X_i\right].
$$
The factor is the [[Stochastic Discount Factor]], and it is the same for all assets.

### From one person to the market
Each investor satisfies the equation with their own consumption. To use aggregate consumption one assumes a **representative agent**. It is rigorous with complete markets, where the marginal rates of substitution of all are equal in each state ([[Complete and Incomplete Financial Markets]]).

### Without risk
$U'(c_0)=\delta(1+r_F)E[U'(\tilde c_1)]$. If $\delta(1+r_F)=1$ and $c_1$ is certain, $c_1=c_0$: consumption is smoothed.

## Examples
**Logarithmic utility.** $U=\ln c$. Then $U'(\tilde c_1)\sum w_i(1+\tilde r_i)=\frac1{W_0-c_0}$, without randomness, and the first condition is $\frac1{c_0}=\frac\delta{W_0-c_0}$:
$$
c_0=\frac{W_0}{1+\delta}.
$$
Saving does not depend on the returns. With $\delta=0.95$, one consumes 51.3 % today.

## See also
[[Stochastic Discount Factor]], [[Consumption CAPM]], [[Optimal Portfolio Choice under Expected Utility]], [[Expected utility]], [[Lagrange Multipliers]]
