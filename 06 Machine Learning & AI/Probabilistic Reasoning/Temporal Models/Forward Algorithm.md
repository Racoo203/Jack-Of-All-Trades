---
title: "Forward Algorithm"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 3 - Razonamiento probabilistico a lo largo del tiempo"
unit: "Temporal Models"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 14 (filtering and prediction)"
tags: [reasoning-uncertainty, temporal-models, hidden-markov-models]
---
## Definition
**Filtering** computes the belief state $P(X_t\mid e_{1:t})$ of a [[Hidden Markov Model]] from all evidence so far. The **forward algorithm** does it recursively with the forward message $f_{1:t}=P(X_t\mid e_{1:t})$, starting from $f_{1:0}=P(X_0)$:
$$
f_{1:t+1}=\alpha\,O_{t+1}\,T^{\top}f_{1:t},
$$
where $T$ is the transition matrix, $O_{t+1}$ is the diagonal sensor matrix for the new evidence $e_{t+1}$, and $\alpha$ normalises the vector to sum to 1. Each step is **predict** ($T^{\top}f$) then **update** (multiply by the likelihoods and renormalise).

## Properties
### Derivation
$$
\begin{aligned}
P(X_{t+1}\mid e_{1:t+1})&=\alpha\,P(e_{t+1}\mid X_{t+1},e_{1:t})\,P(X_{t+1}\mid e_{1:t}) &&\text{(Bayes' theorem)}\\
&=\alpha\,P(e_{t+1}\mid X_{t+1})\,P(X_{t+1}\mid e_{1:t}) &&\text{(sensor Markov assumption)}\\
&=\alpha\,P(e_{t+1}\mid X_{t+1})\sum_{x_t}P(X_{t+1}\mid x_t)\,P(x_t\mid e_{1:t}) &&\text{(total probability, Markov property)}.
\end{aligned}
$$
The sum is the $j$-th entry of $T^{\top}f_{1:t}$, and multiplying by $P(e_{t+1}\mid X_{t+1}=j)$ for each $j$ is multiplication by $O_{t+1}$.

### Cost
Each update costs $O(S^2)$ time for $S$ states and needs only the previous message, so filtering runs in constant memory over an unbounded sequence. This is what an agent tracking a changing world needs.

### Prediction
With no new evidence, $P(X_{t+k+1}\mid e_{1:t})=T^{\top}P(X_{t+k}\mid e_{1:t})$: the same recursion without the update. As $k\to\infty$ it converges to the [[Stationary Distribution]] of the chain.

### Likelihood of the evidence
Without normalising, the message $\ell_{1:t}=P(X_t,e_{1:t})$ satisfies $\ell_{1:t+1}=O_{t+1}T^{\top}\ell_{1:t}$, and $P(e_{1:t})=\sum_{x_t}\ell_{1:t}(x_t)$. This is used to compare models and in Baum-Welch. In practice one keeps the normalised $f$ and sums the logarithms of the normalisers, which avoids underflow.

## Examples
Umbrella world ([[Hidden Markov Model]]): $T=\begin{pmatrix}0.7&0.3\\0.3&0.7\end{pmatrix}$, $P(u\mid r)=0.9$, $P(u\mid\neg r)=0.2$, prior $\langle0.5,0.5\rangle$ (order $\langle r,\neg r\rangle$).
- Day 1, umbrella: predict $\langle0.5,0.5\rangle$; update $\alpha\langle0.9\times0.5,\;0.2\times0.5\rangle=\langle0.818,0.182\rangle$.
- Day 2, umbrella: predict $T^{\top}\langle0.818,0.182\rangle=\langle0.627,0.373\rangle$; update $\alpha\langle0.9\times0.627,\;0.2\times0.373\rangle=\langle0.883,0.117\rangle$.

Rain becomes more likely because it persists ($0.7$) and the umbrella is evidence for it.

```python
import numpy as np
def forward(T, sensor, evidence, prior):
    f = prior.copy(); out = []
    for e in evidence:
        f = sensor[e] * (T.T @ f)   # sensor[e] = vector of P(e | X = i)
        f /= f.sum(); out.append(f)
    return out
```

## See also
[[Hidden Markov Model]], [[Forward-Backward Algorithm]], [[Viterbi Algorithm]], [[Kalman Filter]], [[Bayes' theorem]], [[Law of Total Probability]], [[Partially Observable Markov Decision Process]]
