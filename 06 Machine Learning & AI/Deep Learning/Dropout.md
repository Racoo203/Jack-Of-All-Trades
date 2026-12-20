---
title: "Dropout"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 4 - Aprendizaje profundo"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 07 Redes neuronales convolucionales (Dropout); notebooks VGG_CNN_Act05-07, mnist_convnet; Srivastava et al., JMLR 15 (2014)"
tags: [neural-networks-deep-learning, deep-learning, regularization]
---
## Definition
**Dropout** is a regularisation method for neural networks. During training, on every mini-batch, each unit of a layer is independently switched off (its output set to 0) with probability $p$, the **dropout rate**. A fresh random mask is drawn every time. At test time all units are kept.

**Inverted dropout** (the form Keras and PyTorch use). With mask $r_j\sim\text{Bernoulli}(1-p)$, the training output is
$$
\tilde h_j=\frac{r_j\,h_j}{1-p},
$$
and at test time $\tilde h_j=h_j$. The division by $1-p$ keeps the expected activation equal in training and testing: $\mathbb E[\tilde h_j]=\frac{(1-p)h_j}{1-p}=h_j$. The original paper instead scaled the weights by $1-p$ at test time, which is equivalent.

It applies to any type of network and is usually placed between FC layers or after convolutional blocks. Typical rates are $p=0.5$ for dense layers and $0.1$–$0.3$ after convolutions.

## Properties
### Why it regularises
- **No co-adaptation.** A unit cannot rely on any particular other unit being present, so it must learn features that are useful on their own.
- **Implicit ensemble.** Each mask defines a thinned sub-network, and a layer with $n$ units has $2^n$ of them, all sharing weights. Training samples one sub-network per step. Using all units with the activations scaled to their expectation approximates the geometric mean of the ensemble's predictions. For a single linear-softmax layer this approximation is exact.
- **Noise as a penalty.** For linear regression with input dropout, the expected loss equals the least-squares loss plus an $L_2$-type penalty $\frac{p}{1-p}\sum_j\beta_j^2\,\lVert\mathbf x_{\cdot j}\rVert^2$, a data-scaled ridge term (see [[Regularization]]).

### Practical effects
- Training accuracy drops and the training loss is noisier; validation accuracy should approach training accuracy. In VGG activity 5, adding dropout to 3 conv blocks shrank the train–validation gap.
- More epochs are needed, because each step trains only a sub-network.
- Combining it with [[Batch Normalization]] needs care: dropout changes the variance that BN sees at training versus test time. Common practice is to place dropout after BN, or to use a lower rate.
- It is not used on the output layer.

## Examples
Hidden activations $h=(2,\ 0.5,\ 1,\ 3)$ with $p=0.5$ and mask $r=(1,0,0,1)$: training output $\tilde h=(4,\ 0,\ 0,\ 6)$, test output $h$ unchanged. The average of $\tilde h_1$ over masks is $0.5\cdot4+0.5\cdot0=2=h_1$.

```python
x = layers.Flatten()(x)
x = layers.Dropout(0.5)(x)          # active only when training=True
outputs = layers.Dense(10, activation="softmax")(x)
```

## See also
[[Regularization]], [[Batch Normalization]], [[Convolutional Neural Networks]], [[Fully-connected Neural Networks]], [[Bias-Variance Tradeoff]]
