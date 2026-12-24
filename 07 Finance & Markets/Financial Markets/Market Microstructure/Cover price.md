---
title: "Cover price"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023), Recent advances in reinforcement learning in finance"
tags: [big-data-in-finance, market-microstructure, dealer-markets, auctions]
---
## Definition
The **cover price** (or *cover*) in a [[Request for Quote (RFQ)]] is the second-best quote received by the client. The winning dealer is normally told it after the trade.

## Properties
### What it tells the winner
The distance between the winning quote and the cover is the amount the dealer gave away: they would still have won with a quote just better than the cover. For a client who sells, with best bid $x_{(1)}$ and cover $x_{(2)}$,
$$\text{money left on the table}=x_{(1)}-x_{(2)}\ \text{per unit}.$$
- A large gap, seen repeatedly, suggests quoting less aggressively. It can also be a sign of the *winner's curse*: the dealer who most overestimates the value wins, so winning is itself bad news ([[Adverse selection]]).
- A very small gap means that the auction was close and the quote was well placed.

### Relation to auctions
<!-- ADDED: canonical, not in source notes -->
In an RFQ the winner pays their own quote (first-price auction), not the cover. If instead the winner paid the cover (second-price auction), quoting one's true value would be optimal and there would be no reason to shade the quote.

## Examples
A client sells £2 million of a bond. The bids are 99.95, 99.93 and 99.90 per 100. The winner pays 99.95 and the cover is 99.93. The winner paid $0.02\%$ of £2 million, £400, more than was needed.

## See also
[[Request for Quote (RFQ)]], [[Multi-dealer-to-client (MD2C)]], [[Market makers]], [[Adverse selection]]
