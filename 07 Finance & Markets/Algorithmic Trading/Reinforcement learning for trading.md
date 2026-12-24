---
title: "Reinforcement learning for trading"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023), Recent advances in reinforcement learning in finance; Nevmyvaka, Feng and Kearns (2006), Reinforcement learning for optimized trade execution"
tags: [big-data-in-finance, algorithmic-trading, reinforcement-learning, trading]
---
## Definition
**Reinforcement learning (RL) for trading** treats a trading problem as a [[Markov Decision Process]] whose transition probabilities are unknown, and learns a policy from data or from a simulator. It suits problems in which decisions are sequential and each decision affects the next state, through inventory, cash or price impact.

## Properties
### How the main problems are formulated
| Problem | State | Action | Reward |
|---|---|---|---|
| [[Optimal Execution]] | time left, inventory left, book features | quantity or limit price | negative cost, or [[Implementation Shortfall]] per step |
| Market making | inventory, volatility, book imbalance | bid and ask distances | [[Profit and Loss (PnL)]] minus an inventory penalty |
| Portfolio allocation | past returns, current weights | new weights | log return or [[Differential Sharpe ratio]], net of costs |
| Quoting in an [[Request for Quote (RFQ)]] | request features, inventory | quote | margin if won |

### Which algorithm
- Small discrete problems: [[Q-learning]] on a table.
- Large or continuous states: a neural network for the value function.
- Continuous actions: policy-gradient and actor-critic methods, such as [[REINFORCE]].

### What makes it harder than games
- **Low signal-to-noise ratio**: the reward is mostly noise, so many samples are needed.
- **One history**: there is a single past, and it is non-stationary.
- **No feedback from the market in historical data**: a replay of past prices does not contain the [[Market impact]] of the agent's own orders. The learned policy will trade too much unless impact is modelled.
- **Overfitting to the simulator**: a policy is only as good as the model that generated its data.

### A useful check
In a simulator built on the [[Almgren-Chriss Model]] the optimal schedule is known, so the algorithm should recover it. Real data should come after this test. Compare against [[Time-Weighted Average Price (TWAP)]] and [[Submit and Leave policy (SNL)]] with the same costs.

## Examples
Execution as a small decision problem: 4 decision times, inventory 0 to 4 lots, action = lots to sell now (all the rest at the last step), reward $=-(\eta u^2+\lambda\sigma^2q^2)$ for selling $u$ and keeping $q$. With $\eta=1$ and $\lambda\sigma^2=0$ the best policy sells 1 lot each time, at total cost 4. Selling all 4 at once costs 16. With $\lambda\sigma^2=1$, [[Dynamic programming]] gives, for example, the schedule 2, 1, 1, 0 with cost $(4+4)+(1+1)+(1+0)+0=11$, against $4+(9+4+1)=18$ for equal slices. (The schedule 3, 1, 0, 0 ties.) Tabular Q-learning should converge to the same minimum cost.

## See also
[[Markov Decision Process]], [[Q-learning]], [[REINFORCE]], [[Optimal Execution]], [[Differential Sharpe ratio]], [[Ensemble of Identical Independent Evaluators (EIIE)]]
