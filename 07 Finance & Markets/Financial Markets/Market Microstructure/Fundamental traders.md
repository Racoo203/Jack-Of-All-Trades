---
title: "Fundamental traders"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Harris, Trading and Exchanges (2003); Kirilenko, Kyle, Samadi and Tuzun (2017), The Flash Crash"
tags: [big-data-in-finance, market-microstructure, trading, valuation]
---
## Definition
**Fundamental traders** trade because they compare the price with an estimate of the asset's intrinsic value, or because they want to build or reduce a position over a longer horizon. They buy below their estimate and sell above it. Typical examples are mutual funds, pension funds and value investors.

## Properties
### How they differ from other participants
| Trader | Reason to trade | Usual horizon | Inventory |
|---|---|---|---|
| Fundamental | value or portfolio need | days to years | takes and keeps a net position |
| [[Informed traders]] | information not in the price | until it is priced | temporary net position |
| [[Market makers]] | earn the spread | seconds to hours | returns to about zero |
| [[High-frequency trading]] | speed, spread, arbitrage | milliseconds to minutes | about zero at the end of the day |

The groups overlap: a fundamental trader with a good valuation is also informed.

### Role in the market
- They provide the long-term demand and supply. Intermediaries only bridge the time between a fundamental seller and a fundamental buyer.
- They anchor the price. When it falls far below value they buy, which stops the fall.
- They react slowly, since a person or committee decides. In a very fast move there may be nobody to buy for several minutes.
- Their orders are large, so they need [[Optimal Execution]] and are exposed to order anticipation.

### Measured by behaviour
Kirilenko and co-authors classify the accounts in E-mini futures by their trades alone. Fundamental buyers and sellers are the accounts that end the day with a sizeable net position in one direction, while high-frequency traders trade a lot and end near zero.

## Examples
A pension fund values a share at \$60 when it trades at \$52 and decides to buy 500,000 shares. The fund splits the order over several days. Its counterparties in each trade are mostly intermediaries, who resell to other fundamental traders.

## See also
[[Informed traders]], [[Market makers]], [[Optimal Execution]], [[Price Discovery]], [[Flash Crash]]
