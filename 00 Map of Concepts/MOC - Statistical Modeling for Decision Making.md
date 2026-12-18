---
subject: Statistical Modeling for Decision Making
type: MOC
course_code: MA1001B
course_name_es: "Modelación estadística para la toma de decisiones"
domain: Probability & Statistics
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - statistical-modeling
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA1001B` in its frontmatter (plus `course_name` and `course_unit`), so this page is the course index. Concept folders holding its notes:

- `02 Probability & Statistics/Probability Theory/` (19: 8 at the top level, 11 in `Distributions/`)
- `02 Probability & Statistics/Statistical Inference/` (2)
- `02 Probability & Statistics/Linear Models/` (1)

Notes it extended that belong to other courses (so they do not appear in the table below): [[Point estimation]] (MA318), [[Chi-Square Test of Independence]] and [[Z-Test for Proportions]] (MA1031).

```base
views:
  - type: table
    name: "MA1001B notes"
    filters:
      and:
        - 'note.course_code == "MA1001B"'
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

MA1001B (Tecnológico de Monterrey, five-week block, 2023, taught in Spanish with R and Excel, organised around a *reto* on a reading-habits survey) is the first full probability-and-statistics course of the programme, and the one the later MA1031 (Statistical Analysis) builds on. Module 1 builds probability from sets: a [[Probability Space]], [[Conditional Probability]], [[Stochastic Independence]] and the [[Law of Total Probability]] (with [[Bayes' theorem]]), plus [[Counting Techniques]] for classical probabilities. Random variables are then described by their [[Probability Mass Function (PMF)]] or [[Probability Density Function (PDF)]] and their [[Cumulative Distribution Function (CDF)]], and the course works through the standard families, each tied to the experiment that produces it (Bernoulli trials, sampling without replacement, Poisson processes, waiting times). Module 2 turns to inference: estimator properties, sampling distributions, confidence intervals and tests for one and two populations, sample size, and the chi-square family. Module 3 introduces design of experiments through one- and two-factor ANOVA.

Much of Module 2 was already written from MA1031 and MA318: [[Sampling Distribution of the Sample Mean]], [[Confidence Interval]], [[One-Sample t-Test]], [[Two-Sample t-Test]], [[F-Test for Equality of Variances]], [[Z-Test for Proportions]], [[P-value]], [[Classical Hypothesis Testing]], [[Chi-square distribution]], [[Student's t distribution]], [[F distribution]], [[Normal distribution]], [[Expected Value]], [[One-Way ANOVA]]. This MOC links them rather than duplicating them.

## Concept map

### Módulo 1. Teoría de probabilidad
**Probability basics**
- [[Probability Space]]: Kolmogorov's axioms; $P(A\cup B)=P(A)+P(B)-P(A\cap B)$; classical, frequentist, subjective.
- [[Counting Techniques]]: $n_1n_2\cdots n_k$, ${}_nP_r=n!/(n-r)!$, $\binom nr$, $n!/(n_1!\cdots n_k!)$.
- [[Conditional Probability]]: $P(A\mid B)=P(A\cap B)/P(B)$; multiplication rule; trees.
- [[Stochastic Independence]]: $P(A\cap B)=P(A)P(B)$; not the same as mutually exclusive.
- [[Law of Total Probability]] → [[Bayes' theorem]] (existing, MA318).

**Discrete random variables**
- [[Probability Mass Function (PMF)]], [[Cumulative Distribution Function (CDF)]], [[Expected Value]] (existing, MA1031).
- [[Bernoulli distribution]] → [[Binomial distribution]] ($np$, $npq$) → [[Multinomial distribution]].
- [[Hypergeometric distribution]]: without replacement; finite population correction $\frac{N-n}{N-1}$.
- [[Geometric distribution]] ($1/p$, memoryless) → [[Negative-Binomial distribution]] ($r/p$).
- [[Poisson distribution]]: mean = variance = $\lambda=\lambda_0t$; limit of the binomial.

**Continuous random variables**
- [[Probability Density Function (PDF)]]: probabilities are areas; percentiles.
- [[Uniform distribution]]: $(a+b)/2$, $(b-a)^2/12$.
- [[Exponential distribution]]: waiting time to the next Poisson event; memoryless.
- [[Gamma distribution]]: waiting time to the $\alpha$-th event; $\alpha\beta$, $\alpha\beta^2$.
- [[Weibull distribution]]: reliability; hazard increasing, constant or decreasing with shape $\alpha$.
- [[Normal distribution]] (existing, MA1031); [[Moment generating function]] (existing, MA318).

### Módulo 2. Inferencia estadística
- [[Point estimation]] (extended): unbiasedness of $\bar X$ and $S^2$, efficiency, MSE, consistency.
- [[Sampling Distribution of the Sample Mean]], [[Confidence Interval]] (existing).
- [[Sample Size Determination]]: $n=(z\sigma/E)^2$; $n=z^2p(1-p)/E^2$, conservative $p=\tfrac12$.
- One and two populations (existing): [[One-Sample t-Test]], [[Two-Sample t-Test]], [[Z-Test for Proportions]] (extended with a one-sided example), [[F-Test for Equality of Variances]].
- [[Chi-Square Goodness-of-Fit Test]]: $\sum(O-E)^2/E$, $k-1-m$ df; [[Chi-Square Test of Independence]] (extended with the homogeneity test).

### Módulo 3. Elementos de diseño de experimentos
- [[One-Way ANOVA]] (existing, MA2003B): $Y_{ij}=\mu+\tau_i+\varepsilon_{ij}$, $F=MS_T/MS_E$.
- [[Two-Way ANOVA]]: main effects and interaction, three F-tests.

## Key dependency chains

```
Probability Space ─► Conditional Probability ─► Independence ─► Bernoulli trials ─► Binomial ─► Multinomial ─► χ² goodness of fit
        │                     │                                        │                 └► Poisson (rare events) ─► Exponential ─► Gamma
        ▼                     ▼                                        ▼                                              │
 Counting Techniques   Law of Total Probability ─► Bayes         Geometric ─► Negative Binomial                       └► Weibull (reliability)
        │
        └► Hypergeometric (no replacement)

PMF / PDF ─► CDF ─► Expected Value ─► Point estimation ─► Sampling distributions ─► Confidence intervals ─► Sample size
                                                                     │
                                                                     └► Hypothesis tests ─► One-Way ANOVA ─► Two-Way ANOVA
```

## Exam focus

The argumentative exam and quizzes worked in R (and Excel). Emphasis visible in the activities and formula sheets:
- Identifying the distribution from the experiment (what $X$ counts, with or without replacement, fixed trials or fixed successes, rate) and translating "at most / fewer than / at least" into CDF calls (`dbinom`, `phyper`, `dgeom(x-1, p)`, `dnbinom(x-r, r, p)`, `ppois`, `pexp`, `pgamma(x, alpha, 1/beta)`, `pweibull`).
- Conditional probability from contingency tables and trees; Bayes' rule.
- Confidence intervals and tests for one and two means, proportions and variances, choosing Z, t, χ² or F from the conditions; sample size.
- Chi-square tests of goodness of fit, independence and homogeneity.
- One- and two-factor ANOVA with `aov`, including checking the assumptions.

## Glossary (ES → EN)

| Español | English note |
|---|---|
| Espacio muestral, evento, axiomas de Kolmogorov | [[Probability Space]] |
| Probabilidad condicional, regla de la multiplicación | [[Conditional Probability]] |
| Eventos independientes / mutuamente excluyentes | [[Stochastic Independence]] |
| Probabilidad total, regla de Bayes | [[Law of Total Probability]], [[Bayes' theorem]] |
| Técnicas de conteo, permutaciones, combinaciones | [[Counting Techniques]] |
| Función de masa de probabilidad (fmp) | [[Probability Mass Function (PMF)]] |
| Función de densidad (fdp) | [[Probability Density Function (PDF)]] |
| Función de distribución (acumulada) | [[Cumulative Distribution Function (CDF)]] |
| Binomial negativa (de Pascal) | [[Negative-Binomial distribution]] |
| Estimador insesgado, eficiente, consistente | [[Point estimation]] |
| Error máximo, tamaño de muestra | [[Sample Size Determination]] |
| Prueba de bondad de ajuste | [[Chi-Square Goodness-of-Fit Test]] |
| Prueba de homogeneidad | [[Chi-Square Test of Independence]] |
| Diseño de experimentos, ANOVA de dos factores, interacción | [[Two-Way ANOVA]] |

## Open questions

- [ ] Slide 1.8 says the exponential **and the normal** are particular cases of the Weibull. Only the exponential is (shape 1). Corrected in [[Weibull distribution]].
- [ ] Slide 2.8 (phone use while driving) states a one-sided alternative but reports `prop.test`'s two-sided p-value 0.0854; the one-sided p-value is 0.043, which reverses the decision at 5%. Recorded in [[Z-Test for Proportions]].
- [x] Duplicate resolved 2026-12-10 (Raúl): the MA2004B note was renamed [[Chi-Square Uniformity Test for Random Number Generators]], an application of the general [[Chi-Square Goodness-of-Fit Test]]; all links updated.
- [ ] Syllabus topics with no slides in the download: multivariate hypergeometric, transformation of variables (a note exists: [[Distribution of a Function of a Random Variable]]), randomized blocks, Latin and Graeco-Latin squares, factorial designs beyond two factors. Not written.
- [ ] Not ingested: the *reto* material (reading-habits survey, descriptive statistics, poster guide), the Johnson textbook chapter 13, R Markdown activity files, quizzes. A `Descriptive Statistics` note (measures of centre, spread, position, box plots) could come from the reto's `ESTADISTICADESCRIPTIVA.pdf` if you want it.
- [ ] [[Exponential distribution]] keeps its original headings (`## [[Probability Density Function (PDF)]]`, `## [[Cumulative Distribution Function (CDF)|…]]`) instead of `## Definition`; the red link in the CDF heading was repointed to the existing note.
