---
title: "Activation functions"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 2 - Redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 02 Redes neuronales (funciones de activación, capa de salida); deck 07 (ReLU); Goodfellow, Bengio and Courville, Deep Learning (2016) §6.3"
tags: [neural-networks-deep-learning, deep-learning, neural-networks]
---
## Definition
An **activation function** $f:\mathbb R\to\mathbb R$ is applied element-wise to a neuron's linear combination $u=\mathbf w^\top\mathbf x$ to produce its output $f(u)$. It is the source of nonlinearity in a [[Neural Networks|neural network]]. Hidden layers usually share one activation, and the output layer uses one matched to the task.

| Name | $f(u)$ | Range | $f'(u)$ |
|---|---|---|---|
| step (Heaviside) | $1$ if $u\ge0$, else $0$ | $\{0,1\}$ | $0$ ($u\ne0$) |
| sign / bipolar step | $1$ if $u\ge0$, else $-1$ | $\{-1,1\}$ | $0$ ($u\ne0$) |
| piecewise linear | $\max(-1,\min(1,u))$ | $[-1,1]$ | $1$ on $(-1,1)$, else $0$ |
| logistic (sigmoid) | $\sigma(u)=\dfrac1{1+e^{-u}}$ | $(0,1)$ | $\sigma(u)(1-\sigma(u))$ |
| hyperbolic tangent | $\tanh u=\dfrac{e^u-e^{-u}}{e^u+e^{-u}}$ | $(-1,1)$ | $1-\tanh^2u$ |
| Gaussian (radial basis) | $e^{-u^2}$ | $(0,1]$ | $-2ue^{-u^2}$ |
| ReLU | $\max(0,u)$ | $[0,\infty)$ | $1$ if $u>0$, $0$ if $u<0$ |
| Leaky ReLU | $u$ if $u\ge0$, $\alpha u$ if $u<0$ | $\mathbb R$ | $1$ or $\alpha$ |
| PReLU | Leaky ReLU with $\alpha_k$ learned per neuron | $\mathbb R$ | $1$ or $\alpha_k$ |
| ELU | $u$ if $u\ge0$, $\alpha(e^u-1)$ if $u<0$ | $(-\alpha,\infty)$ | $1$ or $\alpha e^u$ |
| softplus | $\ln(1+e^u)$ | $(0,\infty)$ | $\sigma(u)$ |

For Leaky ReLU, usually $\alpha\in(0,1)$, for example $0.01$. The output-layer function [[Softmax Function|softmax]] acts on a whole vector, not element-wise.

## Properties
### Without a nonlinearity, depth is useless
If every layer used the identity, then $W^{(2)}(W^{(1)}\mathbf x+\mathbf b^{(1)})+\mathbf b^{(2)}=(W^{(2)}W^{(1)})\mathbf x+(W^{(2)}\mathbf b^{(1)}+\mathbf b^{(2)})$, which is again affine. By induction any stack of linear layers equals one linear layer, so it can only fit linear decision boundaries. Any non-polynomial activation makes the network a universal approximator (see [[Universal Approximation Theorem]]).

### Sigmoid derivative and saturation
$\sigma'(u)=\dfrac{e^{-u}}{(1+e^{-u})^2}=\sigma(u)\big(1-\sigma(u)\big)$, which has maximum $1/4$ at $u=0$ and tends to $0$ as $\lvert u\rvert\to\infty$. Likewise $\tanh'(u)\le1$ with equality only at $0$. Backpropagating through $L$ saturating layers multiplies $L$ such factors, which is the [[Vanishing Gradient Problem]]. Also $\tanh u=2\sigma(2u)-1$, so tanh is a rescaled, zero-centred sigmoid. Zero-centred outputs make the next layer's gradient steps less zig-zag.

### Rectifiers
- ReLU has derivative exactly $1$ on the active side, so it does not shrink gradients. It is cheap to compute, and it gives **sparse** activations: about half the units output $0$.
- The cost is **dying ReLU**: a unit whose input is negative for every example gets zero gradient and never recovers. Leaky ReLU, PReLU and ELU keep a small slope for $u<0$ to avoid this. ELU is also smooth at $0$ when $\alpha=1$ and pushes mean activations towards zero.
- Softplus is a smooth ReLU, and its derivative is the sigmoid.

### Choosing activations (course guidance)
- Hidden layers: ReLU or a variant in deep networks. Sigmoid or tanh are fine in shallow MLPs.
- Output layer: identity for regression, sigmoid for binary or multi-label classification, softmax for one-of-$K$ classification.
- The sigmoid is a smooth approximation of the step: $\sigma(cu)\to$ step as $c\to\infty$.

## Examples
For $u=(-2,\ 0,\ 3)$:
- $\sigma(u)\approx(0.119,\ 0.5,\ 0.953)$;
- $\tanh(u)\approx(-0.964,\ 0,\ 0.995)$;
- ReLU gives $(0,0,3)$;
- Leaky ReLU with $\alpha=0.1$ gives $(-0.2,0,3)$;
- ELU with $\alpha=1$ gives $(e^{-2}-1,0,3)\approx(-0.865,0,3)$.

The sigmoid's gradients there are $(0.105,\ 0.25,\ 0.045)$, while ReLU's are $(0,\ \text{undefined},\ 1)$. Libraries use $0$ at the kink.

## See also
[[Neural Networks]], [[Softmax Function]], [[Vanishing Gradient Problem]], [[Universal Approximation Theorem]], [[Logistic Regression]], [[Fully-connected Neural Networks]]
