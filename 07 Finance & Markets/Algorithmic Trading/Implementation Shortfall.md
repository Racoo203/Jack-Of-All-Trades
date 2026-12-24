---
title: "Implementation Shortfall"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Perold (1988), The implementation shortfall - paper versus reality; Hambly, Xu and Yang (2023)"
tags: [big-data-in-finance, algorithmic-trading, transaction-costs, optimal-execution]
---
## Definition
The **implementation shortfall (IS)** is the difference between the profit of a *paper portfolio*, which trades the full quantity instantly at the decision price, and the profit of the real portfolio:
$$\mathrm{IS}=\text{PnL}_{\text{paper}}-\text{PnL}_{\text{actual}}.$$
For a sale of $q_0$ shares that is fully executed it reduces to $q_0S_0-\sum_tu_t\tilde S_t$, with $S_0$ the decision price and $\tilde S_t$ the prices received.

> [!note] Sign
> Here a positive IS is a cost. Some papers on execution define it as actual minus benchmark, so that larger is better.

## Properties
### Decomposition for a buy order
Let $Q$ be the desired quantity and $Q_f\le Q$ the quantity filled at average price $\bar p$. Let $S_d$ be the price at the decision, $S_a$ at the arrival in the market, and $S_e$ at the end. Then
$$\mathrm{IS}=\underbrace{Q_f(S_a-S_d)}_{\text{delay}}+\underbrace{Q_f(\bar p-S_a)}_{\text{execution}}+\underbrace{(Q-Q_f)(S_e-S_d)}_{\text{opportunity}}+\text{fees}.$$
*Check*: the paper profit is $Q(S_e-S_d)$ and the real one is $Q_f(S_e-\bar p)-\text{fees}$. Their difference is $Q_f(\bar p-S_d)+(Q-Q_f)(S_e-S_d)+\text{fees}$, and $\bar p-S_d=(\bar p-S_a)+(S_a-S_d)$.

### Compared with a VWAP benchmark
| | Implementation shortfall | [[Volume-Weighted Average Price (VWAP)]] |
|---|---|---|
| Reference | price at the decision | average price during execution |
| Includes the trader's own impact | yes | hidden, because the order is part of the VWAP |
| Includes unfilled shares | yes | no |
| Can be influenced by waiting | no | yes |

### In execution models
In the [[Almgren-Chriss Model]] the cost being minimised is exactly the IS without fees. In [[Reinforcement learning for trading]] it is a common reward.

## Examples
A manager decides to buy 10,000 shares at \$50.00. The order reaches the market at \$50.10. 8,000 shares fill at an average of \$50.25, with fees of \$0.01 per share, and the price ends at \$50.60.

| Component | Calculation | Cost |
|---|---|---|
| Delay | $8{,}000\times0.10$ | \$800 |
| Execution | $8{,}000\times0.15$ | \$1,200 |
| Opportunity | $2{,}000\times0.60$ | \$1,200 |
| Fees | $8{,}000\times0.01$ | \$80 |
| **IS** | | **\$3,280** |

Direct check: paper $10{,}000\times0.60=6{,}000$; real $8{,}000\times0.35-80=2{,}720$; difference \$3,280, or 65.6 basis points of \$500,000.

## See also
[[Optimal Execution]], [[Transaction costs]], [[Market impact]], [[Profit and Loss (PnL)]], [[Volume-Weighted Average Price (VWAP)]]
