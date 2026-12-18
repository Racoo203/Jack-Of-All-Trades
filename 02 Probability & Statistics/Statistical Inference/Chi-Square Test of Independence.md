---
title: "Chi-Square Test of Independence"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA1031"
course_name: "Statistical Analysis"
course_unit: "Situación Problema"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1031 Situación Problema handouts 'Chi-cuadrada e independencia', 'Conteos de variables categóricas'; Devore §14.3"
tags: [statistical-analysis, hypothesis-testing, categorical-data]
---
## Definition
Two categorical variables $A$ (with $r$ levels) and $B$ (with $c$ levels) are cross-tabulated from $n$ independent observations into a **contingency table** of observed counts $O_{ij}$, with row totals $R_i$ and column totals $C_j$. Test

$$
H_0: A \text{ and } B \text{ are independent}\quad\big(P(A=i,B=j)=P(A=i)P(B=j)\ \forall i,j\big)\qquad\text{vs}\qquad H_1:\text{they are associated},
$$

with

$$
\chi^2=\sum_{i=1}^r\sum_{j=1}^c\frac{(O_{ij}-E_{ij})^2}{E_{ij}},\qquad E_{ij}=\frac{R_iC_j}{n},\qquad \chi^2\ \overset{H_0}{\approx}\ \chi^2_{(r-1)(c-1)} .
$$

Reject $H_0$ for large values (right tail only).

## Properties
### Expected counts
Under independence $P(A=i,B=j)=P(A=i)P(B=j)$, estimated by $\frac{R_i}{n}\cdot\frac{C_j}{n}$; multiplying by $n$ gives $E_{ij}=R_iC_j/n$.

### Degrees of freedom
There are $rc$ cells, minus 1 because the counts sum to $n$, minus the $(r-1)+(c-1)$ marginal probabilities estimated under $H_0$: $rc-1-(r-1)-(c-1)=(r-1)(c-1)$. Equivalently, once the margins are fixed only $(r-1)(c-1)$ cells are free.

### Validity
The $\chi^2$ approximation needs reasonably large expected counts (the usual rule: all $E_{ij}\ge5$, as the course checks). Otherwise merge categories or use Fisher's exact test. The data must be counts of independent observations, not percentages.

### Pearson residuals
$\dfrac{O_{ij}-E_{ij}}{\sqrt{E_{ij}}}$ (R's `chisq.test(T)$residuals`) are the signed square roots of each cell's contribution. When the test is significant, large positive residuals show where there are more cases than independence predicts and negative ones where there are fewer.

### Interpreting "not rejected"
Not rejecting $H_0$ means the data show no significant association; it does not prove independence (see [[P-value#What it is not]]).

<!-- ADDED: MA1001B (Statistical Modeling for Decision Making) material, slides 2.9 Pruebas de independencia, homogeneidad y ajuste -->
### Test of homogeneity: same statistic, different design
If instead **separate random samples** are taken from $r$ populations (row totals fixed by design) and each observation is classified into $c$ categories, the question becomes $H_0$: *the $r$ populations have the same distribution over the categories*. The expected counts are again $E_{ij}=R_iC_j/n$ (under $H_0$ the pooled column proportions $C_j/n$ estimate the common distribution), the statistic is the same $\chi^2$ and the df are again $(r-1)(c-1)$. Only the sampling design and the wording of the conclusion differ: independence (one sample, two variables measured on each unit) vs homogeneity (several samples, one variable). Comparing several proportions ($c=2$) is the special case "are $p_1=\cdots=p_r$?".

### Relation to other tests
For a $2\times2$ table it equals the two-sided two-proportion test, $\chi^2=(z^*)^2$ ([[Z-Test for Proportions]]). The goodness-of-fit version compares counts with a fully specified distribution instead ([[Chi-Square Uniformity Test for Random Number Generators]]).

## Examples
Gender vs field of study (three fields):

| | Field 1 | Field 2 | Field 3 | Total |
|---|---|---|---|---|
| Men | 37 | 41 | 44 | 122 |
| Women | 35 | 72 | 71 | 178 |
| Total | 72 | 113 | 115 | 300 |

$E_{11}=122\cdot72/300=29.28$, and so on. $\chi^2=4.606$ with $(2-1)(3-1)=2$ df; critical value `qchisq(0.95, 2)` $=5.991$, p-value $=0.0999$. Do not reject at 5%: no significant association. The largest residual, $+1.43$ for men in field 1, shows where a relationship would be if there were one.

## See also
[[Chi-square distribution]], [[Chi-Square Goodness-of-Fit Test]], [[Z-Test for Proportions]], [[Stochastic Independence]], [[Joint distribution]], [[P-value]]
