---
title: "Limit buy & sell"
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
source_ref: "BE367 Lectures 7-8 slides; Harris, Trading and Exchanges (2003)"
tags: [big-data-in-finance, market-microstructure, order-types, trading]
---
## Definition
A **limit buy** is an order to buy a quantity at a price *no higher* than a stated limit. A **limit sell** sells at a price *no lower* than its limit. If it cannot trade at once, the order rests in the [[Limit Order Books (LOBs)|limit order book]] until it is matched or cancelled.

## Properties
### It provides liquidity
A resting limit order lets others trade immediately against it. In return its owner may buy at the bid or sell at the ask instead of paying the spread. [[Market makers]] keep limit orders on both sides.

### The two risks
1. **Non-execution**: the price may move away and the order never fills.
2. **Being picked off** ([[Adverse selection]]): the order is most likely to fill when the price is about to move *through* it. A resting limit order works like a free option written to faster or better-informed traders. The lecture notes the evidence for this in high-frequency trading: their market orders carry information, while their limit orders are adversely selected.

### Order variants
- **Iceberg**: shows only part of its size.
- **Immediate-or-cancel**: trades what it can now and cancels the rest.
- **Fill-or-kill**: trades completely now or not at all.
- **Post-only**: rejected if it would trade immediately, so the owner is certain to provide liquidity.

### Execution probability
<!-- ADDED: canonical, not in source notes -->
If the mid-price is a driftless [[Brownian motion]] with volatility $\sigma$ and an order placed a distance $\delta$ away fills when the price first touches it, the reflection principle gives
$$P(\text{fill before }T)=2\,\Phi\!\left(-\frac{\delta}{\sigma\sqrt T}\right).$$
A price improvement of half a standard deviation fills with probability $2\Phi(-0.5)=0.617$. The formula ignores the queue at the price, so it is an upper guide rather than a forecast.

## Examples
The best bid is \$50.10 and the best ask \$50.12. A limit buy at \$50.11 becomes the new best bid. A limit buy at \$50.12 trades at once against the ask. A limit buy at \$50.05 waits below the best bid and fills only if the price falls.

## See also
[[Market buy]], [[Limit Order Books (LOBs)]], [[Price-time priority rule]], [[Market makers]], [[Submit and Leave policy (SNL)]]
