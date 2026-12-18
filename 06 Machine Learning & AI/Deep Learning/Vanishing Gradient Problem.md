---
title: "Vanishing Gradient Problem"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 4 - Redes secuenciales y Transformers"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-04 slides, notebook N1, propuesta section 4"
tags: [models-tda, deep-learning, sequence-models, training]
---

## Definition
The **vanishing (or exploding) gradient problem** is the geometric decay (or growth) of the gradient as it is propagated back through many layers or time steps. In a [[Recurrent Neural Networks|recurrent network]] it means the loss gives almost no learning signal about inputs far in the past, so long-range dependencies are not learned.

## Properties
### Backpropagation through time
For $h_t=\tanh(a_t)$ with $a_t=W_x x_t+W_h h_{t-1}+b$, the [[Chain Rule (Multivariable)|chain rule]] gives, for a loss $\mathcal L$ that depends on $h_T$,
$$
\frac{\partial \mathcal L}{\partial h_k}=\frac{\partial \mathcal L}{\partial h_T}\prod_{t=k+1}^{T}\frac{\partial h_t}{\partial h_{t-1}},\qquad \frac{\partial h_t}{\partial h_{t-1}}=\operatorname{diag}\!\left(1-h_t^{2}\right)W_h .
$$
The gradient toward step $k$ is a product of $T-k$ Jacobians that all depend on the same matrix $W_h$.

<!-- ADDED: canonical, not in course sources -->
### Norm bound
Since $0<1-\tanh^2(\cdot)\le 1$, each Jacobian has operator norm at most $\lVert W_h\rVert_2$. Hence
$$
\left\lVert\frac{\partial \mathcal L}{\partial h_k}\right\rVert\le\left\lVert\frac{\partial \mathcal L}{\partial h_T}\right\rVert\,\lVert W_h\rVert_2^{\,T-k}.
$$
If $\lVert W_h\rVert_2<1$ the gradient vanishes at least geometrically in the distance $T-k$. If the largest [[Eigenvalues and Eigenvectors|eigenvalue]] of $W_h$ has modulus above 1 and the units are not saturated, the product can grow geometrically instead: the gradient explodes.

### Remedies
- **Exploding:** gradient clipping, rescaling the gradient when its norm exceeds a threshold (`clip_grad_norm_`, typical max norm 1.0).
- **Vanishing:** gated cells. The [[Long Short-Term Memory|LSTM]] cell state is updated additively, $c_t=f_t\odot c_{t-1}+i_t\odot\tilde c_t$, so $\partial c_t/\partial c_{t-1}=\operatorname{diag}(f_t)$; with forget gates near 1 the gradient passes almost unchanged. The [[Gated Recurrent Units|GRU]] does the same through $1-z_t$.
- **Avoiding recurrence:** [[Self-Attention]] connects any two positions in one step, so the path length between them is 1.

## Examples
Scalar case: $h_t=\tanh(w h_{t-1})$ with $w=0.5$. Each factor is at most $0.5$, so after 20 steps the gradient is scaled by at most $0.5^{20}\approx 9.5\times10^{-7}$. Even $w=0.9$ gives $0.9^{50}\approx 0.005$ after 50 steps. This is why the course's RNN with windows of $L=96$ stalls.

## See also
[[Recurrent Neural Networks]], [[Long Short-Term Memory]], [[Gated Recurrent Units]], [[Gradient]], [[Neural Networks]]
