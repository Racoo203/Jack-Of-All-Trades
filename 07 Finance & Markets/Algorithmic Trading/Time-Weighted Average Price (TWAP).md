---
title: "Time-Weighted Average Price (TWAP)"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023); Almgren and Chriss (2001)"
tags: [big-data-in-finance, algorithmic-trading, benchmarks, optimal-execution]
---
## Definition
The **time-weighted average price** over an interval is the average of the price with equal weight for equal periods of time:
$$\mathrm{TWAP}=\frac1n\sum_{i=1}^np_i\quad\text{(prices at equally spaced times)},\qquad \mathrm{TWAP}=\frac1T\int_0^Tp_t\,dt.$$
A **TWAP strategy** tries to obtain this price by splitting the order into equal slices at equal intervals: $u_t=q_0/T$.

## Properties
### When equal slices are optimal
With linear temporary impact and no risk aversion, the part of the expected cost that depends on the schedule is $\tilde\eta\sum_tu_t^2$ ([[Almgren-Chriss Model]]). By the Cauchy-Schwarz inequality
$$q_0^2=\Big(\sum_{t=1}^Tu_t\Big)^2\le T\sum_{t=1}^Tu_t^2,$$
with equality only if all $u_t$ are equal. TWAP is therefore the cheapest schedule on average when liquidity is constant.

### Weak points
- It ignores the intraday pattern of volume, so it trades too much at quiet hours. [[Volume-Weighted Average Price (VWAP)]] corrects this.
- It ignores timing risk, since it does not trade faster when volatility is high.
- It is predictable. Equal orders at regular times are easy to detect (see order anticipation in [[High-frequency trading]]), so in practice sizes and times are randomised.

### Other use
In decentralised finance a TWAP of a pool's price is used as an input to contracts, because it is more expensive to manipulate than the last price ([[Automated Market Maker]]).

## Examples
Prices at the end of each hour are 10.00, 10.10 and 10.05, with volumes 100, 300 and 600. TWAP $=30.15/3=10.05$. VWAP is $10.06$. Selling 30,000 shares with TWAP means 10,000 per hour, which is far more than the volume of the first hour.

## See also
[[Volume-Weighted Average Price (VWAP)]], [[Almgren-Chriss Model]], [[Optimal Execution]], [[Submit and Leave policy (SNL)]]
