---
title: "Hidden Markov Model"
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
source_ref: "MA2014 Actividad PBL 3 spec (robot localisation); Ghahramani, An introduction to hidden Markov models and Bayesian networks (2001); Russell & Norvig, AIMA 4e, ch. 14"
tags: [reasoning-uncertainty, temporal-models, hidden-markov-models]
---
## Definition
A **hidden Markov model** (HMM) describes a system whose state $X_t\in\{1,\dots,S\}$ evolves in discrete time but is not observed; at each step we see evidence $E_t$ that depends on the current state. It is specified by
- a **transition model** $T_{ij}=P(X_{t+1}=j\mid X_t=i)$, an $S\times S$ row-stochastic [[Transition Matrix]];
- a **sensor (observation) model** $P(E_t=e\mid X_t=i)$, written for each observed $e_t$ as the diagonal matrix $O_t=\operatorname{diag}\big(P(e_t\mid X_t=1),\dots,P(e_t\mid X_t=S)\big)$;
- a **prior** $P(X_0)$.

Two assumptions make it an HMM: the **first-order [[Markov Property]]** $P(X_t\mid X_{0:t-1})=P(X_t\mid X_{t-1})$ and the **sensor Markov assumption** $P(E_t\mid X_{0:t},E_{1:t-1})=P(E_t\mid X_t)$. Both models are **stationary** (the same for all $t$). The joint distribution is
$$
P(X_{0:t},E_{1:t})=P(X_0)\prod_{k=1}^{t}P(X_k\mid X_{k-1})\,P(E_k\mid X_k),
$$
a [[Bayesian Network]] unrolled in time, with a single discrete state variable per step.

## Properties
### The four inference tasks
| Task | Query | Algorithm |
|---|---|---|
| Filtering (state estimation) | $P(X_t\mid e_{1:t})$ | [[Forward Algorithm]] |
| Prediction | $P(X_{t+k}\mid e_{1:t})$, $k>0$ | forward messages, then $k$ steps of $T^{\top}$ |
| Smoothing | $P(X_k\mid e_{1:t})$, $k<t$ | [[Forward-Backward Algorithm]] |
| Most likely explanation | $\arg\max_{x_{1:t}}P(x_{1:t}\mid e_{1:t})$ | [[Viterbi Algorithm]] |

Learning $T$ and the sensor model from unlabelled sequences uses the [[Expectation-Maximization Algorithm]] (the Baum-Welch algorithm), with forward-backward as the E-step.

### Long-run prediction
Predicting far ahead forgets the evidence: $P(X_{t+k}\mid e_{1:t})$ converges to the [[Stationary Distribution]] of the chain as $k\to\infty$ when the chain is ergodic ([[Ergodic Markov Chain]]).

### Relation to other temporal models
A **dynamic Bayesian network** (DBN) allows several state and evidence variables per time slice, with arbitrary within-slice and between-slice arcs. Every HMM is a DBN with one discrete state variable. Every discrete DBN can be converted to an HMM by merging its state variables into one, but the transition matrix then grows exponentially in the number of variables. A [[Kalman Filter]] is the corresponding model with continuous, linear-Gaussian states.

## Examples
**Robot localisation in a grid (PBL 3).** The state is the robot's free square. Each step the robot moves to a uniformly random neighbouring free square:
$$
T_{ij}=\begin{cases}1/\lvert N(i)\rvert,& j\in N(i)\\ 0,&\text{otherwise,}\end{cases}
$$
where $N(i)$ is the set of free neighbours of $i$. Four sensors report whether there is an obstacle to the N, E, S and W; each is wrong independently with probability $\varepsilon$. If the true surroundings of square $i$ differ from the reading $e_t$ in $d_{it}$ of the 4 bits (the **discrepancy**), then
$$
P(e_t\mid X_t=i)=(1-\varepsilon)^{4-d_{it}}\,\varepsilon^{d_{it}}.
$$
The prior is uniform over free squares. Small case: a corridor of three squares A-B-C with walls all around and $\varepsilon=0.1$. Reading "walls N, S, W" (NESW = 1011) has discrepancy 0 at A, 1 at B and 2 at C, so the likelihoods are $0.9^4=0.6561$, $0.9^3(0.1)=0.0729$ and $0.9^2(0.1)^2=0.0081$. After one reading the posterior is about $\langle0.890,\,0.099,\,0.011\rangle$: the robot is almost surely at the west end. Further moves and readings sharpen it with the [[Forward Algorithm]].

**Umbrella world** (AIMA): $X_t$ = rain today, $E_t$ = director carries an umbrella. $T=\begin{pmatrix}0.7&0.3\\0.3&0.7\end{pmatrix}$, $P(u\mid r)=0.9$, $P(u\mid\neg r)=0.2$. This example is worked through in [[Forward Algorithm]], [[Forward-Backward Algorithm]] and [[Viterbi Algorithm]].

## See also
[[Markov Property]], [[Transition Matrix]], [[Discrete-Time Markov Chain]], [[Bayesian Network]], [[Forward Algorithm]], [[Forward-Backward Algorithm]], [[Viterbi Algorithm]], [[Kalman Filter]], [[Partially Observable Markov Decision Process]], [[Recurrent Neural Networks]]
