---
title: "Spread, Ask & bid price"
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
source_ref: "BE367 Lectures 7-8 slides; Roll (1984), A simple implicit measure of the effective bid-ask spread"
tags: [big-data-in-finance, market-microstructure, liquidity, trading]
---
## Definition
The **bid** $b$ is the highest price at which someone is currently willing to buy, and the **ask** (or offer) $a$ is the lowest price at which someone is willing to sell. The **bid-ask spread** is $a-b$, and the **mid-price** is $m=\tfrac12(a+b)$. The spread is the most common measure of [[Market Liquidity]].

## Properties
### Measures of the spread
- **Quoted spread**: $a-b$; relative version $(a-b)/m$, usually in basis points.
- **Effective spread**: $2\lvert p-m\rvert$ for a trade at price $p$. It captures orders that walk the book or that trade inside the quotes.
- **Realized spread**: $2D(p-m_{t+\Delta})$, with $D=+1$ for a buy and $-1$ for a sell. It is what the liquidity provider keeps after the price has moved for $\Delta$ units of time. Effective minus realized spread is the price impact.

### Why there is a spread
Three costs are borne by whoever quotes both sides (see [[Market makers]]):
1. **Order processing**: fees, technology, staff.
2. **Inventory risk**: holding an unwanted position while the price moves.
3. **[[Adverse selection]]**: losing to better-informed traders.

<!-- ADDED: canonical, not in source notes -->
### Roll's estimator
Suppose the mid-price is a random walk $m_t=m_{t-1}+\varepsilon_t$ and trades occur at $p_t=m_t+\tfrac s2q_t$, where $q_t=\pm1$ with probability $\tfrac12$ each, independent over time and of $\varepsilon$. Then $\Delta p_t=\varepsilon_t+\tfrac s2(q_t-q_{t-1})$, so
$$\operatorname{Cov}(\Delta p_t,\Delta p_{t-1})=\frac{s^2}{4}\operatorname{Cov}(q_t-q_{t-1},\,q_{t-1}-q_{t-2})=-\frac{s^2}{4}\quad\Longrightarrow\quad s=2\sqrt{-\operatorname{Cov}(\Delta p_t,\Delta p_{t-1})}.$$
The spread can therefore be estimated from trade prices alone. The bouncing between bid and ask creates negative autocorrelation even when the true value is a random walk (**bid-ask bounce**).

## Examples
With bid \$50.10 and ask \$50.12 the spread is \$0.02, about $4$ basis points of the mid-price \$50.11. Buying and selling at once costs \$0.02 per share.

Simulating 200,000 trades with $s=0.10$ and $\varepsilon_t\sim N(0,0.02^2)$, Roll's estimator returns $0.0998$.

## See also
[[Limit Order Books (LOBs)]], [[Market Liquidity]], [[Market makers]], [[Adverse selection]], [[Transaction costs]], [[Autocorrelation Function]]
