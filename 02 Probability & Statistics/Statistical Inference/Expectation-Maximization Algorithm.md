---
title: "Expectation-Maximization Algorithm"
domain: "Probability & Statistics"
course: "Statistical Inference"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Algoritmos de agrupamiento"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA3001B module presentation page (clustering topic list); scikit-learn user guide; Dempster, Laird and Rubin (1977)"
tags: [models-tda, likelihood, latent-variables]
---

## Definition
The **expectation-maximization** (EM) algorithm computes a [[Maximum Likelihood Estimate|maximum likelihood estimate]] when the model has latent (unobserved) variables $Z$, so that the observed-data [[Likelihood function|log-likelihood]] $\ell(\theta)=\log p(x\mid\theta)=\log\sum_z p(x,z\mid\theta)$ is hard to maximise directly but the complete-data log-likelihood $\log p(x,z\mid\theta)$ is easy. Starting from $\theta^{(0)}$, repeat:
- **E-step:** $Q(\theta\mid\theta^{(t)})=E_{Z\sim p(z\mid x,\theta^{(t)})}\big[\log p(x,Z\mid\theta)\big]$;
- **M-step:** $\theta^{(t+1)}=\arg\max_\theta Q(\theta\mid\theta^{(t)})$;
until $\ell$ or $\theta$ stops changing.

## Properties
### Monotonicity
For any distribution $q$ over $z$, Jensen's inequality for the concave log gives the lower bound
$$
\ell(\theta)=\log\sum_z q(z)\frac{p(x,z\mid\theta)}{q(z)}\ \ge\ \sum_z q(z)\log\frac{p(x,z\mid\theta)}{q(z)}=:\mathcal F(q,\theta),
$$
with equality when $q(z)=p(z\mid x,\theta)$. The E-step sets $q=p(z\mid x,\theta^{(t)})$, so $\mathcal F(q,\theta^{(t)})=\ell(\theta^{(t)})$. The M-step maximises $\mathcal F(q,\theta)$ over $\theta$; it differs from $Q$ only by the entropy of $q$, which does not depend on $\theta$. Therefore
$$
\ell(\theta^{(t+1)})\ \ge\ \mathcal F(q,\theta^{(t+1)})\ \ge\ \mathcal F(q,\theta^{(t)})=\ell(\theta^{(t)}).
$$
The likelihood never decreases.

### Convergence
Monotonicity gives convergence of $\ell(\theta^{(t)})$ when the likelihood is bounded, and under regularity conditions the iterates approach a stationary point. That point can be a local maximum or a saddle, so the algorithm is run from several starts. Convergence is linear, and slow when the latent variables carry much of the information.

### Where it is used
[[Gaussian Mixture Model|Gaussian mixture models]] (the latent variable is the component label), hidden Markov models (Baum-Welch), factor analysis, and estimation with missing data.

## Examples
For a Gaussian mixture, the E-step computes the responsibilities $\gamma_{ik}$ and $Q$ is a responsibility-weighted sum of normal log-densities. Its maximiser is the weighted mean, covariance and proportion of each component, the closed-form M-step in [[Gaussian Mixture Model]].

## See also
[[Gaussian Mixture Model]], [[Maximum Likelihood Estimate]], [[Likelihood function]], [[Shannon entropy]], [[Convex Function]]
