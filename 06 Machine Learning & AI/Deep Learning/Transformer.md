---
title: "Transformer"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 4 - Redes secuenciales y Transformers"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-04 slides, notebook N1, propuesta section 4; Vaswani et al. (2017)"
tags: [models-tda, deep-learning, sequence-models, attention]
---

## Definition
A **Transformer** is a network built from stacked layers of [[Self-Attention|multi-head self-attention]] and position-wise feed-forward networks, with residual connections and layer normalisation, and no recurrence. One encoder layer maps $X\in\mathbb R^{L\times d}$ to
$$
\begin{aligned}
Z&=\operatorname{LayerNorm}\big(X+\operatorname{MultiHead}(X)\big),\\
X'&=\operatorname{LayerNorm}\big(Z+\operatorname{FFN}(Z)\big),\qquad \operatorname{FFN}(z)=W_2\,\operatorname{ReLU}(W_1z+b_1)+b_2 .
\end{aligned}
$$
(post-norm order, PyTorch's default `norm_first=False`). Because attention ignores order, a **positional encoding** is added to the inputs. The sinusoidal encoding is
$$
PE_{(pos,2i)}=\sin\frac{pos}{10000^{2i/d}},\qquad PE_{(pos,2i+1)}=\cos\frac{pos}{10000^{2i/d}} .
$$

## Properties
### Transformer for one-step forecasting
The course's time-series model: a linear layer lifts each scalar $y_{t-L},\dots,y_{t-1}$ to $d$ dimensions, the positional encoding is added, an encoder stack (`nn.TransformerEncoder`, e.g. $d=32$, 4 heads, 2 layers) processes the window, and a linear head reads the vector at the last position to give $\hat y_t$. No causal mask is needed because the window contains only the past. A one-layer variant exposes the attention weights so the lags it attends to can be inspected.

<!-- ADDED: canonical, not in course sources -->
### Why sinusoids
For each frequency $\omega_i=10000^{-2i/d}$ the pair $(\sin\omega_i p,\cos\omega_i p)$ at position $p+k$ is a rotation of the pair at $p$:
$$
\begin{pmatrix}\sin\omega_i(p+k)\\ \cos\omega_i(p+k)\end{pmatrix}=\begin{pmatrix}\cos\omega_ik&\sin\omega_ik\\-\sin\omega_ik&\cos\omega_ik\end{pmatrix}\begin{pmatrix}\sin\omega_ip\\ \cos\omega_ip\end{pmatrix},
$$
so a fixed linear map turns position $p$ into position $p+k$ for every $p$. This lets attention express relative offsets. The geometric range of wavelengths ($2\pi$ to $2\pi\cdot10^4$) gives each position a distinct code.

### Strengths and costs
Every pair of positions interacts directly, and the whole window is processed in parallel. The price is $O(L^2)$ attention cost and the need for more data: on short, smooth series with stable trend and seasonality, statistical models such as [[SARIMA Model|SARIMA]] or [[Holt-Winters Method|Holt-Winters]] often match or beat it at a fraction of the cost. The course's week-8 benchmark is designed to show this.

### Encoder-only use for text
The same encoder, applied to tokens instead of time steps, is the backbone of text [[Embeddings|embedding models]]: the per-token outputs are pooled into one vector.

## Examples
Positional encodings for $d=4$ (frequencies $1$ and $1/100$):
| $pos$ | $\sin(pos)$ | $\cos(pos)$ | $\sin(pos/100)$ | $\cos(pos/100)$ |
|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 |
| 1 | 0.841 | 0.540 | 0.010 | 1.000 |
| 2 | 0.909 | -0.416 | 0.020 | 1.000 |

The fast pair distinguishes neighbouring positions; the slow pair changes little over short ranges and separates distant ones.

## See also
[[Self-Attention]], [[Recurrent Neural Networks]], [[Long Short-Term Memory]], [[Embeddings]], [[InfoNCE Loss]]
