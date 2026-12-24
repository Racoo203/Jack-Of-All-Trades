---
title: "Variable Elimination"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 2 - Razonamiento probabilistico"
unit: "Bayesian Networks"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 13 (exact inference)"
tags: [reasoning-uncertainty, bayesian-networks, inference]
---
## Definition
**Variable elimination** answers an exact query $P(X\mid e)$ in a [[Bayesian Network]] by summing out the hidden variables one at a time, storing intermediate results so nothing is recomputed.

A **factor** is a table $f(Y_1,\dots,Y_k)$ of non-negative numbers over some variables. Two operations are needed:
- **Pointwise product** $f_1\times f_2$: a factor over the union of their variables, with $(f_1\times f_2)(y)=f_1(y_{1})\,f_2(y_{2})$ where $y_1,y_2$ are the restrictions of $y$.
- **Summing out** a variable $Y$: $\big(\sum_Y f\big)(z)=\sum_{y}f(y,z)$.

**Algorithm.**
1. Make one factor per CPT, with evidence variables fixed at their observed values.
2. For each hidden variable $H$ in a chosen **elimination order**: multiply only the factors that mention $H$, sum $H$ out, and put the new factor back in the pool.
3. Multiply the remaining factors (all over $X$) and normalise.

## Properties
### Correctness
Inference by enumeration computes
$$
P(X\mid e)=\alpha\sum_{h_1}\cdots\sum_{h_m}\prod_i P(x_i\mid\text{parents}(X_i)).
$$
Summation distributes over products of terms that do not involve the summed variable: $\sum_h f(z)\,g(h,z)=f(z)\sum_h g(h,z)$. Variable elimination is exactly this rearrangement applied one variable at a time, so it returns the same answer as enumeration.

### Complexity
Time and space are dominated by the largest factor created, which is exponential in its number of variables. That size depends on the elimination order.
- On a **polytree** (at most one undirected path between any two nodes), a good order keeps every factor no larger than a CPT, so the cost is linear in the size of the network.
- In general, exact inference in Bayesian networks is **[[NP-Hardness|NP-hard]]** (it can encode 3-SAT; counting the solutions makes it #P-hard). Finding the best elimination order is itself NP-hard; greedy heuristics such as "eliminate the variable that creates the smallest factor" work well in practice.
- Enumeration, by contrast, is $O(d^n)$ in time even on a chain, because it recomputes the same sub-sums.

### Irrelevant variables
Any variable that is not an ancestor of the query or of an evidence variable sums to 1 and can be removed before starting. In the burglary query $P(B\mid j)$, MaryCalls is irrelevant.

### Clustering (junction tree)
When many queries are needed on the same network, nodes are merged into a tree of clusters (junction tree) and messages are passed once to get every posterior marginal. Its cost is exponential in the largest cluster.

## Examples
Burglary network (CPTs in [[Bayesian Network]]), query $P(B\mid j,m)$:
$$
P(B\mid j,m)=\alpha\,P(B)\sum_e P(e)\sum_a P(a\mid B,e)\,P(j\mid a)\,P(m\mid a).
$$
1. Evidence turns the call CPTs into factors over $A$ alone: $f_J(A)=\langle0.90,0.05\rangle$, $f_M(A)=\langle0.70,0.01\rangle$.
2. Eliminate $A$: $f_1(B,E)=\sum_a P(a\mid B,E)f_J(a)f_M(a)$. For example $f_1(b,e)=0.95\times0.63+0.05\times0.0005=0.598525$.
3. Eliminate $E$: $f_2(B)=\sum_e P(e)f_1(B,e)$.
4. Multiply by $P(B)$ and normalise: $P(B\mid j,m)\approx\langle0.284,0.716\rangle$, the same as enumeration.

## See also
[[Bayesian Network]], [[D-separation]], [[Approximate Inference in Bayesian Networks]], [[Forward Algorithm]], [[Joint distribution]]
