---
title: "High-frequency trading"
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
source_ref: "BE367 Lectures 7-8 slides; SEC, Concept Release on Equity Market Structure (2010); Brogaard, Hendershott and Riordan (2014); Benos and Sagade (2016); Manahov (2020)"
tags: [big-data-in-finance, market-microstructure, high-frequency-trading, trading]
---
## Definition
**High-frequency trading (HFT)** is a type of algorithmic trading done at very high speed by professional traders for their own account. The usual description lists five characteristics:
1. very fast and sophisticated programs for generating, routing and executing orders;
2. co-location and individual data feeds, to minimise latency;
3. very short holding periods;
4. many orders that are cancelled shortly after submission;
5. ending the day as close as possible to a flat position.

All HFT is algorithmic, but most algorithmic trading is not HFT: an algorithm that sells a pension fund's position over a day ([[Optimal Execution]]) does not need speed.

## Properties
### Strategies
| Strategy | Idea | Main risk |
|---|---|---|
| Passive market making | quote both sides, earn the spread | inventory, [[Adverse selection]] |
| Latency arbitrage | the same asset has two prices on two venues for milliseconds | another firm is faster |
| Statistical arbitrage | trade temporary deviations from a statistical relation | the relation breaks |
| News-based | react to a data release before others | wrong interpretation |
| Order anticipation | detect a large order being split and trade ahead of it | false detection |

> [!warning] "Risk-free if executed instantly"
> The slides describe cross-venue arbitrage this way. The two legs are separate orders, so the second may fail or fill at a worse price. The profit is certain only if both execute.

### Speed
**Co-location** places a firm's server next to the exchange's matching engine. Between Chicago and New York (about 1,200 km apart) light in a vacuum needs about 4 ms one way. Light in glass fibre travels at about two thirds of that speed, hence about 6 ms even on a straight cable. This is why firms built microwave links: the signal is faster in air and the path is straighter.

### Effect on market quality (as summarised in the course)
| Dimension | Evidence |
|---|---|
| [[Market Liquidity]] | more volume and depth, narrower spreads, mainly for large stocks |
| [[Price Discovery]] | improved, mostly through HFT market orders; Benos and Sagade attribute 14% to HFT in their UK sample |
| Volatility | no agreement in normal times |
| Extreme events | HFT can amplify them, see [[Flash Crash]] |

### Cancellations
In the 2016 data cited in the lecture more than 70% of HFT orders were cancelled. A high rate is not proof of [[Market Manipulation]]: a market maker must update quotes whenever the price moves. The debate on rules is in [[Regulation of High-Frequency Trading]].

## Examples
A stock is offered at \$100.05 on one exchange and bid at \$100.10 on another. Buying on the first and selling on the second earns \$0.05 per share before fees. With total fees of \$0.006 per share the profit is \$0.044, and it lasts only until someone else does the same.

## See also
[[Market makers]], [[Limit Order Books (LOBs)]], [[Market Manipulation]], [[Flash Crash]], [[Regulation of High-Frequency Trading]], [[Tick Data]], [[Electronic Markets]]
