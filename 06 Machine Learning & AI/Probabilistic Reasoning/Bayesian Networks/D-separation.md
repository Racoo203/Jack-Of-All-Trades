---
title: "D-separation"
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
source_ref: "Russell & Norvig, AIMA 4e, ch. 13; Koller & Friedman, Probabilistic Graphical Models, ch. 3"
tags: [reasoning-uncertainty, bayesian-networks, probabilistic-graphical-models]
---
## Definition
In a [[Bayesian Network]], consider an undirected path (trail) between nodes $X$ and $Y$, and a set $Z$ of observed nodes. Each consecutive triple $A - B - C$ on the trail is one of:

| Triple | Shape | Blocked when |
|---|---|---|
| chain | $A\to B\to C$ | $B\in Z$ |
| fork (common cause) | $A\leftarrow B\to C$ | $B\in Z$ |
| collider (common effect, v-structure) | $A\to B\leftarrow C$ | neither $B$ nor any descendant of $B$ is in $Z$ |

A trail is **active** given $Z$ if none of its triples is blocked. $X$ and $Y$ are **d-separated** by $Z$ if every trail between them is blocked. Sets of nodes: every trail between any member of one set and any member of the other is blocked.

## Properties
### Soundness and completeness
- **Soundness.** If $X$ and $Y$ are d-separated by $Z$, then $X\perp Y\mid Z$ in *every* distribution that factorises over the graph.
- **Completeness (weak).** If they are not d-separated, there is at least one distribution factorising over the graph in which $X$ and $Y$ are dependent given $Z$.

So d-separation reads off exactly the [[Conditional Independence]] statements implied by the graph alone, without looking at the CPTs.

### Why each case behaves as it does
- **Chain** $A\to B\to C$: $P(c\mid a,b)=P(c\mid b)$ directly from the factorisation $P(a)P(b\mid a)P(c\mid b)$, so knowing $B$ cuts the flow. Without $B$, $A$ changes $B$, which changes $C$.
- **Fork** $A\leftarrow B\to C$: $P(a,c\mid b)=P(b)P(a\mid b)P(c\mid b)/P(b)=P(a\mid b)P(c\mid b)$.
- **Collider** $A\to B\leftarrow C$: $P(a,c)=\sum_b P(a)P(c)P(b\mid a,c)=P(a)P(c)$, so $A\perp C$ marginally. Given $B$, the term $P(b\mid a,c)$ no longer sums to 1 and couples $A$ and $C$. This is **explaining away**: once the effect is known, evidence for one cause lowers belief in the other.

### Consequences
- **Local Markov property:** a node is d-separated from its non-descendants by its parents.
- **Markov blanket:** a node is d-separated from every other node by its parents, its children, and its children's other parents. The co-parents are needed because conditioning on a child opens the collider at it.

### Checking it algorithmically
The "Bayes ball" or reachability algorithm decides d-separation in time linear in the size of the graph. An equivalent test: take the subgraph of $X$, $Y$, $Z$ and their ancestors, "moralise" it (marry parents of a common child, drop directions), delete $Z$, and check whether $X$ and $Y$ are still connected.

## Examples
In the burglary network (Burglary → Alarm ← Earthquake; Alarm → JohnCalls, MaryCalls):
- JohnCalls $\perp$ MaryCalls $\mid$ Alarm (fork at Alarm, observed).
- Burglary $\perp$ Earthquake with nothing observed (collider at Alarm, unobserved).
- Burglary and Earthquake are dependent given Alarm, and also given only JohnCalls (a descendant of the collider).

Explaining away, numerically, with the CPTs in [[Bayesian Network]]: $P(b\mid a)\approx0.374$, but $P(b\mid a,e)\approx0.003$. The earthquake explains the alarm, so the burglary becomes unlikely again.

## See also
[[Bayesian Network]], [[Conditional Independence]], [[Variable Elimination]], [[Joint distribution]], [[Graph (Topology)]]
