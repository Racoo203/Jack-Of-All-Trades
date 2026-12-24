---
title: "Investor Sentiment"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 6 - Unstructured and Semi-Structured Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 6 slides; Tetlock (2007), Giving content to investor sentiment; Bollen, Mao and Zeng (2011); Baker and Wurgler (2007); SEC staff report on early 2021 market conditions (2021)"
tags: [big-data-in-finance, financial-markets, sentiment, behavioural-finance]
---
## Definition
**Investor sentiment** is the part of investors' beliefs about returns and risk that is not justified by the facts at hand: mood, fear, greed, overconfidence and herding. In data-driven finance it is often extracted from text ([[Textual Sentiment Analysis]]).

## Properties
### When sentiment can move prices
Two conditions are needed:
1. some investors trade on mood, and their errors are *correlated*, so they do not cancel out;
2. **limits to arbitrage** stop rational traders from correcting the price fully: short selling is costly, and mispricing can grow before it disappears.

Effects are therefore strongest for stocks that are hard to value and hard to short: small, young, volatile and unprofitable companies (Baker and Wurgler).

### Measures
- *Market-based*: implied volatility index, put-call ratio, closed-end fund discount.
- *Surveys* of investors.
- *Text-based*: news, social media, earnings calls.
- *Composite*: for example the Fear and Greed Index.

### Evidence covered in the course
- **Tetlock (2007)**: high pessimism in a daily newspaper column predicts lower prices the next day, followed by a reversal within about a week. The reversal suggests sentiment and not new information.
- **Bollen et al. (2011)**: some dimensions of public mood on Twitter are related to the Dow Jones index 3 to 4 days later. The sample is short and many combinations were tried, so the result should be read with caution.
- **Chen et al. (2014)**: a larger share of negative words in Seeking Alpha articles predicts lower returns and earnings surprises.

### Short squeeze: GameStop, January 2021
More shares had been sold short than were available for trading. Users of a Reddit forum promoted buying. The mechanism is a feedback loop: the price rises, short sellers lose without limit and must buy to close, and this raises the price again ([[Long and Short Positions]]). The price reached an intraday high of \$483 on 28 January. One large hedge fund lost about half of its assets that month.

> [!note] How much was the squeeze?
> The SEC staff report found that purchases to cover short positions were a small part of the buying volume. Continued buying by investors with a positive view sustained the high price for weeks.

### Sentiment index and the cross-section of returns
<!-- ADDED: from BE352 Asset Pricing -->
**Baker and Wurgler (2006)** build an index as the first principal component ([[Principal Component Analysis]]) of six proxies: the discount of closed-end funds (negative weight), turnover, number of new listings and their first-day return, the proportion of equity in new issues, and the dividend premium (negative weight).

Sentiment at the start of the year changes *which* companies do better afterwards:

| Sentiment | Later returns of small, young, volatile, unprofitable, extreme-growth or distressed companies |
|---|---|
| low | relatively high |
| high | relatively low |

**Stambaugh, Yu and Yuan (2012)**: the [[Asset Pricing Anomalies]] are stronger after high sentiment, and the difference comes from the *short* leg. It is what is expected if overvaluation is more difficult to correct than undervaluation ([[Limits of Arbitrage]]).

## Examples
A short seller sells 100 shares at \$20 and receives \$2,000. At \$120 they must pay \$12,000 to close, a loss of \$10,000, five times the initial proceeds. The most a short position can gain is \$2,000, if the price falls to zero.

## See also
[[Information Demand]], [[Textual Sentiment Analysis]], [[Alternative Data]], [[Efficient Market Hypothesis]], [[Long and Short Positions]], [[Limits of Arbitrage]], [[Asset Pricing Anomalies]]
