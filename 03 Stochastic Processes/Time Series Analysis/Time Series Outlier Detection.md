---
title: "Time Series Outlier Detection"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 7 - Atipicos, ARIMA, SARIMA y AIC-BIC"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-07 slides, notebook N4, propuesta section 7"
tags: [models-tda, time-series, anomaly-detection]
---

## Definition
An **outlier** in a [[Time Series|time series]] is an observation, or a run of observations, inconsistent with the rest of the series' dynamics. Three standard types:
- **Additive outlier** (AO): a single point is off, and the series then continues as before (a data-entry error, a one-day event).
- **Level shift** (LS): the level moves permanently from some time on.
- **Innovational outlier** (IO): a shock enters through the innovation $\varepsilon_t$ and propagates through the model's dynamics, decaying as an [[ARMA Process|ARMA]] impulse response.

**Robust residual rule (course method).** Decompose the series with robust STL ([[Time Series - Trend and Seasonal Decomposition]]), take the remainder $r_t$, and compute the modified z-score
$$
z_t=\frac{0.6745\,\big(r_t-\operatorname{median}(r)\big)}{\operatorname{MAD}(r)},\qquad \operatorname{MAD}(r)=\operatorname{median}\lvert r_t-\operatorname{median}(r)\rvert .
$$
Flag $t$ as an outlier when $\lvert z_t\rvert>3.5$.

## Properties
### Why the residual, and why robust statistics
Detection on the raw series confuses seasonal peaks and trend with anomalies, so it is done on the remainder after trend and seasonality are removed. The mean and standard deviation are themselves pulled by outliers (masking); the median and MAD have breakdown point 50%, so up to half the points can be contaminated before the scale estimate breaks down.

### Where 0.6745 comes from
<!-- ADDED: canonical, not in course sources -->
For $X\sim N(\mu,\sigma^2)$, $P(\lvert X-\mu\rvert\le c)=\tfrac12$ at $c=\Phi^{-1}(0.75)\,\sigma=0.6745\,\sigma$, so the population MAD equals $0.6745\,\sigma$. Hence $\operatorname{MAD}/0.6745$ estimates $\sigma$, and $z_t$ is on the same scale as an ordinary z-score under normality. The threshold $3.5$ is Iglewicz and Hoaglin's recommendation.

### What to do with a flagged point
Check the cause first: a real event is signal and should stay, possibly with an intervention dummy as exogenous regressor in a [[SARIMA Model|SARIMAX]] model. A recording error can be set to missing: state-space ARIMA estimation handles `NaN` directly, so no ad hoc imputation is needed. Deleting points from a time series breaks the regular time index.

## Examples
Remainder $r=(0.1,-0.3,0.2,0,4.0,-0.1,0.3,-0.2,0.1,-2.5)$: the median is $0.05$ and the MAD is $0.2$, so the modified z-scores are $(0.17,-1.18,0.51,-0.17,13.32,-0.51,0.84,-0.84,0.17,-8.60)$. Positions 5 and 10 are flagged. A plain z-score would be weaker here, because the two outliers inflate the standard deviation. In the course, two spikes of $\pm8$ ppm planted in the CO2 series are recovered this way.

## See also
[[Time Series - Trend and Seasonal Decomposition]], [[Regression Diagnostics - Outliers and Influential Observations]], [[SARIMA Model]], [[ARIMA Model]], [[KPSS Test]]
