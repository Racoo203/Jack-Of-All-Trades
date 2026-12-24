---
title: "Volume-Weighted Average Price (VWAP)"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023); Harris, Trading and Exchanges (2003)"
tags: [big-data-in-finance, algorithmic-trading, benchmarks, optimal-execution]
---
## Definition
The **volume-weighted average price** over an interval with trades $(p_i,v_i)$ is
$$\mathrm{VWAP}=\frac{\sum_ip_iv_i}{\sum_iv_i},$$
the average price paid per share by the whole market. A **VWAP strategy** aims to obtain this price by trading in proportion to the market's volume.

## Properties
### Why trading in proportion matches it
Let $V_t$ be the market volume and $P_t$ the average price in period $t$. If the order trades $u_t=q_0V_t/V$ with $V=\sum_tV_t$ and obtains $P_t$, its average price is $\frac1{q_0}\sum_tu_tP_t=\frac1V\sum_tV_tP_t=\mathrm{VWAP}$.

### The volume curve must be forecast
$V_t$ is not known in advance. The usual forecast is the average share of daily volume in each time slot over recent weeks, with its typical U shape: high at the open and close, low at midday. Errors in this forecast are the main source of deviation from VWAP. A percentage-of-volume strategy reacts to actual volume instead.

### As a benchmark
- Easy to compute and understand, hence widely used to judge brokers.
- It hides the trader's own impact: an order that is most of the day's volume will be close to VWAP whatever it did to the price.
- It says nothing about the cost of waiting. If the price rises all day, a buyer can match VWAP and still pay far above the decision price ([[Implementation Shortfall]]).

## Examples
| Hour | Price | Volume | Share of volume |
|---|---|---|---|
| 1 | 10.00 | 100 | 10% |
| 2 | 10.10 | 300 | 30% |
| 3 | 10.05 | 600 | 60% |

$\mathrm{VWAP}=(1{,}000+3{,}030+6{,}030)/1{,}000=10.06$. An order for 50 shares trades 5, 15 and 30, and pays $(50+151.5+301.5)/50=10.06$.

## See also
[[Time-Weighted Average Price (TWAP)]], [[Implementation Shortfall]], [[Optimal Execution]], [[Tick Data]]
