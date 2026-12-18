---
title: "Long Short-Term Memory"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Semana 4 - Redes secuenciales y Transformers"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Models and TDA course repo (Models_MA3001B): semana-04 slides, notebook N1, propuesta section 4; Hochreiter and Schmidhuber (1997)"
tags: [models-tda, deep-learning, sequence-models]
---

## Definition
A **long short-term memory** (LSTM) cell is a [[Recurrent Neural Networks|recurrent]] cell with two states, the hidden state $h_t$ and the cell state $c_t$, and three sigmoid gates that decide what to forget, what to write and what to expose. With $[h_{t-1},x_t]$ the concatenation and $\sigma$ the logistic function,
$$
\begin{aligned}
f_t&=\sigma(W_f[h_{t-1},x_t]+b_f) &&\text{forget gate}\\
i_t&=\sigma(W_i[h_{t-1},x_t]+b_i) &&\text{input gate}\\
o_t&=\sigma(W_o[h_{t-1},x_t]+b_o) &&\text{output gate}\\
\tilde c_t&=\tanh(W_c[h_{t-1},x_t]+b_c) &&\text{candidate}\\
c_t&=f_t\odot c_{t-1}+i_t\odot\tilde c_t\\
h_t&=o_t\odot\tanh(c_t)
\end{aligned}
$$
where $\odot$ is the elementwise product.

## Properties
### Why it keeps long-range information
The cell state is updated additively, so
$$
\frac{\partial c_t}{\partial c_{t-1}}=\operatorname{diag}(f_t)
$$
along the direct path. When the network learns $f_t\approx 1$, the error signal flows back across many steps without the repeated multiplication by $W_h$ that causes the [[Vanishing Gradient Problem]] in a simple RNN. The gates are learned functions of the input, so the cell decides when to keep and when to reset its memory.

### Parameter count
Four affine maps (three gates plus the candidate), each with $Hn+H^2$ weights and, in PyTorch, two bias vectors: $4(Hn+H^2+2H)$. For $n=1$, $H=32$ this is $4480$, four times a simple RNN.

### Comparison
| Feature | Simple RNN | LSTM | GRU |
|---|---|---|---|
| States | $h$ | $h$ and $c$ | $h$ |
| Gates | 0 | 3 (forget, input, output) | 2 (update, reset) |
| Relative parameters | 1x | 4x | 3x |
| Typical use | short windows, baseline | long dependencies, more data | close to LSTM with fewer parameters |

## Examples
In the course notebook an LSTM with $H=32$ is trained on windows of the monthly CO2 series and compared against a naive forecast by RMSE and MAE on a chronological 80/20 split. Without differencing or [[Time Series - Trend and Seasonal Decomposition|decomposition]], the LSTM forecast flattens because it cannot extrapolate a trend outside the scaled training range. Week 5 fixes this by training on the differenced or STL-residual series and inverting the transformation before computing errors.

## See also
[[Gated Recurrent Units]], [[Recurrent Neural Networks]], [[Vanishing Gradient Problem]], [[Transformer]]
