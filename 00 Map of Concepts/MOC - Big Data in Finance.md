---
subject: Big Data in Finance
type: MOC
exam_date: 2026-05-19
status: seeding
confidence: 1
tags:
  - moc
  - exam
  - big-data-in-finance
domain: Finance & Markets
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: BE367` in its frontmatter (plus `course_name`, and `course_unit` where the course had chapters), so this page is the course index. Concept folders holding its notes:

- `07 Finance & Markets/Financial Markets/` (25, of which 22 in Market Microstructure)
- `07 Finance & Markets/Algorithmic Trading/` (11)
- `07 Finance & Markets/Digital Assets/` (10)
- `07 Finance & Markets/Credit Risk/` (2) and `Asset Pricing/` (1)
- `03 Stochastic Processes/Time Series Analysis/` (6)
- `06 Machine Learning & AI/Machine Learning/` (2) and `09 Computer Science & Data Engineering/Python for Data Science/` (1)

```base
views:
  - type: table
    name: "BE367 notes"
    filters:
      and:
        - 'note.course_code == "BE367"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

The course asks how large and new kinds of data change finance. Part A (Lectures 1-5) is about **methods**: what [[Big Data]] is, how to select predictors, how to test a forecast honestly, and how to model risk with daily and intraday data. Part B (Lectures 6-10) is about **markets**: what text and search data say about investors, how prices form in the order book at high speed, how blockchains replace the bookkeeper, and why lending is a problem of information.

Two ideas return throughout. The first is *out-of-sample evidence*: with many predictors and noisy returns, a good fit proves little. The second is *asymmetric information*: [[Adverse selection]] explains the bid-ask spread, the losses of depositors in a decentralised exchange, and credit rationing.

---

## Concept map

### Part A: data and methods
- [[Big Data]]: 5 Vs; tall or wide data; bias does not shrink with $n$.
- [[Types of Data]], [[Supervised Learning]], [[Unsupervised Learning]], [[Regularization]] (lasso): from other courses.
- [[Stock Return Predictability]]: $R^2_{OS}$ against the historical mean; compare it with $S^2$.
- [[Time Series Cross-Validation]], [[Forecast Accuracy Measures]]: fixed, recursive and rolling schemes.
- [[Diebold-Mariano Test]]: $DM=\bar d/\sqrt{\hat V/n}$.
- [[Model Confidence Set]]: the set that contains the best model with probability $1-\alpha$.
- [[GARCH Model]]: $\sigma_t^2=\omega+\alpha\varepsilon_{t-1}^2+\beta\sigma_{t-1}^2$; [[GJR-GARCH Model]] adds asymmetry.
- [[Realized Volatility]]: $RV_t=\sum_ir_{t,i}^2$; [[HAR Model]] forecasts it from daily, weekly and monthly averages.
- [[Neural Networks]], [[Recurrent Neural Networks]], [[Long Short-Term Memory]], [[Gated Recurrent Units]]: from other courses.

### Lecture 6: unstructured data
- [[Alternative Data]], [[Information Demand]] (how much investors look), [[Investor Sentiment]] (what they feel).
- [[Textual Sentiment Analysis]], [[Web Scraping]].

### Lectures 7-8: high-frequency finance
- Functions of markets: [[Market Liquidity]], [[Price Discovery]].
- Structure: [[Electronic Markets]], [[Over-the-Counter (OTC)]], [[Limit Order Books (LOBs)]], [[Price-time priority rule]], [[Tick Data]].
- Orders and prices: [[Market buy]], [[Limit buy & sell]], [[Spread, Ask & bid price]], [[Order book dynamics]].
- Participants: [[Market makers]], [[Informed traders]], [[Fundamental traders]], [[High-frequency trading]].
- Problems and rules: [[Adverse selection]], [[Market Manipulation]], [[Flash Crash]], [[Regulation of High-Frequency Trading]].

### Dealer markets and execution (not in the slides)
- [[Request for Quote (RFQ)]], [[Multi-dealer-to-client (MD2C)]], [[Cover price]].
- [[Optimal Execution]], [[Almgren-Chriss Model]], [[Market impact]], [[Transaction costs]], [[Implementation Shortfall]].
- [[Time-Weighted Average Price (TWAP)]], [[Volume-Weighted Average Price (VWAP)]], [[Submit and Leave policy (SNL)]].
- [[Alpha signal]], [[Profit and Loss (PnL)]], [[Reinforcement learning for trading]].

### Lecture 9: blockchain
- [[Blockchain]], [[Proof of Work]], [[Proof of Stake]], [[Bitcoin]].
- [[Stablecoin]], [[Central Bank Digital Currency]].
- [[Smart Contract]], [[Decentralized Finance]], [[Automated Market Maker]] ($xy=k$), [[Tokenization]].

### Lecture 10: lending
- [[Adverse selection]] (before the loan), [[Moral Hazard]] (after the loan), [[Fintech Lending]].

---

## Key dependency chains

```text
Tick Data -> Realized Volatility -> HAR Model ----+
Returns -> GARCH -> GJR-GARCH --------------------+-> Diebold-Mariano -> Model Confidence Set

Limit / market orders -> Limit order book -> Spread -> Liquidity
                              |                ^
                              |                +-- Adverse selection <- Informed traders
                              +-> Market impact -> Optimal Execution -> Almgren-Chriss

Digital signature + hash -> Blockchain -> Smart Contract -> DeFi -> Automated Market Maker
```

---

## Exam focus
Open-book essay exam, one question from each part. Build arguments that have a definition, a mechanism, evidence and a limitation.
- Effects of high-frequency trading on liquidity, price discovery and volatility, and whether regulation helps.
- Information demand and sentiment: measures, evidence, limits.
- Forecast evaluation: why in-sample fit is not enough.
- Volatility models: what each extension adds.
- Blockchain applications: which problem is solved, and which intermediary remains.
- Lending as an information problem, and what data can and cannot fix.

---

## Open questions
- [ ] Were the dealer-market and execution topics taught? They are not in the slides; their names match the survey by Hambly, Xu and Yang (2023). If not taught, remove `course_code` from those notes.
- [ ] The Lecture 4 R script has an indicator that is always false in GJR-GARCH; see [[GJR-GARCH Model]].
- [ ] A slide says that the Tokyo Stock Exchange introduced a minimum resting time for orders. No source was found, so it was left out.
- [ ] Lecture 10 is programming in the slides and lending in the revision deck; both are covered.
- [ ] Course papers were used through the slides and general knowledge, not read in full.
