---
title: "GJR-GARCH Model"
domain: "Stochastic Processes"
course: "Time Series Analysis"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 4 - Risk and Uncertainty"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 4 R script and FTSE 100 data (2000-2021); Glosten, Jagannathan and Runkle (1993)"
tags: [big-data-in-finance, time-series-analysis, time-series, volatility]
---
## Definition
The **GJR-GARCH** model extends the [[GARCH Model]] so that negative shocks can raise the variance more than positive shocks of the same size:
$$\sigma_t^2=\omega+\left(\alpha+\gamma\,\mathbf 1\{\varepsilon_{t-1}<0\}\right)\varepsilon_{t-1}^2+\beta\sigma_{t-1}^2.$$
A sufficient condition for positive variance is $\omega>0$, $\alpha\ge0$, $\alpha+\gamma\ge0$, $\beta\ge0$.

## Properties
### The leverage effect
For stock indices $\gamma>0$: bad news raises volatility more than good news. One explanation is that a fall in the share price raises the ratio of debt to equity, which makes the share riskier. Another is that higher expected volatility lowers the price today. Plain GARCH uses only $\varepsilon_{t-1}^2$ and cannot see the sign.

### Unconditional variance
If $z_t$ is symmetric, half of the shocks are negative, so $E[\mathbf 1\{\varepsilon<0\}\varepsilon^2]=\tfrac12\bar\sigma^2$ and
$$\bar\sigma^2=\frac{\omega}{1-\alpha-\beta-\gamma/2},\qquad\text{provided }\alpha+\beta+\tfrac\gamma2<1.$$

### News impact curve
Fix $\sigma_{t-1}^2=\bar\sigma^2$ and plot $\sigma_t^2$ against $\varepsilon_{t-1}$. For GARCH this is a symmetric parabola. For GJR the left branch has slope coefficient $\alpha+\gamma$ and the right one $\alpha$.

### Testing the asymmetry
$H_0:\gamma=0$ is a [[Likelihood Ratio Test]] with one degree of freedom.

> [!warning] Two errors in the lecture's R script
> The script codes the indicator as `(e[i-1]^2 < 0.0)`. A square is never negative, so the term is always zero, $\gamma$ does not affect the likelihood, and the fitted model is plain GARCH. The condition should be `e[i-1] < 0`. The script also uses $\gamma$ instead of $\gamma/2$ in the unconditional variance.

## Examples
FTSE 100 daily returns in percent, 2000-2021, with the indicator corrected (normal likelihood, re-computed in Python):
$$\hat\omega=0.023,\quad\hat\alpha=0.000,\quad\hat\gamma=0.168,\quad\hat\beta=0.892,\quad\ell=-7420.1.$$
Against GARCH(1,1) with $\ell=-7519.3$, $LR=198.4$: the asymmetry is very strong. The estimate $\hat\alpha=0$ is on the boundary: after a positive return the variance receives no increase at all. The persistence is $0.892+0.084=0.976$.

## See also
[[GARCH Model]], [[Realized Volatility]], [[Likelihood Ratio Test]], [[Volatility (Financial)]], [[Stochastic volatility]]
