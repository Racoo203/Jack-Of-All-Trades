---
title: "Request for Quote (RFQ)"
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
tags: [big-data-in-finance, market-microstructure, dealer-markets, trading]
---
## Definition
A **request for quote (RFQ)** is a trading protocol in which a client asks one or more dealers for a price for a stated instrument, direction and size. Each dealer replies with a firm price that is valid for a short time. The client trades with the best one or does not trade.

## Properties
### Steps
1. The client selects the instrument, side, size and dealers.
2. The dealers answer within a time limit, without seeing each other's quotes.
3. The client accepts the best quote or lets all of them expire.
4. The dealers learn the outcome. The winner usually also learns the [[Cover price]].

### How many dealers to ask
More dealers mean more competition and a better price. They also mean **information leakage**: every dealer who loses now knows that someone wants to trade, and may hedge ahead of the winner. The winner anticipates this and quotes less aggressively. For large trades it can be best to ask only a few dealers.

<!-- ADDED: canonical, not in source notes -->
### The dealer's problem
A dealer who values the bond at $v$ and offers to buy at price $x$ earns $v-x$ if they win. If $F(x)$ is the probability that every other quote is below $x$, they solve
$$\max_x\,(v-x)F(x)\quad\Longrightarrow\quad v-x=\frac{F(x)}{F'(x)}.$$
This is a first-price auction: the dealer shades the quote below their value. Suppose each of $n-1$ rivals bids as if values were uniform on $[0,1]$, with bids proportional to values. The equilibrium bid is then $x=\frac{n-1}{n}v$, so the margin $v/n$ shrinks as more dealers are asked.

## Examples
A client wants to sell £2 million of a bond and asks four dealers, who bid 99.95, 99.93, 99.90 and one declines. The client sells at 99.95. Compared with asking only the third dealer they gain $0.05\%$ of £2 million, which is £1,000.

## See also
[[Multi-dealer-to-client (MD2C)]], [[Cover price]], [[Over-the-Counter (OTC)]], [[Market makers]], [[Adverse selection]]
