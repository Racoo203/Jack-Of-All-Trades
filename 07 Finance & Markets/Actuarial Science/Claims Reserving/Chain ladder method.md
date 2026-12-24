---
title: "Chain ladder method"
domain: "Finance & Markets"
course: "Actuarial Science"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 6 (Run-off Triangles)"
unit: "Claims Reserving"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 6 slides (Run-off triangles); problem sheet 7"
tags: [mathematics-of-portfolios, claims-reserving, actuarial]
---
## Definition
Claims take years to be settled. A **run-off triangle** has the accident year $i$ in rows, the development year $j$ in columns, and only the part $i+j\le n$ observed. With $C_{ij}$ the *cumulative* claims, the **chain ladder** method assumes that the development is proportionally the same in all the years:
$$
\hat f_j=\frac{\sum_{i=0}^{n-j-1}C_{i,j+1}}{\sum_{i=0}^{n-j-1}C_{ij}},\qquad\hat C_{i,n}=C_{i,n-i}\prod_{j=n-i}^{n-1}\hat f_j .
$$
The **reserve** is $\sum_i\big(\hat C_{i,n}-C_{i,n-i}\big)$, what remains to be paid.

## Properties
### Steps
1. Accumulate the incremental triangle by rows.
2. For each pair of columns, divide the sums, using only the rows that have both.
3. Complete the triangle by multiplying by the factors.
4. Subtract what has been paid (last diagonal) from the last column.

### The factor is a weighted average
$\hat f_j=\sum_i\frac{C_{ij}}{\sum_kC_{kj}}\cdot\frac{C_{i,j+1}}{C_{ij}}$: the individual ratios weighted by volume. <!-- ADDED: canonical (Mack), not in source notes --> In Mack's model, $E[C_{i,j+1}\mid C_{i0},\dots,C_{ij}]=f_jC_{ij}$ with variance proportional to $C_{ij}$ and independent years. It is then the unbiased linear estimator with least variance, and also gives a standard error for the reserve.

### Assumptions
- The first accident year is completely developed (otherwise a *tail factor* is added).
- The pattern of development does not change: same mix of business, speed of settlement and inflation.

### Weaknesses
- The latest year is projected from a single figure multiplied by all the factors: a random high or low value is amplified. If it is 0, the forecast is 0.
- Past inflation is projected implicitly. If it is going to change, use the [[Inflation-adjusted chain ladder]].
- It does not use the number of claims ([[Average Cost Per Claim method]]) or the premiums.

## Examples
**A small triangle**, cumulative:

| Accident year | 0 | 1 | 2 |
|---|---|---|---|
| 1 | 100 | 150 | 165 |
| 2 | 120 | 186 | |
| 3 | 110 | | |

$\hat f_0=\frac{150+186}{100+120}=1.5273$ and $\hat f_1=\frac{165}{150}=1.1$. Ultimates: 165, $186(1.1)=204.6$ and $110(1.5273)(1.1)=184.8$. Reserve: $0+18.6+74.8=93.4$.

```python
import numpy as np
C = np.array([[100, 150, 165], [120, 186, np.nan], [110, np.nan, np.nan]])
n = len(C); f = [C[:n-j-1, j+1].sum() / C[:n-j-1, j].sum() for j in range(n - 1)]
paid = np.array([C[i, n-1-i] for i in range(n)])
ult = np.array([paid[i] * np.prod(f[n-1-i:]) for i in range(n)])
print(np.round(f, 4), ult.round(1), round((ult - paid).sum(), 1))
# [1.5273 1.1   ] [165.  204.6 184.8] 93.4
```

> [!warning] Course deck
> In the example of the slides one cumulative figure is printed as 1515 and must be 2515: the increment 940 and the factor 1.586 are obtained only with 2515. With it, the factors are 1.777, 1.586, 1.107 and 1.032, and the reserve 4,866 (4,862 with the rounding of the slides).

## See also
[[Inflation-adjusted chain ladder]], [[Average Cost Per Claim method]], [[Aggregate claims process]], [[Simple Linear Regression and Least Squares]]
