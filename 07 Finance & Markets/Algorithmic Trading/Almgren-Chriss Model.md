---
title: "Almgren-Chriss Model"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Almgren and Chriss (2001), Optimal execution of portfolio transactions; Hambly, Xu and Yang (2023)"
tags: [big-data-in-finance, algorithmic-trading, optimal-execution, market-impact]
---
## Definition
The **Almgren-Chriss model** gives the optimal schedule for liquidating $q_0$ shares in $T$ periods when trading has linear price impact. Let $u_t$ be the shares sold in period $t$ and $q_t=q_{t-1}-u_t$ the remaining inventory, with $q_T=0$.

- **Price**: $S_t=S_{t-1}+\sigma\xi_t-\gamma u_t$, where the $\xi_t$ are independent with mean 0 and variance 1. The term $\gamma u_t$ is *permanent* impact.
- **Price received**: $\tilde S_t=S_{t-1}-\eta u_t$. The term $\eta u_t$ is *temporary* impact, paid only on that trade.
- **Cost**: $C=q_0S_0-\sum_{t=1}^Tu_t\tilde S_t$, the [[Implementation Shortfall]].
- **Objective**: minimise $E[C]+\lambda\operatorname{Var}(C)$, with risk aversion $\lambda\ge0$.

Time is measured in periods of length 1.

## Properties
### Mean and variance of the cost
Since $S_{t-1}=S_0+\sum_{k<t}(\sigma\xi_k-\gamma u_k)$ and $\sum_{t>k}u_t=q_k$,
$$\sum_tu_tS_{t-1}=q_0S_0+\sum_k(\sigma\xi_k-\gamma u_k)q_k\;\Longrightarrow\;C=\sum_{t=1}^T\left(\gamma q_tu_t+\eta u_t^2\right)-\sigma\sum_{t=1}^Tq_t\xi_t.$$
Because $q_0^2=\left(\sum_t u_t\right)^2=\sum_tu_t^2+2\sum_tq_tu_t$,
$$E[C]=\frac{\gamma q_0^2}{2}+\tilde\eta\sum_tu_t^2,\quad\tilde\eta=\eta-\frac\gamma2,\qquad \operatorname{Var}(C)=\sigma^2\sum_tq_t^2.$$
The total permanent impact $\gamma q_0^2/2$ does not depend on the schedule.

### Optimal schedule
With $u_t=q_{t-1}-q_t$, setting the derivative with respect to $q_t$ to zero gives, for $t=1,\dots,T-1$,
$$q_{t-1}-2q_t+q_{t+1}=\tilde\kappa^2q_t,\qquad\tilde\kappa^2=\frac{\lambda\sigma^2}{\tilde\eta}.$$
Trying $q_t=e^{\pm\kappa t}$ gives $2\cosh\kappa-2=\tilde\kappa^2$. With $q_T=0$ and the given $q_0$,
$$q_t=\frac{\sinh(\kappa(T-t))}{\sinh(\kappa T)}\,q_0,\qquad \kappa=\cosh^{-1}\!\left(1+\tfrac12\tilde\kappa^2\right).$$
The objective is strictly convex when $\tilde\eta>0$, so this is the unique minimum.

### Reading the solution
- $\lambda\to0$: $\kappa\to0$ and $q_t\to q_0(1-t/T)$, equal slices. TWAP is optimal for a risk-neutral trader.
- Larger $\lambda$ or $\sigma$, or smaller $\eta$: larger $\kappa$, so more is sold early.
- $1/\kappa$ is roughly the time scale of liquidation (the "half-life" of the trade), and it does not depend on $q_0$.

### Limits
Impact is linear and constant in time, volatility is constant, and the price has no drift. Empirically impact is concave in size (see [[Market impact]]), and liquidity changes during the day.

## Examples
$q_0=100{,}000$, $T=5$, $\sigma=0.5$, $\gamma=10^{-6}$, $\eta=10^{-5}$:

| $\lambda$ | $\kappa$ | Shares sold per period | $E[C]$ | Std. dev. of $C$ |
|---|---|---|---|---|
| 0 | 0 | 20,000 each | \$24,000 | \$54,772 |
| $10^{-6}$ | 0.162 | 22,986; 20,960; 19,485; 18,522; 18,047 | \$24,153 | \$51,808 |
| $10^{-5}$ | 0.508 | 40,468; 24,801; 15,662; 10,643; 8,426 | \$30,482 | \$36,003 |

A numerical optimiser applied directly to the objective with $\lambda=10^{-6}$ gives the same schedule to within about 30 shares.

## See also
[[Optimal Execution]], [[Market impact]], [[Implementation Shortfall]], [[Time-Weighted Average Price (TWAP)]], [[Optimal Control]], [[Bellman equation]]
