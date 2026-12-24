---
title: "Profit and Loss (PnL)"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023)"
tags: [big-data-in-finance, algorithmic-trading, performance, trading]
---
## Definition
The **profit and loss (PnL)** of a strategy over a period is the change in its wealth, from all trades and from the change in value of the positions held. With cash $X_t$, inventory $q_t$ and price $S_t$, wealth is $W_t=X_t+q_tS_t$, and
$$\mathrm{PnL}_{0,T}=W_T-W_0-\text{(net deposits)}.$$

## Properties
### Realised and unrealised
- **Realised**: from positions already closed.
- **Unrealised** (*mark-to-market*): open positions valued at the current price. For a large position the mid-price overstates it, because selling would move the price ([[Market impact]]).

### Decomposition for a trader who quotes
Suppose the trader buys $\Delta q_t=q_t-q_{t-1}$ at price $p_t$ in period $t$, when the mid-price is $S_t$. Then $X_t=X_{t-1}-p_t\Delta q_t$, and
$$W_t-W_{t-1}=\underbrace{q_{t-1}(S_t-S_{t-1})}_{\text{inventory}}+\underbrace{\Delta q_t(S_t-p_t)}_{\text{trading edge}}.$$
*Proof*: $W_t-W_{t-1}=-p_t\Delta q_t+q_tS_t-q_{t-1}S_{t-1}$. Write $q_tS_t=q_{t-1}S_t+\Delta q_tS_t$ and collect terms.

For [[Market makers]] the second term is the half-spread earned per share, and the first is the risk they try to avoid.

### Net and risk-adjusted
Report PnL after [[Transaction costs]]. PnL alone does not show the risk taken, so it is combined with volatility in the [[Sharpe ratio]], and with the maximum drawdown (the largest fall from a previous peak of $W_t$).

## Examples
| Period | Trade | Price | Mid-price | Inventory after | Inventory term | Edge term |
|---|---|---|---|---|---|---|
| 1 | buy 100 | 99.98 | 100.00 | 100 | 0 | $+2$ |
| 2 | none | | 100.10 | 100 | $+10$ | 0 |
| 3 | sell 100 | 100.07 | 100.05 | 0 | $-5$ | $+2$ |

Total $=9$. Direct check: $100(100.07-99.98)=9$. Of this, 4 comes from the spread and 5 from the movement of the price.

## See also
[[Sharpe ratio]], [[Differential Sharpe ratio]], [[Market makers]], [[Transaction costs]], [[Implementation Shortfall]]
