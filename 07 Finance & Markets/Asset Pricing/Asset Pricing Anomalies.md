---
title: "Asset Pricing Anomalies"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 8-9 - Asset Pricing Anomalies"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 4 slides and Lectures 8-9; Fama & French (1992); Israel & Moskowitz (2013); Banz (1981); Ang et al. (2006)"
tags: [asset-pricing, anomalies]
---
## Definition
An **anomaly** is a pattern in average returns that the asset pricing model, usually the [[CAPM]], does not explain: a portfolio formed with information known in advance has $\alpha\ne0$.

## Properties
### The main ones
| Anomaly | High average returns | Reference |
|---|---|---|
| Size | small companies | Banz (1981) |
| Value | high book-to-market ([[Value Premium]]) | Fama and French (1992) |
| [[Momentum Effect]] | winners of the last year | Jegadeesh and Titman (1993) |
| Reversal | losers of the last month, or of 3 to 5 years | Jegadeesh (1990); De Bondt and Thaler (1985) |
| Profitability | high gross profit over assets | Novy-Marx |
| Investment | low asset growth | Cooper, Gulen and Schill (2008) |
| Idiosyncratic volatility | **low** volatility | Ang et al. (2006) |

And beta itself: the empirical [[Security market line]] is too flat.

### Size
It is measured by $\ln(\text{price}\times\text{shares})$, at the end of June, and kept for a year. Its premium is debated: it weakens after 1980, and comes largely from tiny and illiquid companies.

### Joint hypothesis
Every test is of the efficiency of the market **and** of the model of expected returns. An alpha may mean that prices are wrong or that a risk factor is missing ([[Efficient Market Hypothesis]]).

### Three explanations
1. **Risk**: the portfolio loses in bad times, and the premium is its compensation ([[Stochastic Discount Factor]]).
2. **Errors of investors**, together with [[Limits of Arbitrage]]. Evidence: many anomalies come from the short leg (overvalued shares, difficult to sell short), and are stronger after periods of high [[Investor Sentiment]].
3. **Data mining**: with many variables tried, some work by chance.

### Do they last?
Several weaken after being published (Schwert, 2003; McLean and Pontiff study 97). It is what is expected both if they were chance and if traders exploit them. Israel and Moskowitz, with 86 years of data, find that the long part gives almost all the premium of size, about 60 % of that of value and half of that of momentum.

### The factor zoo
Cochrane's name for the hundreds of factors proposed. With so many tests, $t>2$ is too little: with 100 useless factors one expects 5 "significant" at 5 %. Harvey, Liu and Zhu propose $t>3$. To select, lasso and ridge are used ([[Regularization]]), principal components, and trees or neural networks ([[Stock Return Predictability]]).

### Costs
The premium is before trading costs. It falls most in those with much turnover and small companies ([[Transaction costs]], [[Market Liquidity]]).

## Examples
**The size effect** (course). Banz forms two portfolios with the same beta and different size. The small one earns 1.48 % a month more, and in the regression size has $t=-2.92$. If the CAPM were true, the two would earn the same.

**Chance.** With 100 independent factors without premium, the probability that at least one has $\lvert t\rvert>2$ (4.6 % each) is $1-0.954^{100}=99\%$. With $\lvert t\rvert>3$ (0.27 %), 24 %.

## See also
[[CAPM]], [[Value Premium]], [[Momentum Effect]], [[Portfolio Sorting]], [[Fama-French Three-Factor Model]], [[Limits of Arbitrage]], [[Investor Sentiment]]
