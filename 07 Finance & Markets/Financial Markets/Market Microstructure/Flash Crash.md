---
title: "Flash Crash"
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
source_ref: "BE367 Lecture 8 slides; CFTC and SEC, Findings regarding the market events of May 6, 2010 (report of September 30, 2010); SEC press release 2013-222; Kirilenko, Kyle, Samadi and Tuzun (2017)"
tags: [big-data-in-finance, market-microstructure, systemic-risk, high-frequency-trading]
---
## Definition
A **flash crash** is a very fast and deep fall in prices followed by a quick recovery, without news about fundamentals that would justify it. The reference case is 6 May 2010 in the United States.

## Properties
### 6 May 2010
According to the joint report of the two US regulators:
1. Markets were already falling and nervous. The depth on the buy side of the E-mini S&P 500 future was well below its morning level.
2. At 2:32 p.m. a mutual fund complex began to sell 75,000 E-mini contracts (about \$4.1 billion) as a hedge. The algorithm targeted 9% of the volume of the previous minute, with no limit on price or time, and finished in about 20 minutes.
3. High-frequency traders and other intermediaries first bought, then sold too. Between 2:45:13 and 2:45:27 high-frequency traders traded over 27,000 contracts among themselves and others, while buying only about 200 net (the "hot potato").
4. High volume made the algorithm sell faster, although volume was no longer a sign of liquidity. Many market makers widened quotes or withdrew.
5. At 2:45:28 the exchange paused E-mini trading for five seconds. Buyers returned, and prices recovered.
6. In single stocks more than 20,000 trades executed at prices 60% or more away from their earlier values, between one cent and \$100,000. They were cancelled later.

> [!warning] "HFT-driven selling caused" the crash
> One slide says this. The official report attributes the trigger to the large sell program, and Kirilenko and co-authors conclude that high-frequency traders did not cause the crash, but amplified it by competing for liquidity. The lecture's own four-step account is consistent with this reading. In 2015 a London-based trader was arrested for spoofing E-mini futures, including on that day. How much this contributed is disputed.

### The feedback loop
Falling prices trigger stop orders and risk limits. These add market sell orders while [[Market makers]] cancel their bids. Each step reduces depth, so the next order moves the price further ([[Market impact]]).

### A different failure: Knight Capital, 1 August 2012
This was an operational error and not a market-wide crash. A faulty software deployment left old code active on one server. While processing 212 customer orders, the system sent more than 4 million orders in 45 minutes and traded over 397 million shares. The loss was more than \$460 million according to the SEC (the slides give the firm's first figure, \$440 million). The lesson is about controls: testing, deployment checks and an automatic stop.

## Examples
A sell algorithm targets 9% of volume. In normal conditions 20,000 contracts trade per minute, so it sells 1,800. In a panic intermediaries pass the same contracts back and forth and volume rises to 100,000, so it sells 9,000 per minute exactly when real demand has gone. A price limit, or a rule based on depth, would have slowed it down.

## See also
[[High-frequency trading]], [[Regulation of High-Frequency Trading]], [[Market Liquidity]], [[Market makers]], [[Fundamental traders]], [[Optimal Execution]]
