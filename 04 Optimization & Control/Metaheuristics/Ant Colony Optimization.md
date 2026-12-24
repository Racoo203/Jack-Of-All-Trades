---
title: "Ant Colony Optimization"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "3. Inteligencia de enjambre"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Ant Systems; Actividad 5 (Sistema de hormigas); Actividad 7 (Colonia de hormigas: ruta más corta); Dorigo & Stützle, Ant Colony Optimization (2004)"
tags: [bioinspired-algorithms, metaheuristics, swarm-intelligence, combinatorial-optimization]
---
## Definition
**Ant colony optimization** (ACO) builds solutions to a combinatorial problem step by step. Artificial ants walk on a graph, and each choice is random, biased by two quantities on every edge $(i,j)$:
- the **pheromone** $\tau_{ij}$: what the colony has learned about the edge;
- the **visibility** $\eta_{ij}$: a fixed heuristic, usually $1/d_{ij}$.

**Ant System** (AS) is the original version. For the [[Traveling Salesman Problem]], ant $k$ at city $i$ moves to a city $j$ it has not visited with probability
$$
p_{ij}^k=\frac{\tau_{ij}^\alpha\,\eta_{ij}^\beta}{\sum_{l\in\text{allowed}_k}\tau_{il}^\alpha\,\eta_{il}^\beta}.
$$
When all $m$ ants have closed their tours, of lengths $L_1,\dots,L_m$, every edge is updated:
$$
\tau_{ij}\leftarrow\rho\,\tau_{ij}+\sum_{k=1}^m\Delta\tau_{ij}^k,\qquad
\Delta\tau_{ij}^k=\begin{cases}Q/L_k&\text{if ant }k\text{ used }(i,j)\\0&\text{otherwise.}\end{cases}
$$

> [!warning] Two conventions for $\rho$
> Here, as in the course deck, $\rho\in(0,1)$ is the fraction of pheromone that is **kept** (persistence). The deck calls it a parameter of "consumption", which suggests the opposite. Many texts and programs use $\rho$ for the fraction that **evaporates** and write $(1-\rho)\tau_{ij}$.

```
set tau = tau0 on every edge
repeat until stagnation or the maximum number of cycles:
    for each ant:
        start at a city; while cities remain, choose the next with p_ij; return to the start
    update tau with evaporation and the deposits Q/L_k
    remember the best tour found so far
```

## Properties
### Role of the parameters
| Parameter | If it is $0$ or very small | If it is very large |
|---|---|---|
| $\alpha$ | pheromone ignored: a randomised greedy method | early stagnation, all ants repeat one tour |
| $\beta$ | visibility ignored: slow start, poor tours | nearest-neighbour behaviour |
| $\rho$ (kept) | almost no memory | old, bad information persists |

$Q$ only sets the scale of the deposits. Multiplying $Q$ and $\tau_0$ by the same constant multiplies every $\tau_{ij}$ by it, and the constant cancels in $p_{ij}^k$. Only the ratio $\tau_0/Q$ matters.

<!-- ADDED: canonical, not in course sources -->
### Pheromone is bounded
Let $L^*$ be the optimal length. An edge receives at most $D=mQ/L^*$ per cycle, so
$$\tau_{ij}(t)\le\rho^t\tau_0+D\sum_{s=0}^{t-1}\rho^s\longrightarrow\frac{1}{1-\rho}\cdot\frac{mQ}{L^*}.$$
An edge that is never used decays as $\rho^t\tau_0$. If its pheromone becomes negligible, it is effectively lost, which is how stagnation happens.

<!-- ADDED: canonical, not in course sources -->
### Variants
- **Elitist AS:** the best tour so far also deposits.
- **MAX-MIN Ant System:** only the best ant deposits, and $\tau_{ij}\in[\tau_{\min},\tau_{\max}]$, so no edge is ever lost.
- **Ant Colony System:** a greedy choice with probability $q_0$, and local evaporation while the tour is built.

These versions, combined with a local search such as 2-opt, are the ones that compete on large instances. The deck reports that plain AS performs poorly on tours of more than 75 cities.

### Cost
One cycle takes $O(mn^2)$ time for $m$ ants and $n$ cities, plus $O(n^2)$ for evaporation.

### Where it applies
It applies to any problem whose solutions are built by adding components: routing, assignment, scheduling, colouring. The pheromone can be updated while the graph changes, which suits dynamic networks.

## Examples
**One cycle by hand** (graph of Actividad 5). Edges: $AB=3$, $BC=5$, $CD=5$, $BD=6$, $CE=7$, $DE=4$, $AE=21$. City $A$ has only two neighbours, so every tour uses $AB$ and $AE$. There are just two tours:
- $A\,B\,C\,D\,E\,A$, of length $3+5+5+4+21=38$, the optimum;
- $A\,B\,D\,C\,E\,A$, of length $3+6+5+7+21=42$.

Take $\alpha=1$, $\beta=2$, $\rho=0.5$, $Q=100$, $\tau_0=1$.
1. An ant at $B$ that came from $A$ can go to $C$ or $D$. The weights are $1/25$ and $1/36$, so $p_{BC}=0.59$ and $p_{BD}=0.41$.
2. Suppose two ants make the tour of 38 and one the tour of 42. The deposits are $100/38=2.632$ (twice) and $100/42=2.381$.
3. Update: $\tau_{BC}=0.5+2(2.632)=5.763$ and $\tau_{BD}=0.5+2.381=2.881$. Edge $AB$, used by all three, gets $8.144$.
4. In the next cycle, $p_{BC}=0.74$ and $p_{BD}=0.26$. The better tour is now more likely.

The graph is incomplete, so a walk can fail. An ant that goes $D\to B\to C\to E\to A$ has visited every city, but there is no road from $A$ back to $D$. Such walks are discarded or given a very large length.

**Car replacement as a shortest path** (Actividad 7). A car bought at the start of year $i$ is kept for 1 to 3 years. Node $j$ is the start of year $j$, and the edge cost is the replacement cost:

| Bought in year | 1 year | 2 years | 3 years |
|---|---|---|---|
| 1 | 4000 | 5400 | 9800 |
| 2 | 4300 | 6200 | 8700 |
| 3 | 4800 | 7100 | |
| 4 | 4900 | | |

There are 7 paths from node 1 to node 5. The best is $1\to3\to5$ with $5400+7100=12{,}500$; the next is $1\to2\to5$ with $12{,}700$.
- First step with equal pheromone and $\alpha=\beta=1$: the probabilities of keeping the first car 1, 2 or 3 years are $0.465$, $0.345$ and $0.190$. Visibility prefers the cheapest edge, which is not on the best path.
- With 4 ants, 100 cycles, $\tau_0=0.1$, $Q=1$ and 10% evaporation, all of 500 simulated runs found 12,500 at some point. The pheromone did not always end on that path, so the best solution must be recorded during the run.

With only 7 paths this is an exercise. The [[Shortest Path Problem]] is solved exactly in polynomial time.

## See also
[[Swarm Intelligence]], [[Traveling Salesman Problem]], [[Shortest Path Problem]], [[Metaheuristic]], [[Vehicle Routing Problem]], [[Bees Algorithm]], [[Particle Swarm Optimization]]
