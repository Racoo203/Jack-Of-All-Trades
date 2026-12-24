---
title: "Price-time priority rule"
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
source_ref: "BE367 Lecture 7 slides"
tags: [big-data-in-finance, market-microstructure, matching-engine, trading]
---
## Definition
The **price-time priority rule** (also *first in, first out*, FIFO) decides which resting order trades first in a [[Limit Order Books (LOBs)|limit order book]]:
1. **Price**: the best price goes first (highest bid, lowest ask).
2. **Time**: among orders at the same price, the one that arrived first goes first.

## Properties
### Incentives
- **To improve the price**: one tick better jumps ahead of the whole queue. A larger tick size makes this more expensive and so protects the queue.
- **To be fast**: at equal prices speed decides the queue position. This is one reason for the investment in co-location and low latency described in [[High-frequency trading]].
- **To stay in the queue**: cancelling and resubmitting loses the time priority. Reducing the size of an order normally keeps it, while increasing it or changing the price does not (venue rules differ).

### Pro-rata matching
The alternative used in some futures markets, mainly short-term interest rate contracts, shares an incoming order among all resting orders at the best price in proportion to their sizes. Time matters less, but traders are encouraged to post more size than they want to trade. Hybrid rules give a first portion by time and the rest pro rata.

### Queue value
An order at the front of a long queue is worth more than one at the back. It is filled more often by small uninformed orders, while the back of the queue is reached mostly by large orders that move the price.

## Examples
Three sell orders rest at \$50.12, in order of arrival: A for 300, B for 100, C for 600. A market buy for 400 arrives.

| Order | Size | FIFO fill | Pro-rata fill |
|---|---|---|---|
| A | 300 | 300 | 120 |
| B | 100 | 100 | 40 |
| C | 600 | 0 | 240 |

Under pro-rata each order receives the fraction $400/1000=40\%$ of its size.

## See also
[[Limit Order Books (LOBs)]], [[Limit buy & sell]], [[Order book dynamics]], [[High-frequency trading]]
