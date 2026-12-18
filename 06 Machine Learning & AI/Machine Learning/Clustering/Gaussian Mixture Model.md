---
title: "Gaussian Mixture Model"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Algoritmos de agrupamiento"
unit: "Clustering"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA3001B module presentation page (clustering topic list); scikit-learn user guide; Bishop, Pattern Recognition and Machine Learning, ch. 9"
tags: [models-tda, cluster-analysis, unsupervised-learning]
---

## Definition
A **Gaussian mixture model** (GMM) with $K$ components models the density of $x\in\mathbb R^p$ as
$$
p(x)=\sum_{k=1}^{K}\pi_k\,\mathcal N(x\mid\mu_k,\Sigma_k),\qquad \pi_k\ge0,\ \sum_k\pi_k=1,
$$
a weighted sum of [[The Multivariate Normal Distribution|multivariate normal]] densities. Equivalently, a latent label $Z\in\{1,\dots,K\}$ is drawn with $P(Z=k)=\pi_k$, and then $X\mid Z=k\sim\mathcal N(\mu_k,\Sigma_k)$. For clustering, each point gets the **responsibilities** (posterior membership probabilities)
$$
\gamma_{ik}=P(Z_i=k\mid x_i)=\frac{\pi_k\,\mathcal N(x_i\mid\mu_k,\Sigma_k)}{\sum_j\pi_j\,\mathcal N(x_i\mid\mu_j,\Sigma_j)},
$$
by [[Bayes' theorem]], and the hard assignment is $\arg\max_k\gamma_{ik}$.

## Properties
### Fitting by EM
The log-likelihood $\sum_i\log\sum_k\pi_k\mathcal N(x_i\mid\mu_k,\Sigma_k)$ has a sum inside the log, so it has no closed-form maximiser. The [[Expectation-Maximization Algorithm|EM algorithm]] alternates:
- **E-step:** compute $\gamma_{ik}$ with the current parameters.
- **M-step:** with $N_k=\sum_i\gamma_{ik}$, update
$$
\pi_k=\frac{N_k}{n},\qquad \mu_k=\frac1{N_k}\sum_i\gamma_{ik}x_i,\qquad \Sigma_k=\frac1{N_k}\sum_i\gamma_{ik}(x_i-\mu_k)(x_i-\mu_k)^\top .
$$
These are weighted versions of the normal [[Maximum Likelihood Estimate|MLEs]]. Each iteration does not decrease the likelihood; the result is a local maximum, so several random starts are used (`n_init`).

### Relation to k-means
<!-- ADDED: canonical, not in course sources -->
With shared covariance $\Sigma_k=\sigma^2I$ and $\sigma^2\to0$, the responsibilities become 0/1 assignments to the nearest mean and the M-step becomes the centroid update, so EM reduces to [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)|k-means]]. A GMM is the soft, probabilistic generalisation: clusters can be elliptical, of different sizes and orientations, and every point gets membership probabilities.

### Degeneracies and choices
- If a component collapses onto one point, $\Sigma_k\to0$ and the likelihood goes to $+\infty$. Software adds a small ridge to the covariances (`reg_covar`).
- Covariance structure (`full`, `tied`, `diag`, `spherical`) trades flexibility against the number of parameters.
- $K$ is chosen with [[Information Criteria (AIC and BIC)|BIC]] (`gm.bic(X)`), since the likelihood always increases with $K$.

## Examples
Data $1,2,3,7,8,9$ in one dimension, $K=2$, starting from $\pi=(0.5,0.5)$, $\mu=(2,6)$, $\sigma^2=(1,1)$. E-step: the responsibilities for component 1 are $(1,1,0.982,0,0,0)$; the point $3$ is shared because it lies between the two means. M-step: $\mu=(1.994,7.970)$, $\sigma^2=(0.665,0.815)$, $\pi=(0.497,0.503)$. One iteration already moves the second mean from 6 to almost 8.

## See also
[[Expectation-Maximization Algorithm]], [[The Multivariate Normal Distribution]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Mean Shift Clustering]], [[Information Criteria (AIC and BIC)]]
