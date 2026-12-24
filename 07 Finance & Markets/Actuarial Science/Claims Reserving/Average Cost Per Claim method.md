---
title: "Average Cost Per Claim method"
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
The **average cost per claim** method projects separately the **number** of claims and their **average cost**, and multiplies:
$$
\text{ultimate loss}_i=\widehat{\text{number}}_i\times\widehat{\text{average cost}}_i .
$$
It needs two cumulative triangles: the amounts $C_{ij}$ and the numbers $N_{ij}$.

## Properties
### Steps
1. Average costs: $A_{ij}=C_{ij}/N_{ij}$.
2. Project the triangle of $A$ to the ultimate, with development factors or *grossing-up* factors.
3. Project in the same way that of $N$.
4. Multiply, and subtract what has been paid.

### Grossing-up factors
$g_{ij}$ is the percentage of the ultimate that has been reached in development year $j$. For the oldest year, $g_{0j}=\frac{A_{0j}}{A_{0n}}$. For each following year, the $g$ of its last observation is estimated by the average of those already calculated in that column, the ultimate is $A_{i,n-i}/g$, and with that ultimate the rest of the row is filled in. It is the reciprocal of a cumulative factor, but with a **simple** average, not weighted by volume as in the [[Chain ladder method]]. So the results are similar, not equal.

### Why separate
- It shows whether the change is due to frequency or to cost: more accidents and dearer accidents call for different measures.
- Inflation affects only the average cost, and can be adjusted there.

### What is needed
Numbers and amounts must be defined in the same way: *reported* claims with *incurred* amounts, or *settled* with *paid*. If claims with zero cost are counted in one, they must be in the other. If the cheap claims are closed first, the average cost rises with the development, and the method includes it as long as the pattern is stable.

## Examples
**A small case**, with development factors.

| Year | Amounts 0, 1, 2 | Numbers 0, 1, 2 | Average cost 0, 1, 2 |
|---|---|---|---|
| 1 | 100, 150, 165 | 20, 25, 25 | 5, 6, 6.6 |
| 2 | 120, 186 | 24, 30 | 5, 6.2 |
| 3 | 110 | 22 | 5 |

Average cost: factors $\frac{6+6.2}{5+5}=1.22$ and $\frac{6.6}6=1.1$, ultimates $6.6$, $6.82$ and $6.71$. Numbers: factors $\frac{55}{44}=1.25$ and $1$, ultimates $25$, $30$ and $27.5$. Losses: $165$, $204.6$ and $184.5$. Reserve: $554.1-461=93.1$, close to the 93.4 of the chain ladder.

**From the course.** With six accident years, the ultimate losses add up to 33,981 without rounding (33,964 in the slides), from which the amounts to date are subtracted.

## See also
[[Chain ladder method]], [[Inflation-adjusted chain ladder]], [[Aggregate claims process]], [[Collective Risk Model]]
