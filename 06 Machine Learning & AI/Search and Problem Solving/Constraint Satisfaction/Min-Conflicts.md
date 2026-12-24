---
title: "Min-Conflicts"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "4. Búsqueda con información parcial, incertidumbre y restricciones"
unit: "Constraint Satisfaction"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC2032 contents page, unit 4 (Búsqueda local para problemas con restricciones); Russell & Norvig, AIMA 4e, §6.4"
tags: [intelligent-agents, constraint-satisfaction, local-search]
---
## Definition
**Min-conflicts** is [[Local Search]] for a [[Constraint Satisfaction Problem]]. It starts from a *complete* assignment that may violate constraints, and repairs it:
```
function MIN-CONFLICTS(csp, max_steps):
    current = a complete assignment (random or greedy)
    repeat max_steps times:
        if current is a solution: return current
        X = a random variable in conflict
        v = the value of X that violates the fewest constraints (ties at random)
        set X = v in current
    return failure
```
The objective is $h$ = number of violated constraints, and the global minimum $h=0$ is a solution.

## Properties
### It is not complete
It can wander on a plateau or get stuck in a local minimum with $h>0$, and it cannot prove that no solution exists. [[Backtracking Search]] can. Remedies are those of [[Hill Climbing]]: restarts, some random moves, or a tabu list of recent assignments.

### Why it works well on some problems
Its run time depends on the density of solutions, not directly on the size. In $n$ queens the solutions are spread densely over the state space, so there is almost always one nearby. Near the critical ratio of constraints to variables, problems are hard for this method and for all others.

### Constraint weighting
Each violated constraint gains weight at each step, and the algorithm minimises the total weight. That changes the landscape: a local minimum fills up until it stops being one.

### Useful for repairing
When the problem changes slightly (a flight is cancelled), starting from the current schedule gives a solution with few changes. Backtracking from scratch could change everything.

## Examples
**$n$ queens** from a random start, 20 runs for each size, with at most 10,000 steps:

| $n$ | Median steps | Failed runs |
|---|---|---|
| 8 | 35 | 1 |
| 50 | 108 | 0 |
| 100 | 126 | 0 |

The number of steps barely grows from 50 to 100 queens. Plain backtracking already needs 199,635 assignments for 20.

## See also
[[Constraint Satisfaction Problem]], [[Local Search]], [[Hill Climbing]], [[Backtracking Search]], [[Simulated Annealing]]
