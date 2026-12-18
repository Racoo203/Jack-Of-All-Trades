---
subject: Statistical Analysis
type: MOC
course_code: MA1031
course_name_es: "Análisis estadístico"
domain: Probability & Statistics
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - statistical-analysis
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA1031` in its frontmatter (plus `course_name`, and `course_unit` for the course module it came from), so this page is the course index. Concept folders holding its notes:

- `02 Probability & Statistics/Probability Theory/` (6: [[Expected Value]], [[Pearson Correlation Coefficient]], and four in `Distributions/`; three of the six were empty stubs, now filled)
- `02 Probability & Statistics/Statistical Inference/` (7)
- `02 Probability & Statistics/Linear Models/` (4)

```base
views:
  - type: table
    name: "MA1031 notes"
    filters:
      and:
        - 'note.course_code == "MA1031"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

MA1031 (Tecnológico de Monterrey, five-week block, Feb–Mar 2023, taught in Spanish with R/RStudio and R Markdown) is a course about one question: *is there a relationship between two or more variables, and can a model explain it?* Module 1 rebuilds the probability needed to answer that: the mean becomes the [[Expected Value]], the [[Normal distribution]] becomes the law of the [[Sampling Distribution of the Sample Mean|sample mean]], and the [[Pearson Correlation Coefficient]] measures linear association, with a [[Student's t distribution|t]]-based test for $H_0:\rho=0$ built on the logic of [[Classical Hypothesis Testing]] and the [[P-value]]. Module 2 turns correlation into models: simple, multiple and transformed-variable regression, each validated the same way (significance of each $\hat\beta_i$, $R^2$, and [[Residual Analysis]]). The team project (*Situación Problema*: Mexico City air-quality data) plus a set of R handouts supplied the one- and two-sample inference toolkit (t, proportion, variance-ratio, chi-square tests). Module 3 (time series) appears in the session plan but has no material in the downloaded sources.

The course reuses notes already in the vault from MA2003B (Multivariate Data Analysis) for the regression core: [[Simple Linear Regression and Least Squares]], [[Multiple Linear Regression]], [[One-Way ANOVA]], [[Graphical and Statistical Tests for Normality]]. The MA1031 notes below fill the gaps around them.

## Concept map

### Módulo 1. Prolegómenos y correlación
- [[Expected Value]]: $E[X]=\sum x\,p(x)$ or $\int x f(x)\,dx$; $E[h(X)]$; linearity; $\operatorname{Var}(X)=E[X^2]-\mu^2$.
- [[Normal distribution]]: $N(\mu,\sigma^2)$, standardization $Z=(X-\mu)/\sigma$, 68–95–99.7, `pnorm`/`qnorm`.
- [[Sampling Distribution of the Sample Mean]]: $E[\bar X]=\mu$, $\operatorname{SD}(\bar X)=\sigma/\sqrt n$; exact Normal if the population is Normal, approximate by the [[Central Limit Theorem (CLT)]] otherwise.
- [[Pearson Correlation Coefficient]]: $\rho=\sigma_{XY}/(\sigma_X\sigma_Y)\in[-1,1]$; sample $r$; test $t^*=r\sqrt{n-2}/\sqrt{1-r^2}\sim t_{n-2}$.
- [[Student's t distribution]]: $T=Z/\sqrt{V/\nu}$; heavier tails than $N(0,1)$; variance $\nu/(\nu-2)$.
- [[P-value]]: probability under $H_0$ of a statistic at least as extreme as observed; reject when $p<\alpha$. The four-step procedure lives in [[Classical Hypothesis Testing]].

### Módulo 2. Regresión lineal y no lineal
- [[Simple Linear Regression and Least Squares]] (existing, MA2003B): least squares, $R^2$.
- [[Significance Tests for Regression Coefficients]]: $t=\hat\beta_j/\operatorname{SE}(\hat\beta_j)\sim t_{n-p-1}$; overall $F$-test.
- [[Residual Analysis]]: normality (Shapiro–Wilk, QQ plot), zero mean, homoscedasticity, independence, linearity.
- [[Multiple Linear Regression]] (existing, MA2003B) and [[Multicollinearity]]: correlation matrix, VIF $=1/(1-R_j^2)$.
- [[Regression with Transformed Variables]]: polynomial ($z_1=x$, $z_2=x^2$) and log models fitted as linear models in the new variables.

### Situación Problema (inference toolkit from the R handouts)
- [[One-Sample t-Test]]: $t=(\bar x-\mu_0)/(s/\sqrt n)\sim t_{n-1}$; $Z$ version when $\sigma$ is known.
- [[Two-Sample t-Test]]: pooled ($\sigma_1=\sigma_2$) or Welch; CI for $\mu_1-\mu_2$.
- [[F-Test for Equality of Variances]]: $F=s_1^2/s_2^2\sim F_{n_1-1,n_2-1}$; decides pooled vs Welch.
- [[Z-Test for Proportions]]: one and two proportions, pooled $\hat p$ under $H_0$.
- [[Chi-Square Test of Independence]]: $\chi^2=\sum (O-E)^2/E$, $E_{ij}=R_iC_j/n$, $(r-1)(c-1)$ df.
- [[One-Way ANOVA]] (existing, MA2003B): $F=\text{MST}/\text{MSE}$.
- Supporting distributions: [[Chi-square distribution]], [[F distribution]].

## Key dependency chains

```
Expected Value ─► Variance ─► Normal distribution ─► Sampling Distribution of the Sample Mean ─► One-Sample t-Test
                                      │                       ▲ (CLT)                              │
                                      ▼                                                             ▼
                          Chi-square distribution ─► Student's t ─► Pearson correlation test    Two-Sample t-Test
                                      │                     │
                                      ▼                     ▼
                               F distribution ─► F-test for variances / ANOVA / overall regression F

Pearson correlation ─► Simple linear regression ─► Significance tests for β ─► Residual Analysis
                                   │
                                   ▼
                       Multiple regression ─► Multicollinearity
                                   │
                                   ▼
                       Regression with transformed variables
```

## Exam focus

The *Examen argumentativo* (16 March 2023) was open-formula, solved in R Markdown, with every answer backed by code. What the activities and the practice homework (Tarea 2) emphasised:
- Probability calculations with `pnorm`/`qnorm`, for one observation vs a sample mean (the rivet problem: same interval, $n=1$ vs $n=15$ vs $n=120$).
- The four steps of a test (hypotheses, decision rule, analysis of the result, conclusion), stated both with the critical value and with the p-value.
- Testing $H_0:\rho=0$ with `cor.test`, and reading its t, df, p-value and CI.
- Fitting `lm`, testing each $\hat\beta_i$, interpreting $R^2$, then the residual checklist: `shapiro.test`, `t.test(residuals)`, residuals-vs-fitted plot.
- Proposing a better model (quadratic, log) and comparing it with the linear one.

## Glossary (ES → EN)

| Español | English note |
|---|---|
| Esperanza matemática / valor esperado | [[Expected Value]] |
| Distribución muestral de la media | [[Sampling Distribution of the Sample Mean]] |
| Error estándar | standard error (in [[Sampling Distribution of the Sample Mean]]) |
| Coeficiente de correlación de Pearson | [[Pearson Correlation Coefficient]] |
| Prueba de hipótesis | [[Classical Hypothesis Testing]] |
| Valor p / regla de decisión / zona de rechazo | [[P-value]] |
| Nivel de significancia | significance level $\alpha$ |
| Regresión lineal simple / múltiple | [[Simple Linear Regression and Least Squares]], [[Multiple Linear Regression]] |
| Significancia de $\hat\beta_1$ | [[Significance Tests for Regression Coefficients]] |
| Coeficiente de determinación | $R^2$ (in [[Simple Linear Regression and Least Squares]]) |
| Análisis de residuos, homocedasticidad | [[Residual Analysis]] |
| Colinealidad | [[Multicollinearity]] |
| Regresión no lineal (variables transformadas) | [[Regression with Transformed Variables]] |
| Cociente de varianzas | [[F-Test for Equality of Variances]] |
| Diferencia de proporciones | [[Z-Test for Proportions]] |
| Chi-cuadrada de independencia | [[Chi-Square Test of Independence]] |

## Open questions

- [ ] Module 3 (Series de tiempo: forecasting, components, linear trend) is in the session plan but no slides or activities were downloaded. Check whether material exists elsewhere; the vault's `03 Stochastic Processes/Time Series Analysis/` is the place for it.
- [ ] Slide "La Normal como distribución de la media muestral" states, as a theorem, that $\bar X$ is Normal for any random sample with mean $\mu$ and variance $\sigma^2$. That is only exact for Normal populations (otherwise approximate, via the CLT). Corrected in [[Sampling Distribution of the Sample Mean]].
- [ ] Slide 2-4 concludes from a non-significant Shapiro–Wilk test that "the data come from a Normal distribution". Failing to reject is not evidence of normality; see [[Residual Analysis]] and [[P-value]].
- [ ] The residual "zero mean" t-test (`t.test(A$residuals)`) is uninformative when the model has an intercept: OLS residuals then average exactly 0. See [[Residual Analysis]].
- [ ] The ANOVA handout (Situación Problema, labelled "Métodos Cuantitativos 2") computes the critical value of a right-tailed F-test with `qf(1-0.05/2, 3, 20)` = 3.859; the correct one-tailed value is `qf(0.95, 3, 20)` = 3.098. The conclusion (reject, F = 13.57) is unchanged. Not copied into [[One-Way ANOVA]], which is an MA2003B note.
- [ ] The variance-ratio handout says the F-test is robust to non-normality for large samples. It is not (it is the textbook example of a non-robust test); see [[F-Test for Equality of Variances]].
- [ ] Correlation example (father–son heights): the slide's 96% CI [0.620, 0.979] is right, but its written conclusion quotes 0.640–0.978, which is the 95% CI. Recorded in [[Pearson Correlation Coefficient]].
- [ ] The two-proportion handout compares two ENVIPE questions answered by the same respondents with the independent-samples z-test; paired data need McNemar's test. Noted in [[Z-Test for Proportions]].
- [ ] The two-sample handout's "$n\le 40$ per group" condition for using t is a course heuristic, not a theorem (t is exact for Normal populations at any $n$). Marked UNVERIFIED in [[Two-Sample t-Test]].
- [ ] Not ingested: the diagnostic quiz, Tarea 2 questions (not in the download), Activity data CSVs, the ENVIPE handouts on data subsetting/plots (R practice, not concepts), and `apuntes latex.pdf` (a LaTeX tutorial, unrelated). Graded team reports are deliberately left out.
