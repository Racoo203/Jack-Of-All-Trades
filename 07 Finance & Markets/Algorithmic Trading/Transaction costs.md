---
title: "Transaction costs"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 7 - High-Frequency Finance I"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 7 slides; Harris, Trading and Exchanges (2003)"
tags: [big-data-in-finance, algorithmic-trading, transaction-costs, trading]
---
## Definition
**Transaction costs** are everything an investor loses by turning a decision into a position. **Explicit costs** appear on an invoice: commissions, exchange and clearing fees, taxes. **Implicit costs** are hidden in the price: the [[Spread, Ask & bid price|spread]], [[Market impact]], delay, and the opportunity cost of orders that are not filled.

## Properties
### By size of the order
| Order | Dominant cost |
|---|---|
| Small, liquid stock | half the spread plus fees |
| Large | market impact |
| Patient limit order | opportunity cost and [[Adverse selection]] |

[[Implementation Shortfall]] adds up all of them.

### Effect on a strategy
Let a strategy have gross expected return $\mu$ per year, **turnover** $\tau$ (value traded per year divided by capital) and cost $c$ per unit traded. The net return is
$$\mu_{\text{net}}=\mu-c\,\tau,$$
so that the break-even cost is $c^*=\mu/\tau$. A fast [[Alpha signal]] with high turnover needs very low costs. This is one reason why a predictor can be statistically significant and still not be profitable.

### Effect on hedging
Continuous hedging is assumed to be free in the [[Black-Scholes formula]]. With costs, rebalancing more often reduces the hedging error but costs more, so one rebalances at intervals or only when the position leaves a band.

## Examples
A strategy earns 12% gross per year and turns the portfolio over once per week, buying and selling the full capital: $\tau=2\times52=104$. The break-even cost is $0.12/104=0.115\%$, or 11.5 basis points per unit traded. With costs of 5 basis points the net return is $12\%-5.2\%=6.8\%$. With 15 basis points it is $-3.6\%$.

## See also
[[Implementation Shortfall]], [[Market impact]], [[Spread, Ask & bid price]], [[Alpha signal]], [[Optimal Execution]], [[Hedging]], [[Limits of Arbitrage]]
