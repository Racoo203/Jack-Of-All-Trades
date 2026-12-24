---
title: "Electronic Markets"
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
source_ref: "BE367 Lecture 7 slides; Hambly, Xu and Yang (2023)"
tags: [big-data-in-finance, market-microstructure, market-structure, trading]
---
## Definition
An **electronic market** is a trading venue where orders or quotes are submitted, matched and reported by computer rather than by voice or on a trading floor. **Market microstructure** is the study of how such rules of trading shape price formation, liquidity and transaction costs.

## Properties
### Trading mechanisms
| | Order-driven | Quote-driven | Hybrid |
|---|---|---|---|
| Who sets prices | any trader, through limit orders | dealers, who post or send quotes | both |
| Structure | [[Limit Order Books (LOBs)]] | dealer network, [[Request for Quote (RFQ)]] | book plus dealers with obligations |
| Typical use | listed shares, futures | bonds, currencies, many derivatives | large exchanges |
| Transparency | book visible to all | quotes visible to the client | mixed |
| Guarantee of a counterparty | none | dealer usually quotes | partial |

The slides give NYSE and NASDAQ as order-driven examples. Both also have market makers, so they are often classed as hybrid.

### Continuous trading and auctions
Exchanges usually open and close with a **call auction**: orders are collected and a single price is set that maximises the traded volume. In between, trading is continuous. Auctions concentrate liquidity and remove the advantage of being a millisecond faster.

### Fragmentation
The same share trades on several exchanges and on *dark pools*, which do not show orders before the trade. Competition lowers fees. It also creates small price differences between venues, which is where latency arbitrage arises ([[High-frequency trading]]), and it requires *smart order routing* to find the best price.

### Data
Every submission, cancellation and trade is recorded with a time stamp. This produces the [[Tick Data]] used in high-frequency finance.

## Examples
Buying 100 shares of a large listed company uses an order-driven book and takes milliseconds. Buying £5 million of a corporate bond that trades twice a week is done by asking several dealers for a quote.

## See also
[[Types of Financial Markets]], [[Over-the-Counter (OTC)]], [[Multi-dealer-to-client (MD2C)]], [[Limit Order Books (LOBs)]], [[Market makers]]
