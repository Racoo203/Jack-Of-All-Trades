---
title: "Information Demand"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 6 - Unstructured and Semi-Structured Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 6 slides and Lecture 2 readings; Da, Engelberg and Gao (2011), In search of attention; Drake, Roulstone and Thornock (2012); Vlastakis and Markellos (2012); Preis, Moat and Stanley (2013)"
tags: [big-data-in-finance, financial-markets, attention, alternative-data]
---
## Definition
**Information demand** (or investor attention) is how actively investors look for information about an asset or the market. It differs from [[Investor Sentiment]]: demand measures *how much* they are looking, and sentiment measures *what they feel*. The usual measure is the volume of internet searches, mainly from Google.

## Properties
### Measuring abnormal attention
Search volume is reported as an index relative to its own maximum, so levels are not comparable between terms. Da, Engelberg and Gao use the **abnormal search volume index**
$$\mathrm{ASVI}_t=\ln\mathrm{SVI}_t-\ln\operatorname{median}(\mathrm{SVI}_{t-1},\dots,\mathrm{SVI}_{t-8}),$$
in weeks. They search by ticker, because people who type a ticker are more likely to be interested in the shares than in the products.

### Evidence covered in the course
| Outcome | Finding when attention rises | Source |
|---|---|---|
| Prices | rise in the short run, then partly reverse | Da et al. (2011) |
| First-day return of a new listing | higher | Da et al. (2011) |
| Earnings announcements | searches surge around them; more of the news is in the price beforehand | Drake et al. (2012) |
| Volatility and trading volume | higher | Vlastakis and Markellos (2012) |
| Exchange rate volatility | higher | Kita and Wang (2012) |

### Why prices rise first and fall later
Individual investors can buy any stock but usually sell only what they own. Attention therefore produces more buyers than sellers. This pressure is temporary, and prices return as it fades. The pattern contradicts a strict reading of the [[Efficient Market Hypothesis]].

### Cautions
- Correlation with volatility goes both ways: large price moves also cause searches.
- A term chosen *after* seeing the results overstates the effect. Preis and co-authors tested 98 search terms as trading signals. The best one ("debt") looks impressive partly because it is the best of 98.
- The index is built from a sample and is rescaled when the period changes.

## Examples
A ticker has a median index of 20 over the last eight weeks and 50 this week: $\mathrm{ASVI}=\ln(50/20)=0.916$. If the index had been 200 and is now 500 the result is the same, so the measure is free of scale.

## See also
[[Investor Sentiment]], [[Alternative Data]], [[Stock Return Predictability]], [[Efficient Market Hypothesis]], [[Volatility (Financial)]]
