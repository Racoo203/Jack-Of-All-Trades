---
title: "Two-Way ANOVA"
domain: "Probability & Statistics"
course: "Linear Models"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 3 - Elementos de diseño de experimentos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 3.1 ANOVA de un factor, 3.2 ANOVA dos factores y su modelo; Activity 3.2"
tags: [statistical-modeling, anova, design-of-experiments]
---
## Definition
A quantitative response is measured under all combinations of two categorical **factors**, $A$ with $a$ levels and $B$ with $b$ levels, with $n$ replicates per cell (balanced design). The **fixed-effects two-factor model with interaction** is

$$
Y_{ijk}=\mu+\tau_i+\beta_j+(\tau\beta)_{ij}+\varepsilon_{ijk},\qquad \varepsilon_{ijk}\overset{\text{iid}}{\sim}N(0,\sigma^2),
$$

$i=1..a$, $j=1..b$, $k=1..n$, with constraints $\sum_i\tau_i=0$, $\sum_j\beta_j=0$, $\sum_i(\tau\beta)_{ij}=\sum_j(\tau\beta)_{ij}=0$. Here $\mu$ is the grand mean, $\tau_i$ and $\beta_j$ the **main effects**, and $(\tau\beta)_{ij}$ the **interaction**: how much the effect of $A$ depends on the level of $B$. Three hypotheses are tested:

$$
H_0^{A}:\tau_i=0\ \forall i,\qquad H_0^{B}:\beta_j=0\ \forall j,\qquad H_0^{AB}:(\tau\beta)_{ij}=0\ \forall i,j .
$$

(The course writes the second factor's effect as $\alpha_j$; here $\beta_j$ to avoid clashing with the significance level.)

## Properties
### From one factor to two
[[One-Way ANOVA]] has $Y_{ij}=\mu+\tau_i+\varepsilon_{ij}$ with $\tau_i=\mu_i-\mu$, estimated by $\hat\tau_i=\bar y_{i\cdot}-\bar y$, and splits $SS_{\text{Total}}=SS_{\text{Treatment}}+SS_{\text{Error}}$. Adding a second factor adds rows to the same decomposition: each extra source of variation gets its own sum of squares, degrees of freedom and F-test.

### Sum-of-squares decomposition
With cell means $\bar y_{ij\cdot}$, level means $\bar y_{i\cdot\cdot}$, $\bar y_{\cdot j\cdot}$ and grand mean $\bar y$:

$$
\begin{aligned}
SS_A&=bn\sum_i(\bar y_{i\cdot\cdot}-\bar y)^2, & df&=a-1,\\
SS_B&=an\sum_j(\bar y_{\cdot j\cdot}-\bar y)^2, & df&=b-1,\\
SS_{AB}&=n\sum_{i,j}(\bar y_{ij\cdot}-\bar y_{i\cdot\cdot}-\bar y_{\cdot j\cdot}+\bar y)^2, & df&=(a-1)(b-1),\\
SS_E&=\sum_{i,j,k}(y_{ijk}-\bar y_{ij\cdot})^2, & df&=ab(n-1),
\end{aligned}
$$

and $SS_T=SS_A+SS_B+SS_{AB}+SS_E$ with $abn-1$ df. The identity holds because, in a balanced design, the four pieces of $y_{ijk}-\bar y$ are orthogonal (each cross-product sums to zero over the constraints).

### F-tests
Each mean square $MS=SS/df$ is compared with $MS_E=SS_E/(ab(n-1))$, which estimates $\sigma^2$ whatever the effects. Under the corresponding $H_0$ the numerator mean square also estimates $\sigma^2$, so

$$
F_A=\frac{MS_A}{MS_E}\sim F_{a-1,\,ab(n-1)},\quad F_B=\frac{MS_B}{MS_E}\sim F_{b-1,\,ab(n-1)},\quad F_{AB}=\frac{MS_{AB}}{MS_E}\sim F_{(a-1)(b-1),\,ab(n-1)},
$$

each right-tailed ([[F distribution]]). In R: `summary(aov(y ~ A * B))` (`A * B` expands to `A + B + A:B`).

### Interpret the interaction first
If the interaction is significant, the effect of $A$ differs across levels of $B$, so a single "main effect of $A$" can mislead; compare cell means instead, with an **interaction plot** (`interaction.plot`): parallel lines mean no interaction, crossing or diverging lines mean interaction. Testing interaction needs replication ($n\ge2$); with one observation per cell, $SS_{AB}$ is used as the error term (randomized complete block design).

### Assumptions and checks
Normal errors, equal variances across cells (homoscedasticity), independence: checked on the residuals $y_{ijk}-\bar y_{ij\cdot}$ as in [[Residual Analysis]] (Shapiro–Wilk, residuals vs fitted). Random assignment of units to cells is what licenses causal reading of the effects. After a significant main effect, pairwise comparisons (e.g. Tukey's HSD, `TukeyHSD(aov(...))`) say which levels differ.

## Examples
Test scores by sex ($A$: 2 levels) and teaching method ($B$: 3 levels), 3 students per cell:

| | Method 1 | Method 2 | Method 3 |
|---|---|---|---|
| Boys | 8, 9, 10 | 6, 7, 8 | 4, 5, 6 |
| Girls | 9, 10, 11 | 8, 9, 10 | 4, 5, 3 |

| Source | SS | df | MS | F | p |
|---|---|---|---|---|---|
| Sex | 2 | 1 | 2 | 2.0 | 0.18 |
| Method | 79 | 2 | 39.5 | 39.5 | $5\times10^{-6}$ |
| Interaction | 7 | 2 | 3.5 | 3.5 | 0.063 |
| Error | 12 | 12 | 1 | | |
| Total | 100 | 17 | | | |

At $\alpha=0.05$ only method is significant (critical value `qf(0.95, 2, 12)` $=3.89$): method 1 averages 9.5, method 3 only 4.5. The interaction is borderline: girls gain more from method 2 than boys do (cell means 9 vs 7) but not from method 3.

## See also
[[One-Way ANOVA]], [[F distribution]], [[Residual Analysis]], [[Multiple Linear Regression]], [[Two-Sample t-Test]]
