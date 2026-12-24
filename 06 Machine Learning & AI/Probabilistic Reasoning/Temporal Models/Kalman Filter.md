---
title: "Kalman Filter"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
unit: "Temporal Models"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 14 (Kalman filters); Kalman (1960), A New Approach to Linear Filtering and Prediction Problems"
tags: [reasoning-uncertainty, temporal-models, state-estimation]
---
## Definition
The **Kalman filter** is exact filtering for a **linear-Gaussian state-space model** with continuous state $x_t\in\mathbb R^n$ and observation $z_t\in\mathbb R^m$:
$$
x_{t+1}=F\,x_t+w_t,\quad w_t\sim\mathcal N(0,Q);\qquad z_t=H\,x_t+v_t,\quad v_t\sim\mathcal N(0,R),
$$
with independent noises and a Gaussian prior $x_0\sim\mathcal N(\mu_0,\Sigma_0)$. The belief $P(x_t\mid z_{1:t})$ stays Gaussian, $\mathcal N(\mu_t,\Sigma_t)$, and is updated in two steps:

**Predict**
$$
\bar\mu_{t+1}=F\mu_t,\qquad \bar\Sigma_{t+1}=F\Sigma_tF^{\top}+Q.
$$
**Update** with the new observation $z_{t+1}$
$$
K_{t+1}=\bar\Sigma_{t+1}H^{\top}\big(H\bar\Sigma_{t+1}H^{\top}+R\big)^{-1},\qquad
\mu_{t+1}=\bar\mu_{t+1}+K_{t+1}\big(z_{t+1}-H\bar\mu_{t+1}\big),\qquad
\Sigma_{t+1}=(I-K_{t+1}H)\bar\Sigma_{t+1}.
$$
$K$ is the **Kalman gain** and $z-H\bar\mu$ the **innovation** (the surprise in the observation).

## Properties
### It is the forward algorithm with Gaussians
The filtering recursion of the [[Forward Algorithm]] holds for continuous states with integrals in place of sums:
$$
P(x_{t+1}\mid z_{1:t+1})=\alpha\,P(z_{t+1}\mid x_{t+1})\int P(x_{t+1}\mid x_t)\,P(x_t\mid z_{1:t})\,dx_t .
$$
A linear map of a Gaussian plus independent Gaussian noise is Gaussian, so the integral (prediction) gives $\mathcal N(F\mu_t,F\Sigma_tF^{\top}+Q)$. A Gaussian prior times a Gaussian likelihood in $x$ is Gaussian, so the update stays in the family. The whole infinite-dimensional belief is carried by $\mu$ and $\Sigma$. This closure is what makes the problem exactly solvable; with a general nonlinear model the belief has no finite description.

### One-dimensional derivation
Random walk $x_{t+1}=x_t+w$, $z=x+v$, variances $q$ and $r$. Prediction gives $\mathcal N(\mu_t,\sigma_t^2+q)$. Multiplying by the likelihood $\exp\!\big(-(z-x)^2/2r\big)$ and completing the square in $x$:
$$
\mu_{t+1}=\frac{(\sigma_t^2+q)\,z+r\,\mu_t}{\sigma_t^2+q+r},\qquad
\sigma_{t+1}^2=\frac{(\sigma_t^2+q)\,r}{\sigma_t^2+q+r}.
$$
The new mean is a precision-weighted average of the prediction and the observation, with gain $K=(\sigma_t^2+q)/(\sigma_t^2+q+r)$. This is the matrix formulas with $F=H=1$.

### Behaviour
- The covariance recursion does not depend on the observations, so $\Sigma_t$ and $K_t$ can be computed offline; for a time-invariant observable system they converge to fixed values (steady-state filter, solution of an algebraic Riccati equation).
- The filter is the minimum mean-squared-error estimator for linear-Gaussian models, and the best linear estimator when the noise is merely uncorrelated.
- A smoother (Rauch-Tung-Striebel) is the continuous analogue of the [[Forward-Backward Algorithm]].

### Nonlinear models
- **Extended Kalman filter:** linearise $F$ and $H$ around the current estimate (first-order [[Taylor's Theorem|Taylor expansion]]); fails when the model is strongly nonlinear within the uncertainty.
- **Unscented Kalman filter:** propagate a few deterministic sample points through the nonlinearity.
- **Particle filter:** represent the belief by $N$ weighted samples, move each sample through the transition model, weight it by the observation likelihood, and resample in proportion to the weights. It is likelihood weighting ([[Approximate Inference in Bayesian Networks]]) applied step by step, and handles multimodal beliefs, such as a robot that could be in one of two similar corridors.

## Examples
One-dimensional random walk with $\mu_0=0$, $\sigma_0^2=1$, $q=r=1$.
- Observe $z_1=2.5$: predicted variance $2$, gain $K=2/3$, $\mu_1=0+\tfrac23(2.5)=1.667$, $\sigma_1^2=\tfrac23$.
- Observe $z_2=1.0$: predicted variance $\tfrac53$, gain $K=0.625$, $\mu_2=1.667+0.625(1.0-1.667)=1.25$, $\sigma_2^2=0.625$ (checked numerically).

The variance falls toward its steady state ($\sigma^2\approx0.618$ here), so each new observation counts a fixed fraction.

## See also
[[Forward Algorithm]], [[Hidden Markov Model]], [[Normal distribution]], [[The Multivariate Normal Distribution]], [[Linear-quadratic regulator (LQR)]], [[Partially Observable Markov Decision Process]], [[State-Space Representation]], [[Random Walk]]
