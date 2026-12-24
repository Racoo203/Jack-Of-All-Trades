---
title: "Fama-French Three-Factor Model"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 5 (Arbitrage Pricing Theory)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 5 slides (APT) and computer lab; Fama & French (1993), Common risk factors in the returns on stocks and bonds"
tags: [mathematics-of-portfolios, asset-pricing, factor-models]
---
## Definition
The **three-factor model** adds size and value to the market:
$$
R_{it}-R_{Ft}=\alpha_i+b_i\,(R_{Mt}-R_{Ft})+s_i\,\mathrm{SMB}_t+h_i\,\mathrm{HML}_t+\varepsilon_{it}.
$$
- **SMB** (*small minus big*): return of the small companies minus that of the large ones.
- **HML** (*high minus low*): return of those with high book-to-market (value) minus those with low (growth).

*Book-to-market* is the accounting value of equity divided by its market value.

## Properties
### Construction of the factors
The shares are divided in two by size (S, B) and in three by book-to-market (L, 30 %; M, 40 %; H, 30 %), which gives 6 portfolios weighted by value. Then
$$
\mathrm{SMB}=\tfrac13(SL+SM+SH)-\tfrac13(BL+BM+BH),\qquad\mathrm{HML}=\tfrac12(SH+BH)-\tfrac12(SL+BL).
$$
Each is a zero-cost portfolio. By crossing the two criteria, SMB is almost free of value, and HML of size.

### Reading the coefficients
| | Positive | Negative |
|---|---|---|
| $s_i$ | behaves as a small company | as a large one |
| $h_i$ | behaves as value | as growth |

If the model is complete, $\alpha_i=0$ for every portfolio. In a fund, a CAPM alpha that disappears here was exposure to size or value, and not skill.

### Why there would be a premium
Two explanations are discussed. **Risk**: small companies and those with high book-to-market are more vulnerable in recessions. **Errors**: investors overpay for growth ([[Prospect Theory]]). The regression does not tell them apart.

> [!warning] Course deck
> A slide says that companies with *low* book-to-market are the riskier ones. That contradicts its own result, that those with *high* book-to-market have greater average returns.

### Extensions
<!-- ADDED: canonical, not in source notes -->
Carhart adds momentum (winners minus losers of the last year). Fama and French (2015) add profitability and investment. The value premium was weak in the years following 2007, so the averages of the past need not be repeated.

### Is it APT?
It is a [[Factor model]] with factors chosen for their empirical results, and [[Arbitrage Pricing Theory]] is one possible justification of the linear prices.

### Five factors
<!-- ADDED: canonical, not in source notes -->
The model of 2015 adds
$$
r_i\,\mathrm{RMW}_t+c_i\,\mathrm{CMA}_t ,
$$
*robust minus weak* (high against low profitability) and *conservative minus aggressive* (low against high investment). In their data HML becomes redundant: its average return is explained by the other four. Momentum is still not explained ([[Momentum Effect]]).

## Examples
**Simulated regression**: with a true $\alpha=0$, the method recovers the coefficients.

```python
import numpy as np
rng = np.random.default_rng(1); T = 600
F = rng.normal([.6, .2, .3], [4.5, 3, 3], (T, 3))        # Mkt-RF, SMB, HML, % per month
r = F @ [1.1, .6, -.3] + rng.normal(0, 2, T)
X = np.column_stack([np.ones(T), F])
b, *_ = np.linalg.lstsq(X, r, rcond=None); e = r - X @ b
se = np.sqrt(np.diag(np.linalg.inv(X.T @ X)) * (e @ e) / (T - 4))
print(b.round(2), (b / se).round(1))
# [ 0.06  1.1   0.62 -0.28] [  0.7  61.6  23.1 -10.8]   (coefficients, t statistics)
```

The share behaves as a small growth company with somewhat more market risk than the average.

## See also
[[Factor model]], [[CAPM]], [[Arbitrage Pricing Theory]], [[Multiple Linear Regression]], [[Efficient Market Hypothesis]], [[Value Premium]], [[Momentum Effect]], [[Portfolio Sorting]]
