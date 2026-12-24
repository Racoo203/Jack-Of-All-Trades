---
title: "Limit Order Books (LOBs)"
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
tags: [big-data-in-finance, market-microstructure, limit-order-book, trading]
---
## Definition
A **limit order book (LOB)** is the real-time record of all outstanding [[Limit buy & sell|limit orders]] for one security at one venue. For each price it stores the total quantity waiting to be bought (bid side) or sold (ask side). An arriving order either matches against the opposite side or joins the queue at its price.

## Properties
### State of the book
Let $a_1<a_2<\dots$ be the ask prices with sizes $A_1,A_2,\dots$ and $b_1>b_2>\dots$ the bid prices with sizes $B_1,B_2,\dots$. In normal trading $b_1<a_1$: if $b_1\ge a_1$, the two orders would already have matched.

- **Best quotes and spread**: $a_1-b_1$, see [[Spread, Ask & bid price]].
- **Depth**: the quantity available at or near the best prices.
- **Tick size**: the smallest allowed price step, which bounds the spread from below.
- **Level 1 data** is the best bid and ask only; **Level 2 data** shows several price levels.

### Matching
A [[Market buy|market buy]] consumes the ask side from $a_1$ upwards. A limit buy at price $p\ge a_1$ is *marketable* and trades immediately, up to price $p$. Orders at the same price are ranked by the [[Price-time priority rule]] or by pro-rata allocation.

### Where an order can be placed
| Placement (buy side) | Price | Effect |
|---|---|---|
| Marketable | $p\ge a_1$ | trades now, takes liquidity |
| Inside the spread | $b_1<p<a_1$ | becomes the new best bid, narrows the spread |
| At best | $p=b_1$ | joins the queue, spread unchanged |
| Away from best | $p<b_1$ | adds depth, may never trade |

### Hidden interest
The visible book can understate the true supply and demand. An **iceberg order** shows only a small part of its size and refreshes from the hidden part after each fill, so that a large trader does not reveal their intention.

## Examples
Asks: 100 at \$50.12, 200 at \$50.13, 400 at \$50.16. Best bid \$50.10. The mid-price is \$50.11 and the spread \$0.02.

A market buy for 500 shares takes $100+200+200$ shares and pays
$$100(50.12)+200(50.13)+200(50.16)=25{,}070,\qquad \text{average }50.14.$$
The best ask is now \$50.16 with 200 left, and the spread has widened to \$0.06. The order paid \$0.03 per share above the mid-price, although half the quoted spread was only \$0.01.

## See also
[[Order book dynamics]], [[Spread, Ask & bid price]], [[Price-time priority rule]], [[Limit buy & sell]], [[Market buy]], [[Electronic Markets]], [[Tick Data]]
