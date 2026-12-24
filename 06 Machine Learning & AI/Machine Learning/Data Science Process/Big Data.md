---
title: "Big Data"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 1 - Introduction to Big Data and Data Analytics"
unit: "Data Science Process"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 1 slides and revision deck; European Banking Authority, Report on Big Data and Advanced Analytics (2020)"
tags: [big-data-in-finance, data-science-process, big-data, data]
---
## Definition
**Big data** refers to large volumes of different types of data, produced at high speed from many sources and processed, often in real time, with powerful computing tools. It is usually described by the **3 Vs**, extended to **5 Vs**:

| V | Meaning | Example in finance |
|---|---|---|
| Volume | amount of data | every order and cancellation on an exchange |
| Variety | many types and sources | prices, news, satellite images |
| Velocity | speed of arrival and processing | quotes that change in microseconds |
| Veracity | consistency and accuracy | fake posts, wrong time stamps |
| Value | usefulness for a decision | does it improve a forecast after costs? |

## Properties
### Structure
Big data mixes structured, semi-structured and unstructured data ([[Types of Data]]). Much of what is new in finance is unstructured: text, sound and images.

### Two shapes of "big"
- **Tall** ($n$ large): many observations, such as [[Tick Data]]. Standard errors become tiny, and almost any difference is statistically significant. The economic size of the effect matters more than the p-value.
- **Wide** ($p$ large, perhaps $p>n$): many predictors. Least squares overfits or has no unique solution, so [[Regularization]] (for example the lasso) or dimension reduction is needed.

### More data does not remove bias
<!-- ADDED: canonical, not in source notes -->
If a sample mean has bias $b$ and variance $\sigma^2/n$, its mean squared error is $b^2+\sigma^2/n\to b^2$. Users of one social network are not a random sample of investors, and collecting ten times more posts does not change this ([[Sampling Techniques]]).

### Spurious findings
With many variables some correlate with returns by chance. Among 100 independent useless predictors, five are expected to be significant at 5%. Out-of-sample tests in time order are essential ([[Time Series Cross-Validation]]).

### Uses and concerns in finance
- **Uses**: credit scoring ([[Fintech Lending]]), fraud detection, trading signals ([[Alpha signal]]), risk forecasting, supervision and policy analysis.
- **Concerns**: privacy and discrimination ([[Data Ethics and Privacy]]), models that cannot be explained, unequal access to data ([[Alternative Data]]).

## Examples
A small bias dominates: with $\sigma=1$ and $b=0.05$, a biased sample of $n=1{,}000{,}000$ has root mean squared error $\sqrt{0.0025+10^{-6}}=0.050$. A random sample of only $n=400$ has $1/\sqrt{400}=0.050$. The million biased observations are worth 400 good ones.

## See also
[[Types of Data]], [[Alternative Data]], [[Regularization]], [[Supervised Learning]], [[Unsupervised Learning]], [[Descriptive, Predictive and Prescriptive Analytics]]
