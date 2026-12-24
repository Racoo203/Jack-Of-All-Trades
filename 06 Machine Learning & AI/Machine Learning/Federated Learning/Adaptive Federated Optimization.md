---
title: "Adaptive Federated Optimization"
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
source_ref: "Raúl's repository Offline-Cloud-Computing (FedAdam); Reddi et al., Adaptive Federated Optimization, ICLR 2021"
tags: [cloud-computing, federated-learning, optimization]
---
## Definition
In each round the server receives the weights $w_k$ that the clients obtained from the global model $x_t$. **Adaptive federated optimization** (*FedOpt*) treats their mean change
$$
\Delta_t=\sum_k\frac{n_k}{n}(w_k-x_t)
$$
as if it were a gradient with the sign changed, and gives it to an optimizer *in the server*. With [[Adam Optimizer|Adam]] the method is called **FedAdam**:
$$
\begin{aligned}
m_t&=\beta_1m_{t-1}+(1-\beta_1)\Delta_t,\\
v_t&=\beta_2v_{t-1}+(1-\beta_2)\Delta_t^2,\\
x_{t+1}&=x_t+\eta\,\frac{m_t}{\sqrt{v_t}+\tau},
\end{aligned}
$$
with operations by component. The start is $m_{-1}=0$ and $v_{-1}\ge\tau^2$.

## Properties
### FedAvg is a particular case
If the server only adds the change with step 1,
$$
x_t+\Delta_t=x_t+\sum_k\frac{n_k}n w_k-x_t=\sum_k\frac{n_k}nw_k ,
$$
which is [[Federated Averaging (FedAvg)]]. There are then two optimizers, one in the client and one in the server, each with its own step.

### What the server's optimizer adds
- **Memory between rounds**: $m_t$ averages the changes, which reduces the noise of sampling different clients each time.
- **One step per parameter**: dividing by $\sqrt{v_t}$ makes the movements more equal. It helps when some parameters are rarely updated, such as the words that few clients use.

The clients need to keep nothing between rounds, so it also works with clients that take part only once.

### The role of $\tau$
$\tau$ limits the adaptation: with a large $\tau$ the denominator is almost constant and all parameters move in proportion to $m_t$. In ordinary Adam the corresponding constant only avoids dividing by zero. Here it is larger (the project uses $10^{-3}$) and is a parameter to adjust. Unlike ordinary Adam, this version has no bias correction.

### The scale of the step changes
In FedAvg the step of the server is 1. In FedAdam each parameter moves approximately $\eta$ in each round, whatever the size of $\Delta_t$. So $\eta$ must be chosen again, with validation data and not with the test set.

## Examples
**One round.** $\Delta=(0.1,\ 0.001)$, $\eta=0.01$, $\beta_1=0.9$, $\beta_2=0.99$, $\tau=10^{-3}$ and $v_{-1}=\tau^2$. The steps are $(0.00905,\ 0.0005)$. The changes differed by a factor of 100 and the steps by a factor of 18.

**The course project** (5 rounds of one epoch, 4 equal clients, 3 seeds):

| Server | Accuracy |
|---|---|
| FedAvg | 0.9858 ± 0.0005 |
| FedAdam, $\eta=0.01$ | 0.9793 ± 0.0007 |

FedAdam was worse. The validation accuracy for $\eta=0.001,\,0.003,\,0.01,\,0.03,\,0.1$ was 0.850, 0.957, 0.980, 0.978 and 0.099, so it depends strongly on $\eta$.

A likely explanation, which the project did not test: with equal clients that all take part, the mean change already points in a good direction, and limiting each parameter to about $\eta$ per round makes the model advance less in five rounds. The advantages of the method belong to another situation, with different clients, few of them in each round and parameters that are rarely updated.

## See also
[[Federated Averaging (FedAvg)]], [[Federated Learning]], [[Adam Optimizer]], [[Stochastic Gradient Descent]], [[Hyperparameter Search]]
