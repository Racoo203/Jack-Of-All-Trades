---
title: "Data Scaling and Standardization"
domain: "Probability & Statistics"
course: "Multivariate Statistics"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo I, Unit 2 - Normalidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2003B Modulo I slides (Normalidad, escalamiento); TC2004B M2 slides (Transformacion de datos: normalizacion, escalamiento decimal; Wholesale Customers example); scikit-learn User Guide §6.3"
tags: [multivariate-data-analysis, data-preprocessing, data-science-analysis]
---
## Definition
**Scaling** modifies the units of a variable (shift and/or rescale) so that variables measured on very different scales become comparable — without touching the shape of the distribution. This is the key distinction from [[Data Transformations for Normality (Box-Cox and Yeo-Johnson)|transformation]]: a transformation can change a variable's distribution entirely (e.g. skewed $\to$ approximately normal); a scaling method always preserves it.

## Properties
### Scaling methods
- **Min–max scaling.** Maps data to $[0,1]$: $T_{\min-\max}=\dfrac{x-\min(X)}{\max(X)-\min(X)}$. Very sensitive to outliers, since a single extreme value stretches the whole range.
- **Normalized scaling.** Divides by the vector norm $\lVert X\rVert=\sqrt{x_1^2+\cdots+x_n^2}$: $T_{\text{normalizada}}=\dfrac{x}{\lVert X\rVert}$. Guarantees equal "variation" across variables in a vector-length sense, but results in a very small, hard-to-interpret scale, so it is used sparingly.
- **Standard scaling (z-score).** Centers on the mean and divides by the standard deviation: $T_{\text{estándar}}=\dfrac{x-\bar x}{s}$. Produces mean $0$, standard deviation $1$; other than the shift/rescale, the distribution is exactly the original one. This is the recommended default when the goal is comparing distance from the mean across variables.
- **Robust scaling.** Centers on the median and divides by the interquartile range: $T_{\text{robusto}}=\dfrac{x-\operatorname{median}(X)}{IQR(X)}$, with $IQR=Q_3-Q_1$. Sets the median to zero and is comparatively insensitive to outliers, because neither the median nor the IQR moves much when a few extreme values change.
<!-- CORRECTED: original said "Centers on the interquartile range (rather than the mean) and divides by the standard deviation: T = (x - IQ)/s"; changed because robust scaling (e.g. scikit-learn's RobustScaler) subtracts the median and divides by the IQR; dividing by s would reintroduce the outlier sensitivity the method is meant to avoid. -->
- **Decimal scaling** (TC2004B). Moves the decimal point: $v'=\dfrac{v}{10^{j}}$, with $j$ the smallest integer such that $\max\lvert v'\rvert<1$. In the course's wholesale-customer data, a column with maximum $22615$ gets $j=5$ ($22615/10^5=0.22615$) and a column with maximum $2$ gets $j=1$. It keeps the original digits readable but, like min-max, depends on the single largest value. scikit-learn has no built-in transformer for it; it is one line of NumPy.

### Practical guidance
- Min–max is heavily affected by outliers; robust scaling is largely unaffected by them. The TC2004B slides say z-scores "reduce the effect of outliers"; that holds only relative to min-max, since the mean and standard deviation are themselves pulled by extreme values.
- Normalized scaling produces an inconveniently small scale and is used less often in practice.
- Standard scaling is the only one that simultaneously guarantees mean $0$ and standard deviation $1$, giving the transformed values a direct interpretation (number of standard deviations from the mean).
- **All variables must be scaled with the same method** so that they end up on a comparable range — mixing scaling methods across variables defeats the purpose.
- The right method is context-dependent and is typically chosen by experimentation with the specific dataset.

<!-- ADDED: canonical, not in course sources -->
### Fit on the training data only
In a predictive model, the scaling statistics (mean and $s$, min and max, median and IQR) are parameters learned from data. They must be computed on the training set and then applied unchanged to validation, test and future data; computing them on the full data set leaks test information into training (see [[Train-Validation-Test Split]]). In scikit-learn: `scaler.fit(X_train)` then `scaler.transform(X_test)`, or a `Pipeline` inside [[Cross-Validation]]. Test values may then fall slightly outside $[0,1]$ after min-max scaling; that is expected.

### Which models need scaling
Distance- and gradient-based methods are scale-sensitive: [[k-Nearest Neighbors]], [[Support Vector Machine]], [[Principal Component Analysis]], k-means, [[Fully-connected Neural Networks]], and penalised regressions (see [[Regularization]]). Tree-based models ([[Decision Tree]], [[Random Forest]]) split on one feature at a time by thresholds and are invariant to monotone rescaling, so they do not need it.

## Examples
In R, a reusable function plus `lapply` standardizes an entire data frame at once:
```r
min_max_norm <- function(x){(x-min(x))/(max(x)-min(x))}
M1 <- as.data.frame(lapply(M, min_max_norm))   # M is the data frame

z_norm <- function(x){(x-mean(x))/sd(x)}
M1 <- as.data.frame(lapply(M, z_norm))
```
Standardization (z-score scaling) is the default preprocessing step recommended before [[Principal Component Analysis|standardized PCA]] (using the correlation matrix $R$ instead of the covariance matrix $S$) whenever the original variables are on very different scales — see [[Principal Component Analysis]]'s "Standardized principal components" property.

**Robust vs. min-max on an outlier** (TC2004B). For $v=(10,20,30,40,1000)$: median $30$, $Q_1=20$, $Q_3=40$, $IQR=20$, so robust scaling gives $(-1,\,-0.5,\,0,\,0.5,\,48.5)$: the four ordinary values keep a usable spread and the outlier stands out. Min-max gives $\approx(0,\,0.010,\,0.020,\,0.030,\,1)$: the outlier squeezes the other four into the bottom 3% of the range. In Python: `sklearn.preprocessing.RobustScaler`, `MinMaxScaler`, `StandardScaler`.

## See also
[[Data Transformations for Normality (Box-Cox and Yeo-Johnson)]], [[Principal Component Analysis]], [[Hierarchical Cluster Analysis]], [[Outlier Detection]], [[Train-Validation-Test Split]], [[Feature Engineering]]
