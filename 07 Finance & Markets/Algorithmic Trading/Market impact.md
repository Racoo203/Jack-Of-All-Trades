---
title: "Market impact"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Almgren and Chriss (2001); Hambly, Xu and Yang (2023); Toth et al. (2011), Anomalous price impact and the critical nature of liquidity in financial markets"
tags: [big-data-in-finance, algorithmic-trading, transaction-costs, trading]
---
## Definition
**Market impact** (or price impact) is the change in price caused by a trader's own order: buying pushes the price up, selling pushes it down, always against the trader. It is usually the largest component of [[Transaction costs]] for big orders.

## Properties
### Temporary and permanent impact
- **Temporary**: the order uses up the available depth, and the price recovers as the book refills. Only the order itself pays it.
- **Permanent**: the price does not return, because the trade revealed information or changed the balance of demand. It affects all the trader's later orders.

### Why it exists
1. *Mechanical*: a large [[Market buy|market order]] walks up the [[Limit Order Books (LOBs)|limit order book]].
2. *Informational*: others infer that the buyer may know something, so they revise their quotes ([[Adverse selection]]). In Kyle's model the price moves by $\lambda$ per unit of order flow ([[Informed traders]]).

### The square-root law
For a large order (*metaorder*) of size $Q$ split over time, a widely reported empirical fit is
$$I(Q)\approx Y\,\sigma_D\sqrt{\frac{Q}{V_D}},$$
with daily volatility $\sigma_D$, daily volume $V_D$ and a constant $Y$ of order 1. Impact is concave: doubling the order multiplies the price move by about 1.41, not 2. The total cost, size times impact, grows like $Q^{3/2}$. The linear impact in the [[Almgren-Chriss Model]] is a convenient simplification.

### Measuring it
The impact of a single order is not observed, because the price without the order is unknown. It is estimated as an average over many orders. A trader who buys when the price is already rising will overestimate it.

## Examples
A stock has $\sigma_D=2\%$ and trades 5 million shares per day. For an order of 200,000 shares (4% of volume) with $Y=1$, $I\approx2\%\sqrt{0.04}=0.40\%$. At a price of \$50 this is \$0.20 per share. An order of 800,000 shares moves the price by $0.80\%$: four times the size, twice the impact.

## See also
[[Optimal Execution]], [[Almgren-Chriss Model]], [[Transaction costs]], [[Implementation Shortfall]], [[Market Liquidity]], [[Order book dynamics]]
