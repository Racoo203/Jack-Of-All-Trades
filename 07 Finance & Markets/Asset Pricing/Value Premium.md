---
title: "Value Premium"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 8-9 - Asset Pricing Anomalies"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Lectures 8-9 slides; Fama & French (1992), The Cross-Section of Expected Stock Returns; Lakonishok, Shleifer & Vishny (1994); Asness, Moskowitz & Pedersen (2013)"
tags: [asset-pricing, anomalies, value]
---
## Definition
**Value** shares are cheap in relation to their fundamentals (high book-to-market, earnings/price, dividends/price or cash flow/price), and **growth** shares are expensive. The **value premium** is the average return of buying the first and selling the second. Beta does not explain it.
$$
BM=\frac{\text{book equity}}{\text{market equity}} .
$$

## Properties
### Using only what was known
Accounts are published months after closing. With the convention of Fama and French, the book value of the financial year ending in calendar year $t$, divided by the market value of December of $t$, is used from **July of $t+1$ to June of $t+2$**. Using it before would be *look-ahead bias*.

> [!warning] Course deck
> The slides give the period as June to May. The portfolios are formed at the end of June, so the first return that is used is that of July.

As $BM$ is very asymmetric, its logarithm is used in regressions.

### Fama and French (1992)
Size and book-to-market together explain the variation of the averages that is associated with beta, size, leverage and earnings/price. Separating beta from size, the relation of beta with returns is flat. From this came the [[Fama-French Three-Factor Model]].

### Explanation by risk
- High $BM$ indicates companies in difficulties, which suffer more in recessions.
- The value portfolio moves more with consumption in bad times (Lettau and Ludvigson).
- Companies with much installed capital cannot reduce it when demand falls (Zhang).

### Explanation by errors
Lakonishok, Shleifer and Vishny: investors extrapolate. They believe that what grew will keep growing, pay too much for the *glamour* shares and too little for the forgotten ones. The premium is the correction. They find little evidence that value is riskier: it does not lose systematically more in recessions.

### Where it is stronger
In small companies, and it is weak among the largest (Israel and Moskowitz). It also exists in other countries and in currencies, bonds and commodities.

### With momentum
Value and momentum are **negatively** correlated: a share that has fallen becomes cheap and is a loser. Combining them gives a greater [[Sharpe ratio]] than each separately (Asness, Moskowitz and Pedersen).

### It is not constant
The premium was weak or negative for years after 2007.

## Examples
**The calculation.** A company closes its accounts in September 2023 with book equity of 400 million, and at the end of December 2023 is worth 1,000 million: $BM=0.4$. It is used from July 2024 to June 2025, although in that time the price changes.

**Combining.** Two strategies with premium 5 %, deviation 12 % and correlation $-0.5$: Sharpe ratio $0.42$ each. Half and half: deviation $12\sqrt{\frac{1-0.5}2}=6\%$ and Sharpe $0.83$.

## See also
[[Fama-French Three-Factor Model]], [[Asset Pricing Anomalies]], [[Momentum Effect]], [[Limits of Arbitrage]], [[Prospect Theory]], [[Consumption CAPM]]
