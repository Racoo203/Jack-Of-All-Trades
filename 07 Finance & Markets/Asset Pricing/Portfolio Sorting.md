---
title: "Portfolio Sorting"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Lectures 6-7 - Empirical Methods in Asset Pricing"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Lectures 6-7 slides; Bali, Engle & Murray, Empirical Asset Pricing, ch. 5"
tags: [asset-pricing, empirical-methods]
---
## Definition
**Portfolio sorting** tests whether a characteristic $X$ (size, beta, book-to-market) predicts returns *between* assets:
1. each period, order the assets by $X$ and divide them into groups by percentiles;
2. calculate the return of each group in the **following** period;
3. average over time, and test whether the difference between the last and the first group, the **spread portfolio**, is zero.

The spread portfolio buys one extreme and sells the other. It costs nothing and cancels part of what is common to both.

## Properties
### Inference
There is one series of $T$ spread returns. The statistic is $t=\frac{\bar d}{\operatorname{se}(\bar d)}$, with Newey-West errors if the holding periods overlap or there is autocorrelation. Errors between shares in the same month are not a problem, because each month is one datum.

### How many groups
$N_p$ groups need $N_p-1$ breakpoints. More groups give more dispersion of $X$ between extremes, but each has fewer shares and its mean more noise. It is common to use 5 or 10, and breakpoints of the large exchange (NYSE) so that tiny companies do not fill the extremes.

### Equal or value weights
| | Describes | Problem |
|---|---|---|
| Equal | the average share | dominated by small companies, which are expensive to trade |
| Value | what an investor would obtain | a few giants may decide it |

If an effect appears only with equal weights, it is in the small companies.

### Two variables
- **Independent**: breakpoints of $X_1$ and of $X_2$ separately, and intersect. The order does not matter. If $X_1$ and $X_2$ are correlated, some cells are almost empty.
- **Dependent**: first $X_1$, and *within* each group, sort by $X_2$. $X_1$ is only the control, and the order matters.

In both, the effect of $X_2$ is examined within each group of $X_1$, and averaged. The **difference in differences** says whether it is different between the extremes of $X_1$.

### Advantages and limits
It assumes no functional form, and shows whether the relation is monotonic. But it allows only one or two controls, and loses the information within the groups. For more variables: [[Fama-MacBeth Regression]].

### The spread may be payment for risk
That is why the alpha of the spread portfolio against a factor model is also reported ([[Fama-French Three-Factor Model]]).

## Examples
**The control changes the conclusion.** Simulated: small companies have a high beta, and only size is rewarded. Sorting by beta seems to find a premium. Sorting first by size, it disappears.

```python
import numpy as np
rng = np.random.default_rng(0); T, N = 480, 1000
diff = []
for t in range(T):
    size = rng.normal(0, 1, N); beta = 1 - .3*size + rng.normal(0, .4, N)     # small stocks have high beta
    r = 1 - .5*size + beta*rng.normal(0, 3) + rng.normal(0, 10, N)            # only size is rewarded
    hi, lo = beta >= np.quantile(beta, .8), beta <= np.quantile(beta, .2)
    uni = r[hi].mean() - r[lo].mean()
    q = np.searchsorted(np.quantile(size, [.2, .4, .6, .8]), size)            # first sort: size
    dep = []
    for k in range(5):                                                        # second sort inside each: beta
        b, x = beta[q == k], r[q == k]
        dep.append(x[b >= np.quantile(b, .8)].mean() - x[b <= np.quantile(b, .2)].mean())
    diff.append((uni, np.mean(dep)))
d = np.array(diff); print(d.mean(0).round(2), (d.mean(0) / d.std(0, ddof=1) * T**.5).round(1))
# [0.87 0.15] [4.5 0.9]
```

The columns are the univariate spread of beta and the one controlled for size (mean and $t$).

In the data of the course (United States), the opposite question gives the size effect: controlling for beta, large companies return significantly less than small ones, above all among low betas. Beta has no significant relation with returns after controlling for size.

## See also
[[Fama-MacBeth Regression]], [[Asset Pricing Anomalies]], [[Fama-French Three-Factor Model]], [[Beta (CAPM)]], [[Two-Sample t-Test]]
