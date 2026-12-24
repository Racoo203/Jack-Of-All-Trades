---
title: "Momentum Effect"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 8-9 - Asset Pricing Anomalies"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Lectures 8-9 slides; Jegadeesh & Titman (1993), Returns to Buying Winners and Selling Losers; Daniel & Moskowitz (2016), Momentum crashes"
tags: [asset-pricing, anomalies, momentum]
---
## Definition
The **momentum effect**: shares that have done well in the last 3 to 12 months continue to do better, on average, than those that have done badly, over the following 3 to 12. The strategy buys the past winners and sells the losers.

For month $t+1$, the usual signal is the return from $t-11$ to $t-1$, without month $t$:
$$
\mathrm{MOM}_{it}=\prod_{h=1}^{11}(1+R_{i,t-h})-1 .
$$

## Properties
### Why a month is skipped
At one month there is **reversal**: last month's losers go up (in part by the bounce between bid and ask prices). Including month $t$ would mix two opposite effects.

### Three horizons
| Past | Following | Effect |
|---|---|---|
| 1 month | 1 month | reversal |
| 3 to 12 months | 3 to 12 months | momentum |
| 3 to 5 years | 3 to 5 years | reversal (similar to the [[Value Premium]]) |

Part of the momentum gain is lost in the two years after the first.

### It is one of the most robust
It appears in large companies, other countries, currencies, bonds and commodities. Neither the CAPM nor the three-factor model explains it: momentum shares do not load on them in the right way. That is why Carhart added a fourth factor.

### Explanations
- **Slow reaction**: information enters prices little by little.
- **Delayed overreaction**: buyers who follow the trend push the price too far, and later it returns.
- **Risk**: of crashes, or of exposures that change over time.

### Crashes
The strategy has many small gains and few enormous losses: negative skewness. They occur when the market **rebounds after a fall with high volatility**. In March to May 2009, the decile of losers rose 163 % and that of winners 8 %.

The reason is the beta of each part. After a fall in the market, the losers are the shares of high beta, and the winners of low beta. The portfolio has a very **negative** beta just when the market rises. The losers behave like a call option on companies close to bankruptcy.

### Managing it
As volatility and the state of the market are known beforehand, the size of the position can be reduced: $w_t\propto\hat\mu_t/\hat\sigma_t^2$. Daniel and Moskowitz estimate that this approximately doubles the Sharpe ratio of the static strategy.

### Costs
It needs much turnover, and a good part of the gain may be in the short leg, where borrowing is expensive ([[Limits of Arbitrage]]).

### Momentum in time series
Another strategy: buy *each* asset if its own past return is positive, without comparing it with others.

## Examples
**The signal.** A share returned 2 % in each of the 11 months from $t-11$ to $t-1$, and $-10\%$ in month $t$. $\mathrm{MOM}=1.02^{11}-1=24.3\%$. The last fall does not count.

**A crash by beta.** After a fall, winners with beta 0.6 and losers with 2.2: the strategy has beta $-1.6$. If the market rises 20 % in a month, it loses about 32 % by this route alone.

## See also
[[Asset Pricing Anomalies]], [[Value Premium]], [[Portfolio Sorting]], [[Fama-French Three-Factor Model]], [[Alpha signal]], [[Transaction costs]], [[Efficient Market Hypothesis]]
