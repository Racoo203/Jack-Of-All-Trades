---
title: "Federated Averaging (FedAvg)"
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
source_ref: "MA3001B activity Offline Cloud Computing and local_training.ipynb; Raúl's repository Offline-Cloud-Computing; McMahan et al., Communication-Efficient Learning of Deep Networks from Decentralized Data, AISTATS 2017"
tags: [cloud-computing, federated-learning, optimization]
---
## Definition
**FedAvg** combines the clients' models by averaging their weights, parameter by parameter, in proportion to their number of examples:
$$
w_{t+1}=\sum_{k=1}^K\frac{n_k}{n}\,w^k_{t+1},\qquad n=\sum_k n_k .
$$

**Algorithm**, with $E$ local epochs and step $\eta$:
1. The server fixes $w_0$.
2. In each round $t$ it sends $w_t$ to the clients.
3. Client $k$ starts at $w_t$ and runs $E$ epochs of [[Stochastic Gradient Descent]], which gives $w^k_{t+1}$.
4. The server averages.

If all the clients have the same $n_k$, it is the simple mean, which is what the class notebook computes.

## Properties
### With one local step it is ordinary gradient descent
Let each client take one step with its whole data set, $w^k_{t+1}=w_t-\eta\nabla F_k(w_t)$. Then
$$
w_{t+1}=\sum_k\frac{n_k}{n}\big(w_t-\eta\nabla F_k(w_t)\big)=w_t-\eta\sum_k\frac{n_k}{n}\nabla F_k(w_t)=w_t-\eta\nabla F(w_t).
$$
It is exactly a centralised step. For this the weights $n_k/n$ are necessary. FedAvg takes many local steps to communicate less, and then the equality is lost.

### Client drift
<!-- ADDED: canonical, not in source notes -->
With many local steps each client approaches *its own* minimum, and the average of the minima is not the minimum of the average. Take two clients with the same amount of data,
$$
F_1(w)=\tfrac12w^2,\qquad F_2(w)=\tfrac92(w-1)^2 .
$$
The global minimum satisfies $w+9(w-1)=0$, so $w^*=0.9$. With $\eta=0.1$, after $E$ local steps from $w$, client 1 is at $0.9^Ew$ and client 2 at $1-0.1^E(1-w)$. FedAvg stops changing at
$$
w_E=\frac{\tfrac12(1-0.1^E)}{1-\tfrac12(0.9^E+0.1^E)} .
$$

| $E$ | 1 | 2 | 5 | 10 | $\to\infty$ |
|---|---|---|---|---|---|
| $w_E$ | 0.900 | 0.839 | 0.709 | 0.606 | 0.500 |

More rounds do not correct it: it converges to the wrong point. It is reduced with fewer local steps, a decreasing $\eta$, or a term that holds the client near $w_t$ (**FedProx** adds $\frac\mu2\lVert w-w_t\rVert^2$ to the local loss). If all the clients had the same minimum, there would be no drift.

### All clients must start from the same model
A neural network can order its hidden neurons in many ways and compute the same function. Two networks trained from different random starts usually have different orders, and averaging them mixes neurons that do different things ([[Neuron Matching for Model Averaging]]).

> [!warning] The class notebook does not share the start
> `build.build_it()` is called again for each client, so each one starts from its own random weights. Its global model reaches 36% accuracy, although each local model passes 95%. The solution is to build one model, save `get_weights()`, and load it in all clients with `set_weights(...)`.

### Which weights to average
<!-- ADDED: canonical, not in source notes -->
`get_weights()` also returns values that are not trained, such as the running means of [[Batch Normalization]]. Averaging them mixes statistics of different populations, which is another difficulty when the clients are not alike.

## Examples
Effect of the start in the project of the course, with one round of 5 epochs, 4 clients and one seed:

| Start | Average of local models | FedAvg |
|---|---|---|
| Shared $w_0$ | 0.9793 | 0.9841 |
| Independent | 0.9783 | 0.5758 |

The local models are equally good. Only the average changes.

```python
import numpy as np

def fedavg(client_weights, client_sizes):
    total = sum(client_sizes)
    return [
        sum(n / total * layer for n, layer in zip(client_sizes, layers))
        for layers in zip(*client_weights)
    ]

w0 = build.build_it().get_weights()          # one start for everybody
# each client: model.set_weights(w0); model.fit(...); model.get_weights()
global_model.set_weights(fedavg(weights, sizes))
```

## See also
[[Federated Learning]], [[Neuron Matching for Model Averaging]], [[Adaptive Federated Optimization]], [[Stochastic Gradient Descent]], [[Steepest Descent]], [[Batch Normalization]]
