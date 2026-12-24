---
title: "Alpha signal"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Grinold and Kahn, Active Portfolio Management (2e)"
tags: [big-data-in-finance, algorithmic-trading, prediction, trading]
---
## Definition
An **alpha signal** is a quantity known at time $t$ that helps to predict the future return of an asset *in excess of* what its exposure to risk factors explains. If $r_{i,t+1}=\alpha_{i,t}+\boldsymbol\beta_i^\top\mathbf f_{t+1}+\varepsilon_{i,t+1}$, a signal $s_{i,t}$ is useful if it is correlated with $\alpha_{i,t}$. In the [[CAPM]] or in a multi-factor model the expected alpha is zero.

## Properties
### Measures of quality
- **Information coefficient (IC)**: the correlation between the signal and the subsequent return, over assets or over time. Values of a few hundredths are typical for daily or monthly equity signals.
- **Breadth (BR)**: the number of independent bets per year.
- **Fundamental law of active management** (an approximation): $\mathrm{IR}\approx\mathrm{IC}\sqrt{\mathrm{BR}}$, where the information ratio IR is the mean active return divided by its standard deviation.
- **Decay**: how fast the predictive power falls with the horizon. A signal that decays in seconds requires speed, while one that lasts months does not.
- **Turnover**: how much trading it causes, and hence its [[Transaction costs]].

### Where signals come from
Past prices (momentum, reversal), company fundamentals, the order book ([[Order book dynamics]]), news and text ([[Textual Sentiment Analysis]]), search activity ([[Information Demand]]) and other [[Alternative Data]].

### Why most of them fail
- **Multiple testing**: with 100 useless signals tested at the 5% level, five look significant on average, and the probability of at least one is $1-0.95^{100}=99.4\%$ if the tests are independent.
- **Look-ahead bias**: using data that was not available at time $t$, for example revised figures.
- **Survivorship bias**: testing only on assets that still exist.
- **Crowding**: once known, a signal is traded away.

The defence is an out-of-sample test in time order ([[Time Series Cross-Validation]]), net of costs.

## Examples
A signal with $\mathrm{IC}=0.02$ applied to 500 stocks once a month gives at most $500\times12=6{,}000$ bets per year and $\mathrm{IR}\approx0.02\sqrt{6000}=1.55$. The bets on stocks in the same sector are correlated. If only 1,000 are effectively independent, $\mathrm{IR}\approx0.63$.

## See also
[[Transaction costs]], [[Factor model]], [[Stock Return Predictability]], [[Efficient Market Hypothesis]], [[Information Demand]], [[Sharpe ratio]], [[Momentum Effect]]
