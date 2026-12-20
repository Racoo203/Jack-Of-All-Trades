---
title: "Sampling Techniques"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 2 - Adquisicion y preparacion de datos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B syllabus week 2 (tecnicas de muestreo); M2 Pandas slides (poblacion y muestra, sesgo, IID); Cochran, Sampling Techniques (3e), ch. 5; Lohr, Sampling: Design and Analysis"
tags: [data-science-analysis, sampling, statistical-inference]
---

## Definition
A **sample** is a subset of a **population** used to learn about the population. A **sampling technique** (sampling design) is the rule that decides which units enter the sample. In a **probability sample** every unit has a known, non-zero chance of selection, which allows unbiased estimates with computable error; non-probability samples do not.

Main probability designs, for a population of $N$ units and a sample of size $n$:
- **Simple random sampling (SRS)**: every subset of size $n$ is equally likely.
- **Systematic sampling**: pick a random start in $\{1,\dots,k\}$ with $k=N/n$, then every $k$-th unit of a list.
- **Stratified sampling**: split the population into non-overlapping strata (e.g. regions, classes) and take an SRS within each.
- **Cluster sampling**: split the population into clusters (e.g. stores, schools), sample whole clusters at random; **multistage** sampling then subsamples within the chosen clusters.

Non-probability designs include convenience, quota, judgement and snowball sampling.

## Properties
### SRS mean
For SRS without replacement, the sample mean $\bar y$ is unbiased for the population mean $\mu$ and
$$
\operatorname{Var}(\bar y)=\Big(1-\frac nN\Big)\frac{S^2}{n},
$$
where $S^2$ is the population variance and $1-n/N$ the finite-population correction (negligible when $n\ll N$). See [[Sampling Distribution of the Sample Mean]] and [[Sample Size Determination]].

### Stratified estimator
With strata $h=1,\dots,H$ of sizes $N_h$, weights $W_h=N_h/N$, within-stratum variances $S_h^2$ and sample sizes $n_h$,
$$
\bar y_{\text{st}}=\sum_h W_h\,\bar y_h,\qquad
\operatorname{Var}(\bar y_{\text{st}})=\sum_h W_h^2\Big(1-\frac{n_h}{N_h}\Big)\frac{S_h^2}{n_h}.
$$
*Proof.* $\mathbb E[\bar y_h]=\mu_h$, so $\mathbb E[\bar y_{\text{st}}]=\sum_hW_h\mu_h=\mu$. Samples in different strata are drawn independently, so the variance of the sum is the sum of the variances, $\sum_hW_h^2\operatorname{Var}(\bar y_h)$, and each term is the SRS formula within stratum $h$.

**Why it helps.** The population variance splits into within-strata and between-strata parts, $S^2\approx\sum_hW_hS_h^2+\sum_hW_h(\mu_h-\mu)^2$. With proportional allocation ($n_h=nW_h$) and fpc ignored, $\operatorname{Var}(\bar y_{\text{st}})=\frac1n\sum_hW_hS_h^2$: stratification removes the between-strata part. The gain is large when strata means differ, and nil when they are equal.

### Optimal (Neyman) allocation
Minimise $\sum_hW_h^2S_h^2/n_h$ subject to $\sum_hn_h=n$ (fpc ignored). With a [[Lagrange Multipliers|Lagrange multiplier]] $\lambda$: $-W_h^2S_h^2/n_h^2+\lambda=0$, so $n_h\propto W_hS_h$:
$$
n_h=n\,\frac{W_hS_h}{\sum_kW_kS_k},\qquad \operatorname{Var}_{\min}=\frac{\big(\sum_hW_hS_h\big)^2}{n}.
$$
Sample more from strata that are large or variable. If sampling costs differ by stratum, $n_h\propto W_hS_h/\sqrt{c_h}$.

### Systematic and cluster sampling
Systematic sampling is as good as SRS when the list order is unrelated to the variable, better when the list is sorted by a related variable (implicit stratification), and badly biased when the list has a period that matches $k$. Cluster sampling is cheaper per unit but less precise when units within a cluster are similar; the loss is measured by the design effect $1+(m-1)\rho$ for clusters of size $m$ with intra-cluster correlation $\rho$.
<!-- ADDED: canonical, not in course sources -->

### Bias
Sampling **bias** (the course's *sesgo*) is a systematic difference between sample and population that no sample size fixes: selection bias (the frame misses part of the population), non-response, self-selection, and survivorship. A large biased sample gives a precise wrong answer.

### Sampling in data science
- ML models assume the training rows are IID draws from the same distribution as future data (M2 slides). Time series, grouped rows and distribution shift break this.
- Stratified splits keep class proportions in [[Train-Validation-Test Split]] and [[Cross-Validation]].
- [[Imbalanced Data Resampling]] deliberately changes class proportions, so the sample no longer represents the population (see [[Model Calibration]]).
- Large data sets are subsampled for exploration: `df.sample(n=..., random_state=...)`, or `df.groupby(stratum).sample(frac=...)` for a stratified sample in [[Pandas DataFrames]].

## Examples
A population of $N=1000$ in three strata with $N_h=(600,300,100)$, $S_h=(10,20,40)$ and equal stratum means; sample $n=100$, fpc ignored.
- **Proportional**: $n_h=(60,30,10)$, variance $0.36\cdot\frac{100}{60}+0.09\cdot\frac{400}{30}+0.01\cdot\frac{1600}{10}=0.6+1.2+1.6=3.4$. Since the means are equal, $S^2=\sum W_hS_h^2=340$ and SRS also gives $340/100=3.4$: no gain.
- **Neyman**: $W_hS_h=(6,6,4)$, so $n_h=(37.5,37.5,25)$, rounded to $(38,37,25)$; variance $(6+6+4)^2/100=2.56$, a quarter lower, by sampling the small but highly variable third stratum more heavily.

## See also
[[Sampling Distribution of the Sample Mean]], [[Sample Size Determination]], [[Train-Validation-Test Split]], [[Imbalanced Data Resampling]], [[Lagrange Multipliers]], [[Pandas DataFrames]]
