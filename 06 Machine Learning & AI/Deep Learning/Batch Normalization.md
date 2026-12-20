---
title: "Batch Normalization"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 4 - Aprendizaje profundo"
level: BSc
status: seeding
confidence: 0
source: mixed
source_ref: "TC2035 deck 07 Redes neuronales convolucionales (Batch Normalization, parámetros no entrenables); deck 04 (normalización por lotes); notebook VGG_CNN_Act06; Ioffe and Szegedy, ICML 2015"
tags: [neural-networks-deep-learning, deep-learning, training]
---
## Definition
**Batch normalization (BN)** standardises each unit's (or each channel's) activations over the current mini-batch $\mathcal B=\{x_1,\dots,x_m\}$ and then re-scales them with two learned parameters:
$$
\mu_{\mathcal B}=\frac1m\sum_{i=1}^{m}x_i,\qquad
\sigma^2_{\mathcal B}=\frac1m\sum_{i=1}^{m}(x_i-\mu_{\mathcal B})^2,\qquad
\hat x_i=\frac{x_i-\mu_{\mathcal B}}{\sqrt{\sigma^2_{\mathcal B}+\epsilon}},\qquad
y_i=\gamma\,\hat x_i+\beta .
$$
$\hat x_i$ has mean 0 and variance about 1. $\epsilon$ (around $10^{-7}$ to $10^{-3}$) avoids division by zero. $\gamma$ (scale) and $\beta$ (shift) are learned by gradient descent, so the layer can undo the normalisation if that helps. In a convolutional layer the statistics are taken per channel, over the batch and all spatial positions.

**Inference.** During training BN keeps moving averages of $\mu_{\mathcal B}$ and $\sigma^2_{\mathcal B}$. At test time it uses these fixed population estimates, so a prediction does not depend on the other examples in the batch.

## Properties
### Trainable versus non-trainable parameters
Per normalised unit or channel BN stores 4 numbers: $\gamma$ and $\beta$ (trainable), and `moving_mean` and `moving_variance` (non-trainable, updated by averaging, not by gradient descent). So half of BN's parameters are not learned by backpropagation. In the course's Keras summary, BN layers with 24, 64 and 480 parameters contribute $24/2+64/2+480/2=284$ non-trainable parameters.

### Why it helps
- **Optimisation:** with each layer's inputs kept at a stable scale, much larger learning rates can be used without divergence, and training needs fewer epochs. This is one of the fixes that made deep nets trainable (see [[Vanishing Gradient Problem]]).
- **Less sensitivity to initialisation:** scaling a preceding weight matrix by $c$ leaves $\hat x$ unchanged.
- **Mild regularisation:** the batch statistics are noisy, which adds noise to every example's activations. This can reduce overfitting and sometimes replaces [[Dropout]].
- The original motivation was to reduce "internal covariate shift". Later work (Santurkar et al., 2018) attributes the gains mainly to a smoother loss landscape.

### Placement
<!-- UNVERIFIED: the course deck recommends BN after ReLU and says this has given better results so far; Ioffe and Szegedy (2015) place BN before the nonlinearity (on Wx, dropping the bias). Both orders are used in practice; check against the professor's intended answer. -->
The deck recommends BN after the ReLU and before the next layer (pooling or conv), while noting the debate. The original paper puts it before the nonlinearity, on $W\mathbf x$, with the layer's bias dropped because $\beta$ replaces it.

### Pitfalls
- Very small batches give unreliable statistics. Layer normalisation, which normalises over features within one example, is used instead in RNNs and Transformers.
- The model must be switched to inference mode at test time (Keras does this automatically).

### Input normalisation versus BN
Normalising the raw inputs once (min-max or z-score, see [[Data Scaling and Standardization]]) is a preprocessing step. BN repeats a learned standardisation inside the network at every layer where it is inserted.

## Examples
Batch $x=(1,\ 2,\ 3,\ 6)$ for one unit: $\mu_{\mathcal B}=3$, $\sigma^2_{\mathcal B}=3.5$, $\hat x\approx(-1.069,\ -0.535,\ 0,\ 1.604)$. With $\gamma=2$, $\beta=0.5$ the outputs are $y\approx(-1.64,\ -0.57,\ 0.5,\ 3.71)$.

## See also
[[Dropout]], [[Convolutional Neural Networks]], [[Vanishing Gradient Problem]], [[Regularization]], [[Data Scaling and Standardization]], [[Stochastic Gradient Descent]]
