---
subject: Asset Pricing
type: MOC
course_code: BE352
domain: Finance & Markets
level: MSc
status: seeding
confidence: 0
tags:
  - moc
  - asset-pricing
---
## Where the notes live

The vault is filed by concept, not by course. The notes written for this course carry `course_code: BE352`. Many of its concepts (CAPM, beta, utility, risk aversion, risk-neutral pricing) already had a note from another course, and are linked below. Folders:

- `07 Finance & Markets/Asset Pricing/` (14)
- `07 Finance & Markets/Utility Theory/` (1)

```base
views:
  - type: table
    name: "BE352 notes"
    filters:
      and:
        - 'note.course_code == "BE352"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.status
      - note.course_unit
```

## Concept narrative

The whole course is one equation, $P=E[mX]$, seen from different sides. **Topics 1 and 2** derive it from people: someone who dislikes risk chooses how much to consume and where to invest, and the first-order condition says that each price is the expected payoff weighted by marginal utility. **Topic 3** obtains the same equation without people: if there is no arbitrage, positive state prices exist, and $m$ is the state price per unit of probability. **Topic 4** gives $m$ a specific form, first consumption and then the market, and obtains the CAPM.

**Lectures 6 to 9** take the models to the data. The methods (portfolio sorting, Fama-MacBeth, GRS) are different ways of asking whether the average returns that the model leaves unexplained are zero. They are not: size, value and momentum remain. The discussion of the last part is whether they are payment for a risk that the model lacks, errors that arbitrage cannot correct, or chance.

---

## Concept map

### Topic 1: expected utility and risk aversion
- [[Utility function]], [[Expected utility]]: axioms; the Allais paradox (not in the slides)
- [[Risk Aversion]]: $\pi\approx\frac12A(W)\sigma^2$; certainty equivalent
- [[Absolute Risk Aversion]], [[Relative Risk Aversion]]: CARA and CRRA
- [[Prospect Theory]]

### Topic 2: portfolio choice and state pricing
- [[Optimal Portfolio Choice under Expected Utility]]: $E[U'(\tilde W_1)(\tilde r-r_F)]=0$
- [[Consumption and Portfolio Choice]]: $U'(c_0)=\delta E[U'(\tilde c_1)(1+\tilde r_i)]$
- [[Stochastic Discount Factor]]: $P=E[mX]$

### Topic 3: linear pricing and arbitrage
- [[Arrow Securities and State Prices]]: $p=\alpha x$, $\alpha_s=\pi_sm_s$
- [[Law of One Price]]: some $\alpha$ exists
- [[Fundamental Theorem of Asset Pricing]]: no arbitrage $\iff\alpha\gg0$; unique $\iff$ complete
- [[No-arbitrage principle]], [[Complete and Incomplete Financial Markets]], [[Risk-neutral pricing]], [[Binomial option pricing model]]
- [[Limits of Arbitrage]]: why the mispricing may last

### Topic 4: the CAPM
- [[Consumption CAPM]]: $E[R]-R_F\propto-\operatorname{Cov}(U'(\tilde c_1),R)$
- [[CAPM]], [[Beta (CAPM)]], [[Security market line]], [[Zero-Beta CAPM]]

### Lectures 6-7: empirical methods
- [[Portfolio Sorting]]: characteristic today, return tomorrow, difference between extremes
- [[Fama-MacBeth Regression]]: one cross-section per month, and then the average
- [[GRS Test]]: are all the alphas zero together?
- [[Beta Estimation]]: windows, Scholes-Williams, Dimson
- [[Factor model]], [[Arbitrage Pricing Theory]], [[Fama-French Three-Factor Model]]

### Lectures 8-9: anomalies
- [[Asset Pricing Anomalies]]: size, profitability, investment, volatility; the factor zoo
- [[Value Premium]]: high book-to-market
- [[Momentum Effect]]: winners of the last year; crashes
- [[Investor Sentiment]], [[Market Liquidity]], [[Stock Return Predictability]], [[Efficient Market Hypothesis]]

---

## Key dependency chains

```
Utility function -> Risk aversion -> Portfolio choice -> Consumption choice --+
                                                                             +-> SDF: P = E[mX]
Payoff matrix -> Law of one price -> No arbitrage -> State prices -----------+
                                                                             |
                          Consumption CAPM <---------------------------------+
                                 |
                               CAPM -> Factor models
                                 |
        Beta estimation -> Sorting / Fama-MacBeth / GRS -> Anomalies -> risk, errors or chance?
```

---

## Exam focus

**Format of the past tests** (2 hours). 2022 and 2023: two of three questions of 50 marks. 2024: ten multiple-choice questions (20 marks) and two of three long questions of 40.

**High priority** (in several past tests):

- Allocation with logarithmic utility and two results ([[Optimal Portfolio Choice under Expected Utility]])
- From the prices of two or three states: risk-neutral probabilities, state prices and SDF; then price another payoff ([[Arrow Securities and State Prices]])
- Risk premium: exact and by Taylor, with the proof ([[Risk Aversion]])
- Meaning in words of the first-order conditions and of the SDF
- Derivation of the consumption CAPM, and why insurance has a negative premium ([[Consumption CAPM]])
- Definitions of arbitrage, Arrow security and complete market; limits of arbitrage

**Shortcut for two states**: $\hat\pi_u=\frac{(1+r_F)S-S_d}{S_u-S_d}$, then $\alpha=\hat\pi/(1+r_F)$, and $m=\alpha/\pi$. Check that $\sum\alpha_s=\frac1{1+r_F}$.

**Labs** (R, tidyverse): download prices, returns, summary statistics and charts for one share and for an index.

---

## Open questions

**Errors found in the course material** (the notes state the correct version):

- [ ] Topic 1: utility is called ordinal and later cardinal. That of von Neumann and Morgenstern is cardinal: unique up to positive affine transformations. Markowitz is also presented as an application of constant relative risk aversion, which it does not assume.
- [ ] Topic 3: "complete if and only if $x$ is invertible" holds only for square matrices; the condition is rank $S$ ([[Fundamental Theorem of Asset Pricing]]).
- [ ] Lectures 6-7: the variance of the Fama-MacBeth mean lacks a $\frac1T$; the test of pricing errors lacks the inverse of the covariance; Shanken's factor multiplies a term too many ([[Fama-MacBeth Regression]]).
- [ ] Lectures 8-9: $E(R)=\beta\lambda_m$ lacks $R_F$ ([[Stochastic Discount Factor]]); the holding period of size and book-to-market is July to June, and not June to May ([[Value Premium]]).
- [ ] Solutions of the past tests: premiums with rounding of intermediate steps (1,309 instead of 1,340; 0.22 instead of 0.20). Keep the decimals until the end.
- [ ] Tests 2023 and 2024: a rate of 3 % "per month" with a one-year step. Besides, the share has an expected return below the risk-free rate, so the SDF is *higher* in the good state. It is consistent, but only for an asset that works as insurance.

**Not ingested**: the research papers of the folder were read only in their abstract and main results, and Pennacchi's book only in the chapters that the slides cite, through the slides.
