---
title: "Online Search"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "4. Búsqueda con información parcial, incertidumbre y restricciones"
unit: "Search under Uncertainty"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC2032 contents page, unit 4 (Búsqueda en línea, entornos desconocidos); project stage 3 (crater descent with local sensing); Russell & Norvig, AIMA 4e, §4.5"
tags: [intelligent-agents, search, exploration, unknown-environments]
---
## Definition
An **offline** agent computes the whole solution before it acts. An **online** agent interleaves computing and acting: it acts, observes the result and then computes the next action. This is *necessary* in unknown environments, where the agent learns $\text{Result}(s,a)$ only by executing $a$ in $s$, and *useful* in dynamic ones, where long deliberation is penalised.

The agent knows $\text{Actions}(s)$, the action cost once the outcome is known, and the goal test. It may have a heuristic $h(s)$.

## Properties
### Competitive ratio
$$
\text{ratio}=\frac{\text{cost of the path actually travelled}}{\text{cost of the shortest path if the map were known}}.
$$
No algorithm has a bounded ratio in every state space: an adversary can build the space as the agent explores and put the obstacle where the agent goes. If some actions are irreversible the agent can also fall into a dead end. The usual assumption is a **safely explorable** space: some goal is reachable from every reachable state.

### Only local expansion
[[A-Star Search]] can jump from one node to another far away in the tree. A physical robot can only expand the state where it is standing, so depth-first order is natural. **Online depth-first search** tries every untried action and backtracks *physically*, which requires reversible actions. In the worst case it crosses each arc about twice.

### Hill climbing is already online
[[Hill Climbing]] keeps only the current state, but it cannot restart at random, because a robot cannot teleport. A **random walk** eventually finds a goal in a finite, safely explorable space, though it may need exponentially many steps.

### LRTA*
**Learning real-time A\*** adds memory to hill climbing. It keeps an estimate $H(s)$, initially $h(s)$. In state $s$:
1. For each action, estimate $c(s,a,s')+H(s')$, using $h(s)$ for untried actions.
2. Update $H(s)\leftarrow\min_a\,[c(s,a,s')+H(s')]$.
3. Execute the action that attains the minimum.

Raising $H$ fills in the local minima, so the agent leaves them. In a finite, safely explorable space it always reaches the goal, in $O(n^2)$ steps for $n$ states. The update is the [[Bellman equation]] applied at one state, which makes LRTA* a direct ancestor of [[Q-learning]].

## Examples
**LRTA\* on a corridor** $A-B-C-G$ with unit costs, start $B$, and $H(A)=0$, $H(B)=0$, $H(C)=1$, $H(G)=0$. For simplicity the neighbours are known.
- At $B$: via $A$, $1+0=1$; via $C$, $1+1=2$. Set $H(B)=1$ and go to $A$ (the wrong way).
- At $A$: only $B$, $1+1=2$. Set $H(A)=2$ and go to $B$.
- At $B$: via $A$, $3$; via $C$, $2$. Set $H(B)=2$ and go to $C$.
- At $C$: via $G$, $1$. Go to $G$.

It travels 4 steps against an optimum of 2, a competitive ratio of 2. Now $H(B)=2$ and $H(C)=1$ are exact, so a second trial goes straight to the goal.

**Crater descent** (project stage 3). The rover sees only the 8 neighbouring cells, so it is an online problem; the course solved it with [[Hill Climbing]] and [[Simulated Annealing]].

## See also
[[AND-OR Search]], [[Belief-State Search]], [[Hill Climbing]], [[Exploration vs Exploitation]], [[Q-learning]], [[Bellman equation]]
