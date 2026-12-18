---
title: "Self-Attention"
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
**Self-attention** maps a sequence of $L$ vectors (rows of $X\in\mathbb R^{L\times d}$) to a new sequence in which each position is a weighted average of all positions. Each position produces a query, a key and a value:
$$
Q=XW_Q,\quad K=XW_K,\quad V=XW_V,\qquad \operatorname{Attention}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V,
$$
with the softmax applied row by row. Row $i$ of the weight matrix $A=\operatorname{softmax}(QK^\top/\sqrt{d_k})$ says how much position $i$ attends to each position $j$; the weights are positive and sum to 1. The score between $i$ and $j$ is the [[Dot Product|dot product]] of query $i$ and key $j$.

## Properties
### Why divide by $\sqrt{d_k}$
<!-- ADDED: canonical, not in course sources -->
If the entries of $q$ and $k$ are independent with mean 0 and variance 1, then $q^\top k=\sum_{m=1}^{d_k}q_mk_m$ has mean 0 and variance $d_k$. Without scaling, large $d_k$ pushes the scores to large magnitudes, the softmax saturates (one weight near 1, the rest near 0) and its gradient nearly vanishes. Dividing by $\sqrt{d_k}$ restores unit variance.

### Multi-head attention
$h$ heads run attention in parallel with their own projections of size $d_k=d/h$, and their outputs are concatenated and projected back: $\operatorname{MultiHead}(X)=[\text{head}_1,\dots,\text{head}_h]W_O$. Different heads can attend to different lags or patterns. In PyTorch `nhead` must divide `d_model`.

### Order and masks
Attention is permutation-equivariant: permuting the rows of $X$ permutes the output the same way, so the model has no notion of order. A [[Transformer]] adds a positional encoding to fix this. For multi-step generation, a causal mask sets the scores $j>i$ to $-\infty$ so a position cannot see the future. For one-step forecasting from a window of past values no mask is needed, since the whole window is already past.

### Cost and path length
Computing $QK^\top$ costs $O(L^2d)$ time and $O(L^2)$ memory, against $O(Ld^2)$ for a recurrent layer. Any two positions are connected by a path of length 1, which avoids the [[Vanishing Gradient Problem]] of recurrence.

### Attention weights versus PACF
In week 6 the course overlays the last row of the attention matrix (which lags the final step attends to) on the absolute [[Autocorrelation Function|PACF]]. They need not agree: the PACF measures partial linear dependence, while an attention weight is a learned mixing coefficient, not a measure of causal importance.

## Examples
Take three tokens $x_1=(1,0)$, $x_2=(0,1)$, $x_3=(1,1)$ with $W_Q=W_K=W_V=I$ and $d_k=2$. The scaled scores are
$$
\frac{QK^\top}{\sqrt2}=\begin{pmatrix}0.707&0&0.707\\0&0.707&0.707\\0.707&0.707&1.414\end{pmatrix},
$$
and the row softmax gives the weights $(0.401,0.198,0.401)$, $(0.198,0.401,0.401)$, $(0.248,0.248,0.503)$. The outputs are $(0.802,0.599)$, $(0.599,0.802)$ and $(0.752,0.752)$: each token moves toward the tokens it is most similar to.

## See also
[[Transformer]], [[Recurrent Neural Networks]], [[Embeddings]], [[Dot Product]]
