---
title: "Hill Climbing"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S06, Ejercicio 6, project stage 3 (crater descent) with the crater map from the TC2032.101 repo; Russell & Norvig, AIMA 4e, §4.1.1"
tags: [intelligent-agents, local-search, metaheuristics]
---
## Definition
**Hill climbing** (steepest ascent) is the greedy form of [[Local Search]]: move to the best neighbour, and stop when no neighbour improves the current state.
```
function HILL-CLIMBING(problem):
    current = initial state
    loop:
        next = neighbour of current with the highest value
        if value(next) <= value(current): return current
        current = next
```
To minimise, reverse the inequality: it becomes a descent. The neighbours must be those of the *new* current state at each iteration.

## Properties
### Termination
In a finite space the value strictly improves at every step, so no state repeats and the algorithm stops, at a local optimum. It gets stuck at local maxima, on plateaus and on ridges ([[Local Search]]), so it is neither complete nor optimal.

### Variants
| Variant | Idea | Useful when |
|---|---|---|
| Sideways moves | accept equal values, up to a limit | there are shoulders |
| Stochastic | choose at random among the uphill moves | the steepest move is misleading |
| First-choice | generate neighbours at random, take the first that improves | there are thousands of neighbours |
| Random restart | repeat from random initial states, keep the best | each run is cheap |

### Random restarts
If each run succeeds independently with probability $p>0$, the number of runs until the first success is geometric ([[Geometric distribution]]), with mean $1/p$. The probability of failing $k$ times is $(1-p)^k\to0$, so the method is complete with probability 1. With $m_s$ mean steps in a successful run and $m_f$ in a failed one, the expected total is
$$
m_s+\frac{1-p}{p}\,m_f,
$$
because there are $1/p-1$ failures on average before the success.

## Examples
**4 queens**, one per column, listing the row in each column. A move shifts one queen up or down by one row, and $h$ counts attacking pairs (minimise).
- From $(2,3,2,3)$, $h=5$ → $(2,4,2,3)$, $h=2$ → $(2,4,1,3)$, $h=0$: solved in two moves.
- From $(1,2,3,4)$, $h=6$ → $(2,2,3,4)$, $h=4$ → $(2,1,3,4)$, $h=2$: no neighbour improves. It is a local minimum.

The same algorithm succeeds or fails depending on where it starts.

**8 queens**, moving any queen within its column.
<!-- ADDED: computed for this note, 3000 random starts -->
Only 14% of the runs succeeded, with 4.0 steps on average, and the failed ones stopped after 3.1. So about $1/0.14\approx7$ runs are needed, and
$$
4.0+\frac{0.86}{0.14}(3.1)\approx23
$$
steps in total, in a space of 16.8 million states.

**Crater descent** (project stage 3). The rover sees the 8 neighbouring cells and moves only if the height differs by less than 2 m. From $(3350,5800)$ m it starts at 115.8 m, takes one step and stops at 114.6 m: a pit in the slope. From 200 random starts, none ended below 5 m, and half ended above 148 m. [[Simulated Annealing]] reaches the bottom of the same crater.
<!-- ADDED: recomputed for this note from the project map -->

## See also
[[Local Search]], [[Simulated Annealing]], [[Local Beam Search]], [[Min-Conflicts]], [[Greedy Best-First Search]], [[Steepest Descent]], [[Online Search]]
