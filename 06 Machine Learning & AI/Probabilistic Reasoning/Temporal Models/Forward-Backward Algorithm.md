---
title: "Forward-Backward Algorithm"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 3 - Razonamiento probabilistico a lo largo del tiempo"
unit: "Temporal Models"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2014 Actividad PBL 3 spec (smoothing function); Russell & Norvig, AIMA 4e, ch. 14 (smoothing)"
tags: [reasoning-uncertainty, temporal-models, hidden-markov-models]
---
## Definition
**Smoothing** computes $P(X_k\mid e_{1:t})$ for a past step $0\le k<t$ of a [[Hidden Markov Model]], using evidence from both before and after $k$. The **forward-backward algorithm** computes it for every $k$ at once:
$$
P(X_k\mid e_{1:t})=\alpha\,f_{1:k}\times b_{k+1:t},
$$
where $\times$ is the elementwise product, $f_{1:k}=P(X_k\mid e_{1:k})$ comes from the [[Forward Algorithm]], and the **backward message** $b_{k+1:t}=P(e_{k+1:t}\mid X_k)$ satisfies
$$
b_{k+1:t}=T\,O_{k+1}\,b_{k+2:t},\qquad b_{t+1:t}=\mathbf 1 .
$$

## Properties
### Derivation of the split
$$
\begin{aligned}
P(X_k\mid e_{1:t})&=\alpha\,P(X_k\mid e_{1:k})\,P(e_{k+1:t}\mid X_k,e_{1:k}) &&\text{(Bayes' theorem on } e_{k+1:t})\\
&=\alpha\,f_{1:k}\times P(e_{k+1:t}\mid X_k) &&\text{(future evidence depends on the past only through } X_k).
\end{aligned}
$$

### Derivation of the backward recursion
$$
\begin{aligned}
P(e_{k+1:t}\mid X_k)&=\sum_{x_{k+1}}P(e_{k+1:t}\mid X_k,x_{k+1})\,P(x_{k+1}\mid X_k)\\
&=\sum_{x_{k+1}}P(e_{k+1}\mid x_{k+1})\,P(e_{k+2:t}\mid x_{k+1})\,P(x_{k+1}\mid X_k),
\end{aligned}
$$
using [[Conditional Independence]] of $e_{k+1}$ and $e_{k+2:t}$ given $x_{k+1}$. In matrix form this is $T\,O_{k+1}\,b_{k+2:t}$.

### Algorithm and cost
1. Forward pass: compute and store $f_{1:1},\dots,f_{1:t}$.
2. Backward pass: from $b=\mathbf 1$, for $k=t,\dots,1$ output $\alpha f_{1:k}\times b$ as the smoothed estimate at step $k$, then update $b\leftarrow T\,O_{k}\,b$.

Time $O(S^2t)$, memory $O(St)$ for the stored forward messages. Smoothing a single step is $O(S^2t)$ as well; doing each step separately would be $O(S^2t^2)$. **Fixed-lag smoothing** (estimate $X_{t-d}$ online) avoids storing the whole sequence.

### Why smoothing helps
The smoothed estimate uses more evidence, so it is never worse on average than the filtered one; it is what you want offline, such as reconstructing the robot's whole path after a run.

### Smoothed marginals are not a path
Taking $\arg\max_x P(X_k=x\mid e_{1:t})$ at each $k$ can give an impossible sequence (two consecutive squares that are not neighbours). The most likely joint path is the job of the [[Viterbi Algorithm]].

## Examples
Umbrella world ([[Hidden Markov Model]]), umbrella seen on days 1 and 2; smooth day 1.
- Forward: $f_{1:1}=\langle0.818,0.182\rangle$.
- Backward: $b_{2:2}=T\,O_2\,\mathbf 1=T\langle0.9,0.2\rangle=\langle0.7(0.9)+0.3(0.2),\;0.3(0.9)+0.7(0.2)\rangle=\langle0.69,0.41\rangle$.
- Smoothed: $\alpha\langle0.818\times0.69,\;0.182\times0.41\rangle=\langle0.883,0.117\rangle$, up from the filtered $0.818$: the umbrella on day 2 is extra evidence of rain on day 1.

For the five-day sequence umbrella, umbrella, none, umbrella, umbrella, the smoothed probabilities of rain are $\langle0.867,0.820,0.307,0.820,0.867\rangle$, against filtered $\langle0.818,0.883,0.191,0.731,0.867\rangle$ (checked numerically).

## See also
[[Hidden Markov Model]], [[Forward Algorithm]], [[Viterbi Algorithm]], [[Expectation-Maximization Algorithm]], [[Conditional Independence]]
