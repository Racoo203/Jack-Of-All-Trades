---
title: "Recurrent Neural Networks"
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
tags: [models-tda, deep-learning, sequence-models]
---

## Definition
A **recurrent neural network** (RNN) processes a sequence $x_1,\dots,x_T$ one step at a time and carries a hidden state $h_t\in\mathbb R^{H}$ that summarises the past. The simple (Elman) RNN used in the course is
$$
h_t=\tanh\left(W_x x_t+W_h h_{t-1}+b\right),\qquad \hat y=W_y h_T+c,
$$
with $h_0=0$. The same weights $(W_x,W_h,b)$ are shared across all time steps, so the number of parameters does not depend on the sequence length. It is a [[Neural Networks|neural network]] unrolled in time; $\tanh$ is the usual [[Activation functions|activation]].

**Output patterns.**
- *Many-to-one*: only the last state $h_T$ feeds the output head. Used for one-step forecasting from a window of $L$ past values.
- *Many-to-many*: the state at every step feeds an output. Used for multi-step forecasting or sequence labelling.

## Properties
### Windowed forecasting set-up
To forecast a [[Time Series|time series]] $y_t$, build supervised pairs from sliding windows of length $L$: input $(y_{t-L},\dots,y_{t-1})$, target $y_t$. The train/test split must be chronological, and the scaler is fitted on the training part only, otherwise future information leaks into training (see [[Time Series Cross-Validation]]). Shuffling windows *inside* the training set is fine.

### Parameter count
With input size $n$ and hidden size $H$, PyTorch's `nn.RNN` has $W_x\in\mathbb R^{H\times n}$, $W_h\in\mathbb R^{H\times H}$ and two bias vectors, so
$$
\#\theta_{\text{RNN}} = Hn+H^2+2H .
$$
For $n=1$, $H=32$: $32+1024+64=1120$. A [[Gated Recurrent Units|GRU]] has three such blocks ($3360$) and an [[Long Short-Term Memory|LSTM]] four ($4480$), which is the 1 : 3 : 4 ratio the course uses.

### Long-range dependencies
Training uses backpropagation through time. The gradient that reaches a step $k$ positions back is a product of $k$ Jacobians, so it shrinks or blows up geometrically: the [[Vanishing Gradient Problem]]. In practice a simple RNN only learns short windows, which motivated gated cells ([[Long Short-Term Memory]], [[Gated Recurrent Units]]) and attention ([[Self-Attention]], [[Transformer]]).

## Examples
The course's opening problem: a simple RNN trained on a trending monthly series with long windows ($L=96$) reaches a flat, high loss, and its forecast is almost a straight line. A naive forecast $\hat y_t=y_{t-1}$ beats it by a wide margin. The lesson is that every network result must be compared with a naive baseline under a chronological split (see [[Forecast Accuracy Measures]]).

## See also
[[Long Short-Term Memory]], [[Gated Recurrent Units]], [[Vanishing Gradient Problem]], [[Transformer]], [[Neural Networks]], [[Time Series]]
