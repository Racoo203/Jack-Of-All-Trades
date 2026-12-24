---
title: "Bayesian Network"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 2 - Razonamiento probabilistico"
unit: "Bayesian Networks"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2014 Actividad PBL 2 spec; Charniak, Bayesian Networks without Tears (AI Magazine 12(4), 1991); Russell & Norvig, AIMA 4e, ch. 13"
tags: [reasoning-uncertainty, bayesian-networks, probabilistic-graphical-models]
---
## Definition
A **Bayesian network** (belief network) over random variables $X_1,\dots,X_n$ is
1. a **directed acyclic graph** (DAG) with one node per variable, where an arrow $X_j\to X_i$ means $X_j$ directly influences $X_i$; and
2. for each node a **conditional probability table** (CPT) $P(X_i\mid \text{Parents}(X_i))$, one distribution over $X_i$ for each combination of parent values. A root node has just a prior $P(X_i)$.

The network represents the [[Joint distribution]]
$$
P(x_1,\dots,x_n)=\prod_{i=1}^{n}P\big(x_i\mid \text{parents}(X_i)\big).
$$

## Properties
### Why the product is the joint
Order the variables so parents come before children (a topological order of the DAG). The chain rule gives, exactly,
$$
P(x_1,\dots,x_n)=\prod_{i=1}^{n}P(x_i\mid x_{i-1},\dots,x_1).
$$
The network asserts the [[Conditional Independence]] $P(X_i\mid X_{i-1},\dots,X_1)=P(X_i\mid\text{Parents}(X_i))$ whenever $\text{Parents}(X_i)\subseteq\{X_1,\dots,X_{i-1}\}$. Substituting gives the product formula. So a Bayesian network is a joint distribution plus a set of conditional-independence claims.

### Local semantics and the Markov blanket
- Each node is conditionally independent of its **non-descendants** given its parents.
- Each node is conditionally independent of **all other nodes** given its **Markov blanket**: its parents, its children, and its children's other parents.

Both follow from [[D-separation]], which gives every independence the graph implies.

### Compactness
If each of $n$ Boolean nodes has at most $k$ parents, the CPTs hold at most $n2^k$ numbers, against $2^n-1$ for the full joint. With $n=30$ and $k=5$ that is 960 numbers instead of about $10^9$.

### Construction by node ordering
1. Choose an ordering $X_1,\dots,X_n$, ideally causes before effects.
2. For each $X_i$, choose as parents a minimal subset of $X_1,\dots,X_{i-1}$ that makes $X_i$ conditionally independent of the rest of them.
3. Write the CPT $P(X_i\mid\text{Parents}(X_i))$.

Any ordering yields a correct network, but a non-causal ("diagnostic") ordering usually needs more arcs and CPT entries that are hard to estimate.

### Learning the CPTs from data (PBL 2)
With complete data and a fixed graph, the maximum-likelihood CPT entries are relative frequencies:
$$
\hat P(X_i=x\mid \text{pa})=\frac{N(X_i=x,\ \text{pa})}{N(\text{pa})}.
$$
Continuous variables are discretised first (bins; see [[Feature Engineering]]). Combinations of parent values with few rows give unreliable estimates, and with zero rows the ratio is undefined. Adding a pseudocount (Laplace smoothing, a [[Dirichlet Distribution]] prior) fixes both. Learning the graph itself (structure learning) is a harder search problem.

### Inference
A query $P(X\mid e)$ can always be answered by enumeration over the product formula. [[Variable Elimination]] does it with far less repeated work, and when exact inference is too expensive one uses [[Approximate Inference in Bayesian Networks]].

## Examples
**Burglary network** (AIMA): Burglary and Earthquake are parents of Alarm; Alarm is the parent of JohnCalls and MaryCalls. Priors $P(b)=0.001$, $P(e)=0.002$. Alarm CPT: $P(a\mid b,e)=0.95$, $P(a\mid b,\neg e)=0.94$, $P(a\mid\neg b,e)=0.29$, $P(a\mid\neg b,\neg e)=0.001$. Calls: $P(j\mid a)=0.90$, $P(j\mid\neg a)=0.05$, $P(m\mid a)=0.70$, $P(m\mid\neg a)=0.01$. The network has 10 numbers instead of the joint's 31.

One full assignment: $P(j,m,a,\neg b,\neg e)=0.90\times0.70\times0.001\times0.999\times0.998\approx0.000628$.

A query by enumeration: $P(B\mid j,m)=\alpha\sum_{e}\sum_{a}P(B)P(e)P(a\mid B,e)P(j\mid a)P(m\mid a)=\alpha\langle0.000592,\,0.001492\rangle\approx\langle0.284,\,0.716\rangle$. Two calls raise the burglary probability from 0.001 to 0.284.

**PBL 2 pattern** (health data): add a derived Overweight column, discretise the continuous columns, fix the graph as a parent dictionary, estimate every CPT by counting, then query the network with different evidence and compare posteriors.

## See also
[[Joint distribution]], [[Conditional Independence]], [[D-separation]], [[Variable Elimination]], [[Approximate Inference in Bayesian Networks]], [[Naive Bayes Classifier]], [[Hidden Markov Model]], [[Decision Network]], [[Bayes' theorem]], [[Graph (Topology)]], [[Conditional Probability]]
