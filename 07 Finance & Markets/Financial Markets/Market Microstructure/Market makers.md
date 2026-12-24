---
title: "Market makers"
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
source_ref: "BE367 Lectures 7-8 slides; Hambly, Xu and Yang (2023), Recent advances in reinforcement learning in finance; Avellaneda and Stoikov (2008)"
tags: [big-data-in-finance, market-microstructure, liquidity, market-making]
---
## Definition
A **market maker** provides liquidity by continuously quoting a price at which they will buy (bid) and a price at which they will sell (ask). They aim to earn the [[Spread, Ask & bid price|spread]] on many round trips, not to predict the direction of the price.

## Properties
### Profit and risk
If the market maker buys at $b$ and sells at $a$, the round trip earns $a-b$. Between the two trades they hold inventory $q$, and the total [[Profit and Loss (PnL)]] is the spread earned plus the change in value of the inventory. The risks are:
- **Inventory risk**: the price moves against the position before it is closed.
- **[[Adverse selection]]**: the counterparty knows more, so the price tends to move against the market maker just after the trade.

> [!warning] "Low risk"
> The slides list low risk as a feature of passive market making. This holds in calm markets with balanced order flow. In a one-sided market the quotes fill on one side only, inventory builds up, and the usual response is to withdraw. That response is what drained liquidity in the [[Flash Crash]].

<!-- ADDED: canonical, not in source notes -->
### Controlling inventory (Avellaneda and Stoikov)
For a market maker with risk aversion $\gamma$, inventory $q$, mid-price $s$, volatility $\sigma$ and time to close $T-t$, the model gives the **reservation price**
$$r=s-q\,\gamma\sigma^2(T-t).$$
A market maker who is long ($q>0$) shifts both quotes down, to sell more easily and buy less. If the arrival rate of orders at distance $\delta$ is $Ae^{-k\delta}$, the total spread around $r$ is approximately
$$\delta^a+\delta^b=\gamma\sigma^2(T-t)+\frac2\gamma\ln\!\left(1+\frac{\gamma}{k}\right).$$

### Who does it
Dealers in [[Over-the-Counter (OTC)|over-the-counter]] markets, designated market makers on some exchanges (with quoting obligations), and firms engaged in [[High-frequency trading]] without any obligation.

## Examples
A firm quotes \$100.00 to buy and \$100.05 to sell. Buying and then selling 100 shares earns \$5.00. If the mid-price falls to \$99.90 before the sale and the firm closes at the new bid \$99.875, it loses $100(100.00-99.875)=\$12.50$, more than the spread on two round trips.

With $s=100$, $\sigma=2$ per day, $T-t=1$ day, $\gamma=0.1$ and $q=5$, the reservation price is $100-5(0.1)(4)=98$.

## See also
[[Spread, Ask & bid price]], [[Adverse selection]], [[High-frequency trading]], [[Limit Order Books (LOBs)]], [[Automated Market Maker]], [[Market Liquidity]]
