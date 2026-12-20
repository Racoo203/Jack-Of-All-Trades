---
title: "Cross-Entropy Loss"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Entrenamiento de redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 03 Aprendizaje de redes neuronales (entropía cruzada binaria y categórica); Goodfellow, Bengio and Courville, Deep Learning (2016) §6.2.2"
tags: [neural-networks-deep-learning, deep-learning, training, information-theory]
---
## Definition
For a true distribution $\mathbf p$ and a predicted distribution $\mathbf q$ over $M$ classes, the **cross-entropy** is $H(\mathbf p,\mathbf q)=-\sum_k p_k\log q_k$. As a training loss, with one-hot targets $\mathbf y_i$ and predicted probabilities $\hat{\mathbf y}_i$ over $n$ examples:

**Categorical cross-entropy** (softmax output, one-of-$M$ classes):
$$
\mathcal L=-\frac1n\sum_{i=1}^{n}\sum_{k=1}^{M}y_{ik}\log\hat y_{ik}=-\frac1n\sum_{i=1}^{n}\log\hat y_{i,c_i},
$$
where $c_i$ is the true class of example $i$.

**Binary cross-entropy** (sigmoid output, $y_i\in\{0,1\}$, $\hat y_i=P(y_i=1)$):
$$
\mathcal L=-\frac1n\sum_{i=1}^{n}\big[y_i\log\hat y_i+(1-y_i)\log(1-\hat y_i)\big].
$$
Binary cross-entropy is also used per output for multi-label problems, with one sigmoid per label. The binary loss is the log-loss of [[Logistic Regression]].

## Properties
### It is the negative log-likelihood
If the network outputs $\hat y_{ik}=P_\theta(c_i=k\mid\mathbf x_i)$ and the examples are independent, the likelihood is $\prod_i\hat y_{i,c_i}$. Taking $-\frac1n\log$ gives exactly the categorical cross-entropy. Minimising it is therefore [[Maximum Likelihood Estimate|maximum likelihood]] estimation of a categorical model. With $K=2$ and a Bernoulli model it gives the binary form.

### Relation to entropy and KL divergence
$$
H(\mathbf p,\mathbf q)=H(\mathbf p)+D_{KL}(\mathbf p\,\Vert\,\mathbf q),
$$
because $-\sum p_k\log q_k=-\sum p_k\log p_k+\sum p_k\log\frac{p_k}{q_k}$. Here $H(\mathbf p)$ is the [[Shannon entropy]] of the targets, which does not depend on $\theta$. So minimising cross-entropy minimises the [[KL-divergence]] from the data distribution to the model. The loss is $\ge H(\mathbf p)$, with equality if and only if $\mathbf q=\mathbf p$. For one-hot targets $H(\mathbf p)=0$.

### Gradient with softmax: $\hat{\mathbf y}-\mathbf y$
<!-- ADDED: canonical, not in source notes -->
For one example with logits $\mathbf z$, $\hat{\mathbf y}=$ [[Softmax Function|softmax]]$(\mathbf z)$ and $\ell=-\sum_k y_k\log\hat y_k$, the softmax Jacobian $\partial\hat y_k/\partial z_j=\hat y_k(\delta_{kj}-\hat y_j)$ gives
$$
\frac{\partial\ell}{\partial z_j}=-\sum_k\frac{y_k}{\hat y_k}\,\hat y_k(\delta_{kj}-\hat y_j)=-y_j+\hat y_j\sum_k y_k=\hat y_j-y_j ,
$$
using $\sum_ky_k=1$. The sigmoid with binary cross-entropy gives the same form, $\partial\ell/\partial z=\hat y-y$. The gradient is "prediction minus target", with no extra $\sigma'(z)$ factor that could vanish. This is why cross-entropy trains sigmoid and softmax outputs much faster than MSE does: the MSE gradient carries $\sigma'(z)$, which is near zero when the unit is saturated and confidently wrong.

### Penalises confident mistakes without bound
$-\log\hat y\to\infty$ as $\hat y\to0$. A wrong prediction made with probability $0.99$ costs $\log100\approx4.6$, while a correct one at $0.99$ costs $0.01$. Implementations clip $\hat y$ to $[\epsilon,1-\epsilon]$, or better, compute the loss from the logits (`from_logits=True`) using log-sum-exp for numerical stability.

## Examples
**Categorical.** True class 1 with $\hat{\mathbf y}=(0.7,\ 0.2,\ 0.1)$: $\ell=-\log0.7=0.357$. If the true class were 2: $-\log0.2=1.609$. The gradient with respect to the logits for the first case is $(0.7-1,\ 0.2,\ 0.1)=(-0.3,\ 0.2,\ 0.1)$.

**Binary.** $y=(1,0,1)$, $\hat y=(0.9,\ 0.3,\ 0.6)$:
$$
\mathcal L=-\tfrac13\big[\log0.9+\log0.7+\log0.6\big]=0.324 .
$$

## See also
[[Loss Functions (Neural Networks)]], [[Softmax Function]], [[Logistic Regression]], [[Shannon entropy]], [[KL-divergence]], [[Maximum Likelihood Estimate]], [[Backpropagation]]
