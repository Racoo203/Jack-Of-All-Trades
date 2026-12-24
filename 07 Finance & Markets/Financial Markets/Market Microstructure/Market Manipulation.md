---
title: "Market Manipulation"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 8 - High-Frequency Finance II"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 8 slides; Egginton, Van Ness and Van Ness (2016), Quote Stuffing; US Commodity Exchange Act, section 4c(a)(5)"
tags: [big-data-in-finance, market-microstructure, market-abuse, high-frequency-trading]
---
## Definition
**Market manipulation** is an intentional action that interferes with the normal price-setting mechanism of a market for personal gain, typically by misleading others about supply, demand or price. The lectures cover two techniques linked to [[High-frequency trading]]: spoofing and quote stuffing.

## Properties
### Spoofing
**Spoofing** means placing orders with the intention of cancelling them before they execute, to create a false impression of demand or supply. To *buy* cheaply:
1. place a small genuine buy order below the current price;
2. place large fake **sell** orders close to the best ask, so that the book looks heavy with sellers;
3. others lower their quotes or sell, and the price falls to the genuine order;
4. cancel the fake orders as soon as the genuine one is filled.

**Layering** is the version with fake orders at several price levels. It works because traders use the imbalance of the book as a signal ([[Order book dynamics]]).

> [!warning] Slip in the slide example
> With best bid \$50.10 and best ask \$50.12, the slide puts the fake sell orders "above the best ask" at \$50.12, \$50.11 and \$50.10. These prices are at or below the ask, and a sell order at \$50.10 would trade at once against the bid. Fake sells must rest at \$50.12 or higher (\$50.11 would also rest, inside the spread).

### Bait and switch
A variant targets market orders. The manipulator shows an attractive ask, waits for a buyer to send a market order, and cancels before it arrives. The order then executes at the next, worse price.

### Quote stuffing
**Quote stuffing** submits and cancels a very large number of orders within a short time, to congest the exchange or the data feeds and slow down competitors. Egginton, Van Ness and Van Ness find that during such episodes the affected stocks show higher volatility and wider spreads.

### Intent is what makes it illegal
Cancelling is normal: market makers cancel most of their orders. The legal test is the intention at the moment of submission. In the United States the Dodd-Frank Act (2010) prohibits spoofing explicitly, described as bidding or offering with the intent to cancel before execution. Evidence comes from patterns: large orders always on the side opposite to the small filled ones, and cancelled right after the fill. See [[Regulation of High-Frequency Trading]].

## Examples
Best bid \$50.10, best ask \$50.12, and the manipulator wants 1,000 shares at \$50.05. They rest a buy at \$50.05 and show 20,000 fake shares for sale at \$50.12 to \$50.14. Sellers undercut each other, the price drops to \$50.05, and the buy order fills. The fake orders are cancelled. Compared with paying the ask at \$50.12 the gain is $1{,}000\times0.07=\$70$, repeated many times a day.

## See also
[[High-frequency trading]], [[Regulation of High-Frequency Trading]], [[Order book dynamics]], [[Flash Crash]], [[Limit Order Books (LOBs)]]
