---
title: "Optimal Execution"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023), Recent advances in reinforcement learning in finance; Almgren and Chriss (2001), Optimal execution of portfolio transactions"
tags: [big-data-in-finance, algorithmic-trading, optimal-execution, trading]
---
## Definition
**Optimal execution** is the problem of buying or selling a given large quantity $q_0$ of an asset within a horizon $T$ at the best expected cost for an acceptable level of risk. The decision to trade is already taken, and the question is only *how*: the schedule $u_1,\dots,u_T$ with $\sum_tu_t=q_0$, the order types and the venues.

## Properties
### The trade-off
- **Trading fast** has high [[Market impact]]: the order consumes the book and moves the price.
- **Trading slowly** has high **timing risk**: the price may move away before the order is complete. It also gives others time to detect the order.

With cost $C$ and risk aversion $\lambda\ge0$, the standard formulation is
$$\min_{u}\;E[C]+\lambda\operatorname{Var}(C)\quad\text{subject to}\quad\sum_{t=1}^Tu_t=q_0.$$
Varying $\lambda$ traces an *efficient frontier* of execution strategies, analogous to mean-variance portfolio choice. The [[Almgren-Chriss Model]] solves it in closed form.

### Families of strategies
| Strategy | Rule | Good when |
|---|---|---|
| [[Time-Weighted Average Price (TWAP)]] | equal slices in time | no forecast of volume |
| [[Volume-Weighted Average Price (VWAP)]] | slices proportional to expected volume | benchmark is the day's VWAP |
| Percentage of volume | fixed share of the actual volume | volume is uncertain; dangerous without a price limit, see [[Flash Crash]] |
| [[Submit and Leave policy (SNL)]] | one limit order, then a market order | small orders |
| [[Almgren-Chriss Model]] | front-loaded according to risk aversion | impact and volatility are known |
| [[Reinforcement learning for trading]] | policy learned from data | the state of the book matters |

### Measuring the result
The usual measure is [[Implementation Shortfall]], relative to the price when the decision was made. A comparison with VWAP says how well the trader did relative to the market, but it ignores the cost of having moved the market.

### Static and adaptive
A *static* schedule is fixed at the start. If price changes are independent with zero mean, the mean-variance objective above, fixed at time 0, has a static optimal schedule. Adapting helps when prices, volume or liquidity are predictable from the current state.

## Examples
A fund sells 100,000 shares over five days with price volatility \$0.50 per day, permanent impact $\gamma=10^{-6}$ and temporary impact $\eta=10^{-5}$ (dollars per share, per share traded). Selling everything on the first day costs an expected \$100,000 with no timing risk. Five equal slices cost \$24,000 with a standard deviation of \$54,772. See [[Almgren-Chriss Model]] for the schedules in between.

## See also
[[Almgren-Chriss Model]], [[Market impact]], [[Implementation Shortfall]], [[Transaction costs]], [[Optimal Control]], [[Fundamental traders]]
