---
title: "Federated Learning"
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
source_ref: "MA3001B activity Offline Cloud Computing and local_training.ipynb; Raúl's repository Offline-Cloud-Computing; McMahan et al. 2017; Kairouz et al. 2021"
tags: [cloud-computing, federated-learning, privacy]
---
## Definition
**Federated learning** trains one model with data held by several **clients** (hospitals, phones, banks) without collecting the data in one place. What travels is the model.

Client $k$ has $n_k$ examples and the loss $F_k(w)=\frac1{n_k}\sum_{i\in P_k}\ell(w;x_i,y_i)$. With $n=\sum_k n_k$, the aim is
$$
\min_w F(w)=\sum_{k=1}^K\frac{n_k}{n}F_k(w),
$$
which is exactly the average loss over all the examples. The objective does not change: what changes is who can see which part.

## Properties
### One round
1. The server sends the current model $w_t$ to the clients, or to a sample of them.
2. Each client trains from $w_t$ with its own data.
3. Each client returns its weights $w^k_{t+1}$.
4. The server combines them into $w_{t+1}$, and the round repeats.

The basic combination is [[Federated Averaging (FedAvg)]]. When the clients did not start from the same model, see [[Neuron Matching for Model Averaging]]. More elaborate servers are in [[Adaptive Federated Optimization]].

### Difference with distributed training
| | In one data centre | Federated |
|---|---|---|
| Who divides the data | the engineer, at random | reality |
| Data of the clients | similar | often different (non-IID) |
| Bottleneck | computation | communication |
| Clients | always there | come and go |

**Non-IID** means that the clients do not have the same distribution: each person writes with a different hand, and one hospital sees more children. Splitting MNIST in equal strata, as in class, is the easy case.

### Not sending the data is not the same as privacy
<!-- ADDED: canonical, not in source notes -->
The weights and gradients depend on the data, and part of the data can sometimes be rebuilt from them. Two protections are added:
- **Secure aggregation**: the server only sees the sum. Clients $i<j$ share a random number $s_{ij}$; one adds it and the other subtracts it, and in the sum everything cancels:
$$
\sum_k\Big(w_k+\sum_{j>k}s_{kj}-\sum_{j<k}s_{jk}\Big)=\sum_k w_k .
$$
- **[[Differential Privacy]]**: each contribution is limited in size and noise is added, so that the result barely depends on one person. It costs accuracy.

### Communication can cost more than the data
<!-- ADDED: canonical, not in source notes -->
A model with $P$ parameters of 4 bytes and $K$ clients moves $8KPR$ bytes in $R$ rounds, down and up. It has to be compared with sending the data once.

### Clients can cheat
<!-- ADDED: canonical, not in source notes -->
A client can send false weights, by mistake or on purpose, and one is enough to spoil an average. The median of each coordinate, or removing extreme values, resists better.

## Examples
**The project of the course.** MNIST divided into 4 equal strata of 15,000 images, a LeNet of 431,080 parameters, 5 epochs per client. Accuracy on the 10,000 test images:

| Model | Accuracy |
|---|---|
| Average of the 4 local models, each one alone | 0.9793 |
| Global with FedAvg, same start, 1 round | 0.9841 |
| Global with FedAvg, 5 rounds of 1 epoch (3 seeds) | 0.9858 |
| Trained with all the data together | 0.9878 |

The global model improves on the local ones and stays 0.2 points below the centralised one. With one seed in most rows, differences of a few tenths may be chance. The centralised model also used all 60,000 images, while each client kept 10% for validation.

**Traffic.** Five rounds with four clients move $8\cdot4\cdot431{,}080\cdot5\approx69$ MB. The 60,000 images, one byte per pixel, are 47 MB. Here federating costs *more* communication than sending the data: the reason for doing it is not to move the data, and not to save traffic.

## See also
[[Federated Averaging (FedAvg)]], [[Neuron Matching for Model Averaging]], [[Adaptive Federated Optimization]], [[Differential Privacy]], [[Data Ethics and Privacy]], [[Stochastic Gradient Descent]], [[Cloud Computing]]
