---
title: "Gated Recurrent Units"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 4 - Redes secuenciales y Transformers"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-04 slides, notebook N1, propuesta section 4; Cho et al. (2014)"
tags: [models-tda, deep-learning, sequence-models]
---

## Definition
A **gated recurrent unit** (GRU) is a [[Recurrent Neural Networks|recurrent]] cell with a single state $h_t$ and two gates. With $\sigma$ the logistic function,
$$
\begin{aligned}
z_t&=\sigma(W_z[h_{t-1},x_t]) &&\text{update gate}\\
r_t&=\sigma(W_r[h_{t-1},x_t]) &&\text{reset gate}\\
\tilde h_t&=\tanh(W[r_t\odot h_{t-1},x_t]) &&\text{candidate}\\
h_t&=(1-z_t)\odot h_{t-1}+z_t\odot\tilde h_t
\end{aligned}
$$
(biases omitted, as in the course slides).

## Properties
### Relation to the LSTM
The GRU merges the [[Long Short-Term Memory|LSTM]]'s forget and input gates into one update gate: the weights $1-z_t$ and $z_t$ sum to one, so keeping old memory and writing new memory are coupled. It has no separate cell state and no output gate. The reset gate $r_t$ decides how much of the past enters the candidate.

### Gradient flow
Along the direct path $\partial h_t/\partial h_{t-1}$ contains the term $\operatorname{diag}(1-z_t)$, so with $z_t\approx 0$ the state is copied forward and the gradient passes through, which mitigates the [[Vanishing Gradient Problem]].

### Parameter count
Three affine blocks: $3(Hn+H^2+2H)$ in PyTorch, which is $3360$ for $n=1$, $H=32$ ($3/4$ of the LSTM).

## Examples
Course exercise: with `hidden_size=32` and one input variable, `sum(p.numel() for p in model.parameters())` on `nn.RNN`, `nn.GRU` and `nn.LSTM` gives $1120$, $3360$ and $4480$. In practice GRU and LSTM forecasts are usually close; the GRU trains slightly faster.

## See also
[[Long Short-Term Memory]], [[Recurrent Neural Networks]], [[Vanishing Gradient Problem]], [[Transformer]]
