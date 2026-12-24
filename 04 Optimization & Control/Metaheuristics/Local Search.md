---
title: "Local Search"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S06 (Búsqueda local y metaheurísticas); Russell & Norvig, AIMA 4e, §4.1-4.2"
tags: [intelligent-agents, local-search, metaheuristics]
---
## Definition
**Local search** keeps one current state, or a few, and moves to a neighbouring state, without remembering the path. It applies when only the final state matters (a schedule, a layout, a board with 8 queens) and not how it was reached.

The ingredients are:
- a set $\mathcal S$ of **complete-state** candidates, each one a full configuration, good or bad;
- an **objective** $f:\mathcal S\to\mathbb R$ to maximise (value, fitness) or minimise (cost);
- a **neighbourhood** $N(s)\subseteq\mathcal S$: the states reachable from $s$ by one small change.

A state $s$ is a **local maximum** if $f(s)\ge f(s')$ for every $s'\in N(s)$, and a **global maximum** if the inequality holds for every $s'\in\mathcal S$.

## Properties
### Compared with systematic search
| | Systematic ([[A-Star Search]], [[Breadth First Search]]) | Local |
|---|---|---|
| Keeps | paths and a frontier | the current state(s) |
| Memory | often exponential | constant |
| Complete, optimal | yes, under conditions | no guarantee in finite time |
| State space | discrete, moderate | huge or continuous |

An algorithm for local search is *complete* if it always finds a goal when one exists, and *optimal* if it always finds a global optimum.

### The landscape
Picture each state as a point on a surface whose height is $f$:
- **local maximum**: a peak lower than the highest one;
- **plateau**: a flat area, either a flat local maximum or a **shoulder**, from which progress is still possible;
- **ridge**: a chain of local maxima whose neighbours all go down, although the ridge itself rises.

The landscape depends on the neighbourhood as well as on $f$. A larger $N(s)$ has fewer local optima and costs more per step. If $N(s)=\mathcal S$, every local optimum is global and one step is exhaustive search.

### Local optima are global for convex problems
<!-- ADDED: canonical, not in course sources -->
If $f$ is convex on a convex set, every local minimum is global. *Proof.* Let $x$ be a local minimum and suppose $f(y)<f(x)$. For $t\in(0,1]$, $f(x+t(y-x))\le(1-t)f(x)+tf(y)<f(x)$, and for small $t$ this point is as close to $x$ as we like, a contradiction. $\blacksquare$ The methods below are for problems without this property.

### Heuristics and metaheuristics
A **heuristic** exploits the structure of one problem. A **[[Metaheuristic|metaheuristic]]** is a general scheme that guides a heuristic or a local search out of local optima, and only needs a representation, a neighbourhood and an objective. All of them balance **exploration** (new regions) and **exploitation** (refining what is already good); compare [[Exploration vs Exploitation]].

| Class | Examples |
|---|---|
| Trajectory (one solution) | [[Hill Climbing]], [[Simulated Annealing]], tabu search, iterated local search, variable neighbourhood search, GRASP |
| Population | [[Local Beam Search]], [[Genetic Algorithm]], [[Particle Swarm Optimization]], [[Ant Colony Optimization]] |

Other ways to classify them: with memory (tabu search, ant colony) or without (simulated annealing); inspired by nature or not.

They are used on NP-hard problems, where exact methods such as [[Branch and Bound]] take too long. They return a good solution with no certificate of how far it is from the optimum.

### Continuous spaces
With $\mathbf x\in\mathbb R^n$ there are infinitely many neighbours. Either discretise with a step $\pm\delta$ per coordinate, or follow the gradient: [[Steepest Descent]] and [[Newton's Method (Optimization)]] are local searches with a computed direction.

## Examples
**8 queens as a complete-state problem.** State: one queen per column, $(r_1,\dots,r_8)$, so $8^8\approx16.8$ million states. Neighbours: move one queen within its column, $8\times7=56$. Objective: minimise the number of attacking pairs, whose global minimum is 0.

**Fitting a curve with integer parameters** (Actividad 4). For $\hat y=\cos(ax)+bx-cx^2$ with $a,b,c\in\{0,\dots,15\}$ there are 4096 states, few enough to check all of them. Minimising the largest absolute error on the activity's data, and moving one parameter by $\pm1$, the landscape has 61 local minima and one global minimum. The term $\cos(ax)$ is what makes it so rough.

## See also
[[Hill Climbing]], [[Simulated Annealing]], [[Local Beam Search]], [[Genetic Algorithm]], [[Min-Conflicts]], [[Search Problem]], [[Steepest Descent]], [[Vehicle Routing Problem]]
