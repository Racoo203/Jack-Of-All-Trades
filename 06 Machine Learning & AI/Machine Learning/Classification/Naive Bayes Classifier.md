---
title: "Naive Bayes Classifier"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 3 - Modelacion y visualizacion"
unit: "Classification"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M3 slides (Class4 Classifiers: Naive Bayes, Gaussian NB); Manning, Raghavan and Schutze, Introduction to Information Retrieval ch. 13"
tags: [data-science-analysis, classification, probabilistic-models]
---

## Definition
The **naive Bayes classifier** applies [[Bayes' theorem]] with the "naive" assumption that the features are conditionally independent given the class:
$$
P(y=c\mid x_1,\dots,x_p)\ \propto\ P(y=c)\prod_{j=1}^{p}P(x_j\mid y=c),
$$
and predicts the class with the largest posterior. The variants differ in the model for $P(x_j\mid y)$:
- **Gaussian NB**: $x_j\mid y=c\sim\mathcal N(\mu_{jc},\sigma^2_{jc})$, for continuous features;
- **Multinomial NB**: word counts, for text;
- **Bernoulli NB**: binary presence or absence of features.

## Properties
### Why it works despite the false assumption
Features are rarely independent, so the probabilities NB outputs are often badly calibrated. Classification only needs the *largest* posterior to be on the correct class, though, and that ranking is often right even when the probabilities are wrong. NB also has few parameters to estimate, $O(pK)$, so it performs well with small training sets, which the course slides list as its main advantage.

### Estimation and Laplace smoothing
Priors and likelihoods are frequency estimates; for Gaussian NB they are means and variances per class. A word that never appears in class $c$ in training gets $P(x_j\mid c)=0$, which zeroes out the whole product. **Laplace (add-one) smoothing** avoids this:
$$
\hat P(w\mid c)=\frac{\text{count}(w,c)+1}{\sum_{w'}\text{count}(w',c)+\lvert V\rvert},
$$
where $V$ is the vocabulary. In practice, sums of logarithms replace the products to avoid numerical underflow.

### Generative versus discriminative
<!-- ADDED: canonical, not in course sources -->
NB models $P(x\mid y)P(y)$, the way the data are generated, while [[Logistic Regression]] models $P(y\mid x)$ directly. With little data NB often wins; with lots of data, logistic regression usually reaches the lower error.

## Examples
Spam filter with prior $P(\text{spam})=0.3$, and these word probabilities:

| Word | $P(\cdot\mid\text{spam})$ | $P(\cdot\mid\text{ham})$ |
|---|---|---|
| "free" | 0.6 | 0.05 |
| "meeting" | 0.1 | 0.4 |

- An email containing only "free": the scores are $0.3\cdot0.6=0.18$ for spam and $0.7\cdot0.05=0.035$ for ham, so $P(\text{spam}\mid\text{free})=0.18/0.215\approx0.84$.
- An email containing both words: $0.3\cdot0.6\cdot0.1=0.018$ against $0.7\cdot0.05\cdot0.4=0.014$, so $P(\text{spam})=0.018/0.032\approx0.56$. Spam still wins, narrowly.

## See also
[[Bayes' theorem]], [[Logistic Regression]], [[Normal distribution]], [[Classification Metrics]]
