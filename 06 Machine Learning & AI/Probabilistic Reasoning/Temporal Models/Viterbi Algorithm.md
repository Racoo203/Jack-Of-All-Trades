---
title: "Viterbi Algorithm"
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
source_ref: "MA2014 Actividad PBL 3 spec (most_likely_sequence function); Russell & Norvig, AIMA 4e, ch. 14 (most likely sequence)"
tags: [reasoning-uncertainty, temporal-models, hidden-markov-models, dynamic-programming]
---
## Definition
The **Viterbi algorithm** finds the most likely state sequence of a [[Hidden Markov Model]] given the evidence,
$$
x^*_{1:t}=\arg\max_{x_{1:t}}P(x_{1:t}\mid e_{1:t})=\arg\max_{x_{1:t}}P(x_{1:t},e_{1:t}).
$$
Define the message $m_{1:k}(j)=\max_{x_{1:k-1}}P(x_{1:k-1},X_k=j,e_{1:k})$, the probability of the best path ending in state $j$ at step $k$. Then
$$
m_{1:1}(j)=P(e_1\mid j)\sum_i P(X_1=j\mid X_0=i)P(X_0=i),\qquad
m_{1:k+1}(j)=P(e_{k+1}\mid j)\,\max_{i}\big(T_{ij}\,m_{1:k}(i)\big),
$$
with a **back-pointer** $\psi_{k+1}(j)=\arg\max_i T_{ij}\,m_{1:k}(i)$. At the end take $x^*_t=\arg\max_j m_{1:t}(j)$ and follow the back-pointers: $x^*_k=\psi_{k+1}(x^*_{k+1})$.

## Properties
### Correctness (dynamic programming)
The joint factorises as $P(x_{1:k+1},e_{1:k+1})=P(x_{1:k},e_{1:k})\,P(x_{k+1}\mid x_k)\,P(e_{k+1}\mid x_{k+1})$. For a fixed last pair $(x_k,x_{k+1})$, only the first factor depends on $x_{1:k-1}$, so the best path to $x_{k+1}$ extends the best path to some $x_k$ (the principle of optimality, as in the [[Bellman equation]] and the [[Shortest Path Problem]]). Maximising over $x_k$ gives the recursion. It is the [[Forward Algorithm]] with the sum replaced by a max.

### Cost
Time $O(S^2t)$, memory $O(St)$ for the back-pointers. Brute force over all paths would be $O(S^t)$.

### Log space
Products of many probabilities underflow, so implementations work with $\log m$ and add log-probabilities; the argmax is unchanged because log is increasing.

### Most likely sequence ≠ sequence of most likely states
The smoothed marginals of the [[Forward-Backward Algorithm]] maximise each step separately and can produce a sequence with probability zero (an impossible transition). Viterbi maximises the whole sequence jointly.

## Examples
Umbrella world ([[Hidden Markov Model]]), evidence umbrella, umbrella, none, umbrella, umbrella; prior $\langle0.5,0.5\rangle$, order $\langle r,\neg r\rangle$.
- $m_{1:1}=\langle0.9\times0.5,\;0.2\times0.5\rangle=\langle0.45,0.10\rangle$.
- $m_{1:2}(r)=0.9\max(0.7\times0.45,\,0.3\times0.10)=0.2835$; $m_{1:2}(\neg r)=0.2\max(0.3\times0.45,\,0.7\times0.10)=0.027$. Both back-pointers point to $r$.
- Continuing: $m_{1:3}=\langle0.0198,0.0680\rangle$, $m_{1:4}=\langle0.0184,0.0095\rangle$, $m_{1:5}=\langle0.0116,0.0013\rangle$.
- Backtracking from $r$ at day 5 gives rain, rain, no rain, rain, rain (checked numerically).

## See also
[[Hidden Markov Model]], [[Forward Algorithm]], [[Forward-Backward Algorithm]], [[Dynamic programming]], [[Bellman equation]]
