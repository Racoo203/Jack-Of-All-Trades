---
title: "Neuron Matching for Model Averaging"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Offline Cloud Computing (federated learning)"
unit: "Federated Learning"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's repository Offline-Cloud-Computing (matched averaging); Wang et al., FedMA, ICLR 2020; Ainsworth et al., Git Re-Basin, ICLR 2023"
tags: [cloud-computing, federated-learning, neural-networks]
---
## Definition
**Neuron matching** reorders the hidden neurons of each network so that they correspond to those of a reference, *before* averaging the weights. It makes it possible to average networks that did not start from the same point, where [[Federated Averaging (FedAvg)]] fails.

It is the idea of FedMA and of *Git Re-Basin*. The version in the course project aligns everything with client 0, layer by layer.

## Properties
### Reordering does not change the network
Take a hidden layer $h=\sigma(Wx+b)$ followed by $y=Vh+c$, where $\sigma$ acts on each component, and a permutation matrix $P$. Replace
$$
W'=PW,\qquad b'=Pb,\qquad V'=VP^\top .
$$
Since $\sigma$ is applied component by component, $\sigma(Pz)=P\sigma(z)$. Therefore
$$
V'\sigma(W'x+b')+c=VP^\top P\,\sigma(Wx+b)+c=V\sigma(Wx+b)+c .
$$
The function is the same. With $m$ hidden neurons there are $m!$ equivalent orders, and training from different starts reaches different ones. The output layer is not reordered, because its neurons are the classes.

### Finding the order
Let $a_j$ be the input weights of neuron $j$ in the reference, with its bias, and $b_l$ those of neuron $l$ in the client. We look for the permutation that makes them most similar,
$$
\max_\pi\sum_{j=1}^m\langle a_j,b_{\pi(j)}\rangle .
$$
Permuting does not change $\sum_l\lVert b_l\rVert^2$, so this is the same as minimising the distance $\sum_j\lVert a_j-b_{\pi(j)}\rVert^2$. It is an [[Assignment Problem]], solved exactly in $O(m^3)$ and not by trying the $m!$ orders.

### Layer by layer
The permutation of one layer must also be applied to the inputs of the next, and only then is the next one matched. After a `Flatten`, each channel occupies several inputs (16, for $4\times4$ maps), and all of them move together.

Solving layer by layer does not guarantee the best global order: finding it for the whole network is a hard problem.

### It does not repair everything
- If the two networks learned *different features*, no order makes them equal.
- With *ReLU*, scaling the input weights of a neuron by $c>0$ and dividing its output weights by $c$ also leaves the function equal. A permutation does not correct this.
- If the clients already share the start, the neurons are still in the same places and the matching changes nothing.

## Examples
**By hand.** Two networks with two ReLU neurons and no bias, $f(x)=\sum_j v_j\max(w_jx,0)$:

| | $w$ | $v$ |
|---|---|---|
| Network A | $(1,-1)$ | $(1,-1)$ |
| Network B | $(-1,1)$ | $(-1,1)$ |

Both compute $f(x)=x$. The average has $w=(0,0)$ and $v=(0,0)$, so it computes $f(x)=0$: two perfect networks give a useless one. The products $\langle a_j,b_l\rangle$ are $\begin{pmatrix}-1&1\\1&-1\end{pmatrix}$, the best assignment exchanges the neurons of B, and the average is again $f(x)=x$.

**In the course project** (LeNet, 4 clients, one round, one seed):

| Start | FedAvg | With matching |
|---|---|---|
| Independent | 0.5758 | 0.8814 |
| Shared | 0.9841 | 0.9841 |

Matching recovers most of what was lost, but does not reach the local models (0.9783). Sharing the start is simpler and better. Matching is for when that is no longer possible.

```python
import numpy as np
from scipy.optimize import linear_sum_assignment

def match_layer(W_ref, W, V):
    """W: (inputs, neurons), V: (neurons, outputs), as in Keras."""
    _, order = linear_sum_assignment(W_ref.T @ W, maximize=True)
    return W[:, order], V[order, :]
```

## See also
[[Federated Averaging (FedAvg)]], [[Federated Learning]], [[Assignment Problem]], [[Neural Networks]], [[Fully-connected Neural Networks]], [[Convolutional Layer]]
