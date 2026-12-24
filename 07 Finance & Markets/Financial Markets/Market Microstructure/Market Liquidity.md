---
title: "Market Liquidity"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 7 - High-Frequency Finance I"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 7 slides; Harris, Trading and Exchanges (2003); Amihud (2002)"
tags: [big-data-in-finance, market-microstructure, liquidity, trading]
---
## Definition
**Market liquidity** is the ease with which an asset can be bought or sold without significantly affecting its price. It is one of the two main functions of a financial market. The other is [[Price Discovery]].

## Properties
### Dimensions and measures
| Dimension | Question | Measure |
|---|---|---|
| Tightness | what does a small round trip cost? | [[Spread, Ask & bid price]] |
| Depth | how much can be traded at the current price? | size at the best quotes |
| Immediacy | how fast can it be traded? | time to execution |
| Resilience | how fast do price and depth recover after a large trade? | speed of recovery of the spread |

The spread is the most common measure, but it describes small trades only. When only daily data are available, a standard proxy is Amihud's **illiquidity ratio**
$$\mathrm{ILLIQ}=\frac1D\sum_{d=1}^D\frac{\lvert r_d\rvert}{\text{Volume}_d},$$
the average absolute return per unit of money traded.

### Makers and takers
Resting [[Limit buy & sell|limit orders]] provide liquidity and [[Market buy|market orders]] take it. Many venues pay a rebate to makers and charge takers.

### Liquidity can vanish
Volume is not liquidity. In the [[Flash Crash]] volume was very high while depth almost disappeared. Liquidity from traders without quoting obligations is strongest in calm markets and weakest when it is most needed.

> [!note] Another meaning
> *Funding liquidity* is the ability to obtain cash or roll over debt. The two interact: forced sales by firms short of cash reduce market liquidity.

### Liquidity and expected returns
<!-- ADDED: from BE352 Asset Pricing -->
Two different effects:
- **Level.** Illiquid shares cost more to trade, so investors demand a higher return before costs (Amihud, 2002).
- **Risk.** Market liquidity changes over time, and falls in crises. Shares whose return falls when market liquidity falls must offer a premium. Pastor and Stambaugh (2003) estimate about 7.5 % a year between the extremes of this sensitivity, after adjusting for size, value and momentum.

Part of the premium of small companies is of this type ([[Asset Pricing Anomalies]]).

## Examples
Stock X quotes \$20.00-\$20.01 with 5,000 shares on each side. Stock Y quotes \$20.00-\$20.20 with 300 shares. Buying and selling 100 shares costs \$1 in X and \$20 in Y. In addition, an order for 5,000 shares fits in X's first level but moves the price of Y.

## See also
[[Spread, Ask & bid price]], [[Market makers]], [[Market impact]], [[Price Discovery]], [[Limit Order Books (LOBs)]], [[Asset Pricing Anomalies]], [[Limits of Arbitrage]]
