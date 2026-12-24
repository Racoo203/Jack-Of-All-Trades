---
title: "Inflation-adjusted chain ladder"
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
The [[Chain ladder method]] applied to amounts expressed in prices of the same year. Separating inflation from development allows past inflation and that which is expected to be different.

1. Start from the **incremental** payments $P_{ij}$, made in the calendar year $i+j$.
2. Bring them to the prices of the last year with the past inflation index: $P^*_{ij}=P_{ij}\,\frac{Q_{\text{last}}}{Q_{i+j}}$.
3. Accumulate, calculate the factors and complete the triangle.
4. Take the differences to have the future incremental payments, in prices of today.
5. Multiply each by the expected inflation up to its calendar year: $(1+e)^{\,i+j-\text{last}}$.
6. Add the future payments: the reserve.

## Properties
### Inflation goes by diagonals
Each diagonal $i+j$ constant is a calendar year. That is why one must adjust the *incremental* amounts: a cumulative figure mixes prices of several years.

### When it coincides with the ordinary one
If the past inflation was constant at rate $e$, and the same is assumed for the future, both methods give the same reserve when the development in real terms is exactly regular. *Reason*: if $P^*_{ij}=a_ib_j$, $P_{ij}=a_ib_j(1+e)^{i+j-\text{last}}=a_i'b_j'$, which is of the same type, so the ordinary chain ladder is also exact. $\blacksquare$ With irregular data they differ a little.

### It needs two forecasts
The index has to be that of the *claims* (medical costs, repairs, salaries), which may differ from the general one. And future inflation is an assumption that must be stated: the result is sensitive to it if the payments are slow.

### Discounting
The reserve is not discounted. If the investment return is taken into account, each payment is discounted from its date.

## Examples
**A small triangle.** Incremental, past inflation 10 % a year, 5 % expected.

| Accident year | 0 | 1 | 2 |
|---|---|---|---|
| 1 | 100 | 50 | 15 |
| 2 | 120 | 66 | |
| 3 | 110 | | |

In prices of year 3 (the diagonals by $1.21$, $1.1$ and $1$): $121,55,15$; $132,66$; $110$. Cumulative: $121,176,191$; $132,198$; $110$. Factors $\frac{374}{253}=1.4783$ and $\frac{191}{176}=1.0852$.

Future payments in prices of today: year 2, $16.88$; year 3, $52.61$ and $13.86$. With 5 %: $16.88(1.05)+52.61(1.05)+13.86(1.05)^2=88.2$. The ordinary chain ladder gives 93.4, because it assumes that 10 % inflation continues.

**From the course.** With the triangle of the slides, the reserve is 4,404 in prices of 2019, and 4,761 with 5 % future inflation.

## See also
[[Chain ladder method]], [[Average Cost Per Claim method]], [[Aggregate claims process]]
