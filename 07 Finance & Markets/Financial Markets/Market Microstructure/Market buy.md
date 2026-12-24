---
title: "Market buy"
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
source_ref: "BE367 Lecture 7 slides; Harris, Trading and Exchanges (2003)"
tags: [big-data-in-finance, market-microstructure, order-types, trading]
---
## Definition
A **market buy** is an order to buy a given quantity immediately at the best prices available. It states no price. A **market sell** is the mirror image. The trader gets certainty of execution and accepts uncertainty about the price.

## Properties
### It takes liquidity
A market buy matches against the lowest asks in the [[Limit Order Books (LOBs)|limit order book]] and moves up level by level until it is filled. If the order is larger than the depth at the best ask, the average price is above the best ask. The difference from the mid-price is part of [[Market impact]].

### Compared with a limit order
| | Market order | [[Limit buy & sell]] |
|---|---|---|
| Execution | (almost) certain | uncertain |
| Price | uncertain | no worse than the limit |
| Role | takes liquidity, pays the spread | provides liquidity, may earn the spread |
| Main risk | slippage in a thin book | non-execution and [[Adverse selection]] |

### Stop orders
A **stop order** stays inactive until the price reaches a trigger level, and then becomes a market order. A *stop-loss* sell is placed below the current price. Many stop orders triggered together add selling pressure when prices are already falling, one of the amplifiers in the [[Flash Crash]]. A *stop-limit* order becomes a limit order instead, which caps the price but may not execute.

## Examples
A stock trades at \$50.11. A stop-loss sell for 100 shares at \$48.00 does nothing until the price touches \$48.00. If the best bid at that moment has already dropped to \$47.60, the shares are sold at about \$47.60, not \$48.00: the stop price is a trigger, not a guarantee.

## See also
[[Limit buy & sell]], [[Limit Order Books (LOBs)]], [[Spread, Ask & bid price]], [[Market impact]], [[Submit and Leave policy (SNL)]]
