---
title: "Metaheuristic"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "1. Complejidad y sistemas basados en la naturaleza"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Multimodal and Multi-objective Optimization (black-box optimisation); Eiben & Smith, Introduction to Evolutionary Computing (2e), ch. 1-3"
tags: [bioinspired-algorithms, metaheuristics, black-box-optimization]
---
## Definition
A **metaheuristic** is a general search strategy that can be applied to many optimisation problems with little adaptation. It needs only a way to represent candidates, a way to change them, and an objective $f$ to compare them. A **heuristic**, by contrast, exploits the structure of one problem, such as "go to the nearest unvisited city".

**Black-box optimisation** is the setting where nothing is known about $f$ except its inputs and outputs. There is no gradient, no convexity and no formula to exploit, so each step is an evaluation of $f$. The cost of a method is counted in **evaluations**.

For $f:\mathcal S\to\mathbb R$ to be maximised, with a distance $d$ on $\mathcal S$:
- $y$ is a **local optimum** if $f(y)\ge f(x)$ for every $x$ with $d(x,y)<\varepsilon$;
- $y$ is a **global optimum** if $f(y)\ge f(x)$ for every $x\in\mathcal S$. The optimal *value* is unique, but many points may attain it.

## Properties
### When to use one
The candidates are problems that are [[NP-Hardness|NP-hard]], have no usable derivatives, or have many local optima. When the problem is convex, linear or small, an exact method such as [[Linear Programming]] or [[Branch and Bound]] is better, because it also proves optimality. A metaheuristic returns a good solution with **no certificate** of its distance to the optimum.

### Families
| Family | Keeps | Notes |
|---|---|---|
| Trajectory | one solution | [[Hill Climbing]], [[Simulated Annealing]] |
| Evolutionary | a population that recombines | [[Genetic Algorithm]], [[Genetic Programming]], [[NSGA-II]] |
| [[Swarm Intelligence]] | agents that share information | [[Ant Colony Optimization]], [[Bees Algorithm]], [[Particle Swarm Optimization]] |

[[Local Search]] covers the trajectory family and the shape of the landscape.

### Exploration and exploitation
**Exploration** (diversification) samples new regions. **Exploitation** (intensification) refines the best ones found. Too little exploration causes **premature convergence**: the search settles in a suboptimal region before the landscape has been seen. Too little exploitation is random search. Each parameter moves this balance:

| Method | More exploration | More exploitation |
|---|---|---|
| Genetic algorithm | higher mutation rate, smaller tournaments | larger tournaments, elitism |
| Ant colony | faster evaporation, larger initial pheromone | larger $\alpha$ and $\beta$ |
| Particle swarm | larger inertia, small neighbourhoods | smaller inertia, global neighbourhood |
| Bees | more scouts | more recruits, smaller patches |

It is the same trade-off as in [[Exploration vs Exploitation]], but here only the best solution found matters, not the reward collected on the way.

<!-- ADDED: canonical, not in course sources -->
### No free lunch
*Theorem (Wolpert and Macready, 1997).* On a finite search space with a finite set of values, averaged over **all** functions $f$, every black-box algorithm that never repeats a point performs equally well.

*Idea of the proof.* For a uniformly random $f$, the values at different points are independent and uniform. The values already seen say nothing about the next one, so the rule for choosing the next point is irrelevant. $\square$

A method wins only because its operators match the structure of the problems it is used on. This is why the encoding matters as much as the algorithm.

### Comparing stochastic methods fairly
One run proves little. A sound comparison:
1. fixes the same budget of evaluations (or time) for every method;
2. repeats each method on several instances with different random seeds, and reports the mean, spread and best;
3. measures the relative gap to the optimum $f^*$ or to a proven bound, $\text{gap}=\frac{\lvert f-f^*\rvert}{\lvert f^*\rvert}\times100\%$;
4. checks that every reported solution is **feasible**.

## Examples
<!-- ADDED: canonical, not in course sources -->
**OneMax.** $\text{OneMax}(x)=\sum_{i=1}^nx_i$ on $\{0,1\}^n$ has one optimum, $1^n$, and no other local optimum. Take the simplest evolutionary algorithm: flip each bit with probability $1/n$ and keep the result if it is not worse. With $k$ zeros left, one step improves with probability at least
$$k\cdot\frac1n\left(1-\frac1n\right)^{n-1}\ge\frac{k}{en}.$$
The expected number of steps is therefore at most $\sum_{k=1}^n\frac{en}{k}=O(n\log n)$. This is far below the $2^n$ points of the space, but more than the $n$ steps of a method that knew the structure.

**TwoMax.** $\text{TwoMax}(x)=\max\{\sum x_i,\ n-\sum x_i\}$ has two optima, $0^n$ and $1^n$. A population usually converges to one of them, which is the motivation for [[Niching Methods]].

## See also
[[Local Search]], [[Genetic Algorithm]], [[Swarm Intelligence]], [[Constraint Handling in Evolutionary Algorithms]], [[NP-Hardness]], [[Exploration vs Exploitation]], [[Traveling Salesman Problem]]
