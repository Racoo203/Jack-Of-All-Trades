---
title: "Adam Optimizer"
domain: "Optimization & Control"
course: "Nonlinear Programming"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Entrenamiento de redes neuronales"
unit: "Unconstrained Methods"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 03 Aprendizaje de redes neuronales (RMSprop, Adam, comparación de optimizadores, ¿cuál método utilizar?); Kingma and Ba, Adam: A Method for Stochastic Optimization, ICLR 2015 (arXiv:1412.6980); Hinton, CSC321 lecture 6 (RMSprop)"
tags: [neural-networks-deep-learning, numerical-methods, training]
---
## Definition
**Adam** (adaptive moment estimation) is a first-order stochastic optimiser that keeps an exponential moving average of the gradient (its first moment, which acts like momentum) and of the squared gradient (its second moment, which gives a per-parameter step size). With mini-batch gradient $\mathbf g_t=\nabla\ell_{B_t}(\theta_{t-1})$, $\mathbf m_0=\mathbf v_0=\mathbf 0$, and element-wise operations:
$$
\begin{aligned}
\mathbf m_t&=\beta_1\mathbf m_{t-1}+(1-\beta_1)\,\mathbf g_t, &
\mathbf v_t&=\beta_2\mathbf v_{t-1}+(1-\beta_2)\,\mathbf g_t^{2},\\
\hat{\mathbf m}_t&=\frac{\mathbf m_t}{1-\beta_1^{t}}, &
\hat{\mathbf v}_t&=\frac{\mathbf v_t}{1-\beta_2^{t}},\\
\theta_t&=\theta_{t-1}-\eta\,\frac{\hat{\mathbf m}_t}{\sqrt{\hat{\mathbf v}_t}+\epsilon}.
\end{aligned}
$$
The defaults are $\eta=10^{-3}$, $\beta_1=0.9$, $\beta_2=0.999$ and $\epsilon=10^{-8}$ (Keras uses $\epsilon=10^{-7}$).

## Properties
### Lineage: AdaGrad → RMSprop → Adam
- **AdaGrad** divides by $\sqrt{\sum_{s\le t}\mathbf g_s^2}$. Rarely updated parameters get larger steps, but the sum only grows, so the effective rate decays to zero.
- **RMSprop** (Hinton) replaces the sum by a moving average, $\mathbf v_t=\rho\mathbf v_{t-1}+(1-\rho)\mathbf g_t^2$ with $\theta_t=\theta_{t-1}-\eta\,\mathbf g_t/(\sqrt{\mathbf v_t}+\epsilon)$ and $\rho\approx0.9$. The step adapts to the recent gradient scale and does not die out. It can be combined with momentum.
- **Adam** = RMSprop's denominator + momentum's numerator + bias correction.

### Bias correction
<!-- ADDED: canonical, not in source notes -->
Unrolling with $\mathbf m_0=\mathbf 0$ gives $\mathbf m_t=(1-\beta_1)\sum_{s=1}^{t}\beta_1^{t-s}\mathbf g_s$. If the gradients are stationary with $\mathbb E[\mathbf g_s]=\mathbf g$, then
$$
\mathbb E[\mathbf m_t]=(1-\beta_1)\,\mathbf g\sum_{s=1}^{t}\beta_1^{t-s}=(1-\beta_1^{t})\,\mathbf g .
$$
So $\mathbf m_t$ is biased towards $0$ early on, by the factor $1-\beta_1^t$. Dividing by it makes $\hat{\mathbf m}_t$ unbiased. The same argument applies to $\mathbf v_t$ with $\beta_2$. Without the correction, with $\beta_2=0.999$, the first steps would divide by a tiny $\sqrt{\mathbf v_t}$ and be far too large.

### Scale invariance and step size
Multiplying the loss by $c>0$ multiplies both $\hat{\mathbf m}_t$ and $\sqrt{\hat{\mathbf v}_t}$ by $c$, so the update is unchanged (ignoring $\epsilon$). The ratio $\hat m/\sqrt{\hat v}$ is roughly bounded by 1 in magnitude, so each parameter moves at most about $\eta$ per step: $\eta$ is directly a trust-region size in parameter space. On the first step $\hat m_1=g_1$ and $\hat v_1=g_1^2$, so every parameter moves by almost exactly $\eta$ in the direction of $-\operatorname{sign}(g_1)$.

### Caveats
Adam's original convergence proof has a gap. Reddi et al. (2018) give a convex counterexample and the AMSGrad fix. In practice SGD with momentum sometimes generalises better on image tasks. AdamW decouples weight decay from the adaptive step, which matters when $L_2$ [[Regularization]] is used.

### Which optimizer (course advice)
- Know a few well rather than trying all of them.
- SGD with mini-batches and momentum is slower but well understood and has few hyperparameters.
- RMSprop, with or without momentum, is among the best general choices after Adam.
- Adam currently gives the best accuracy on many deep-learning problems and is the default.

## Examples
One parameter, constant gradient $g=0.5$, $\eta=0.01$, defaults otherwise:
- At $t=1$: $m_1=0.05$, $v_1=0.00025$, $\hat m_1=0.5$, $\hat v_1=0.25$, step $=0.01\cdot0.5/0.5=0.01$.
- Every later step is also about $0.01$ while the gradient stays constant. Plain SGD would step by $\eta g=0.005$, so Adam's step does not depend on the gradient's scale.

```python
model.compile(optimizer=keras.optimizers.Adam(learning_rate=1e-3),
              loss="sparse_categorical_crossentropy", metrics=["accuracy"])
```

## See also
[[Stochastic Gradient Descent]], [[Nesterov Momentum]], [[Steepest Descent]], [[Backpropagation]], [[Regularization]], [[Adaptive Federated Optimization]]
