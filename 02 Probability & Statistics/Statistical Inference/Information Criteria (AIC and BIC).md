---
title: "Information Criteria (AIC and BIC)"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 7 - Atipicos, ARIMA, SARIMA y AIC-BIC"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-07 slides, notebook N4, propuesta section 7"
tags: [models-tda, model-selection, likelihood]
---

## Definition
For a model with $k$ estimated parameters, maximised [[Likelihood function|likelihood]] $\hat L$ and sample size $n$, the **Akaike** and **Bayesian (Schwarz) information criteria** are
$$
\mathrm{AIC}=2k-2\ln\hat L,\qquad \mathrm{BIC}=k\ln n-2\ln\hat L .
$$
Both reward fit through $-2\ln\hat L$ and penalise complexity through the number of parameters. Among candidate models fitted to the **same data**, the one with the smallest criterion is preferred. Only differences between criteria matter, not their absolute values.

## Properties
### AIC versus BIC
The BIC penalty per parameter is $\ln n$, which exceeds AIC's $2$ as soon as $n\ge 8$, so BIC tends to choose smaller models. The two aim at different goals:
- **AIC** estimates expected out-of-sample predictive performance. It is asymptotically efficient for prediction but not consistent: with a true finite model among the candidates, it keeps a positive probability of overfitting.
- **BIC** is consistent: if the true model is among the candidates, BIC selects it with probability tending to 1.

<!-- ADDED: canonical, not in course sources -->
### Where AIC comes from
Let $g$ be the true density and $f(\cdot\mid\hat\theta)$ the fitted model. The expected Kullback-Leibler discrepancy differs from $-E\log f(Y\mid\hat\theta)$ only by a term that does not depend on the model. The in-sample log-likelihood $\ln\hat L$ overestimates the expected out-of-sample log-likelihood, because $\hat\theta$ was fitted to the same data; under regularity conditions the bias is approximately $k$. Correcting for it gives $-2(\ln\hat L-k)=\mathrm{AIC}$. For small samples the corrected $\mathrm{AIC_c}=\mathrm{AIC}+\frac{2k(k+1)}{n-k-1}$ is preferred.

<!-- ADDED: canonical, not in course sources -->
### Where BIC comes from
In a Bayesian comparison with equal prior model probabilities, a Laplace approximation of the marginal likelihood gives $-2\ln p(\text{data}\mid M)\approx -2\ln\hat L+k\ln n+O(1)$. Minimising BIC approximately maximises the posterior model probability.

### Rules of use
- Compare only models fitted to the same observations. In [[ARIMA Model|ARIMA]] modelling this means the same $d$ and $D$, because differencing changes the data on which the likelihood is computed; a log transform also changes it.
- Information criteria rank candidates; they do not check adequacy. Always pair them with residual diagnostics such as the [[Ljung-Box Test]].

## Examples
Airline passengers (log scale, last 24 months held out), seasonal part fixed at $(0,1,1)_{12}$ and $d=1$: $(0,1,1)$ has AIC $-389.0$ and BIC $-381.0$, $(1,1,0)$ has $-388.6$ and $-380.6$, and $(1,1,1)$ has $-387.3$ and $-376.6$. Both criteria pick $(0,1,1)$; the extra parameter of $(1,1,1)$ costs more under BIC ($\ln 120\approx 4.8$ per parameter) than under AIC (2).

## See also
[[Maximum Likelihood Estimate]], [[Likelihood function]], [[Likelihood Ratio Test]], [[ARIMA Model]], [[SARIMA Model]], [[Shannon entropy]]
