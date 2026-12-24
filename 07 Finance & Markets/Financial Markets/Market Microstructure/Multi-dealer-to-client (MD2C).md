---
title: "Multi-dealer-to-client (MD2C)"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023); Fermanian, Gueant and Pu (2016), The behavior of dealers and clients on the European corporate bond market"
tags: [big-data-in-finance, market-microstructure, dealer-markets, trading]
---
## Definition
A **multi-dealer-to-client (MD2C)** platform is an electronic venue on which a client can send a [[Request for Quote (RFQ)]] to several dealers at the same time and compare the answers. Bloomberg and Tradeweb run well-known examples for bonds. In a *single-dealer* platform the client sees the prices of one dealer only.

## Properties
### What each side sees
- The **client** sees all the quotes received.
- A **dealer** does not see the rivals' quotes. Before answering, they typically see a composite bid and offer computed by the platform from dealers' streamed prices, which serves as a reference.
- After a trade, the winner usually learns the [[Cover price]], and the losers learn that a trade took place with someone else (details depend on the platform).

### Consequences
- **For clients**: lower search cost than calling dealers one by one, a record of competing quotes that helps to prove best execution, and tighter prices.
- **For dealers**: each request is an auction with an unknown number of rivals and unknown rival quotes. The dealer has to learn the probability of winning as a function of the quote.
- **Data**: requests, quotes and outcomes are logged. This turns quoting into a statistical problem, and also into a [[Reinforcement learning for trading|reinforcement learning]] problem: the state includes inventory and request features, the action is the quote, and the reward is the [[Profit and Loss (PnL)]].

### Learning from censored data
If a dealer loses, they know only that some rival quote was better than theirs. The rival quotes are therefore *censored*, and a naive average of the cover prices observed when winning is biased. Methods for censored observations apply, as in [[Censoring in Survival Analysis]].

## Examples
A dealer offers to buy at 99.95 and wins, with a cover of 99.93. On the next similar request they offer 99.94 and lose. The first outcome says that the best rival quote was exactly 99.93. The second says only that some rival quoted at least 99.94.

## See also
[[Request for Quote (RFQ)]], [[Cover price]], [[Over-the-Counter (OTC)]], [[Electronic Markets]], [[Market makers]]
