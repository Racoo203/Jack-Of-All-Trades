---
title: "Single-Machine Scheduling"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "Actividades: secuenciación de tareas"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 Tarea Secuenciación de tareas; Pinedo, Scheduling: Theory, Algorithms, and Systems (5e), ch. 3-4"
tags: [bioinspired-algorithms, integer-programming, combinatorial-optimization, scheduling]
---
## Definition
A set of jobs $1,\dots,n$ must be processed on one machine, one at a time and without interruption. Job $i$ has processing time $t_i$ and due date $d_i$. If it finishes at time $C_i$:
- **earliness** $E_i=\max\{0,d_i-C_i\}$, with holding cost $h_i$ per unit of time;
- **tardiness** $T_i=\max\{0,C_i-d_i\}$, with penalty $c_i$ per unit of time.

The **earliness-tardiness problem** is to find the schedule that minimises
$$\sum_{i=1}^n(h_iE_i+c_iT_i).$$

## Properties
### Integer model
Let $s_i\ge0$ be the start of job $i$, and $y_{ij}=1$ if $i$ goes before $j$. With a large constant $M$:
$$
\begin{aligned}
\min\ &\sum_i(h_iE_i+c_iT_i)\\
\text{s.t. }&s_i+t_i+E_i-T_i=d_i&&\forall i,\\
&s_i+t_i\le s_j+M(1-y_{ij})&&\forall i<j,\\
&s_j+t_j\le s_i+M\,y_{ij}&&\forall i<j,\\
&s_i,E_i,T_i\ge0,\ y_{ij}\in\{0,1\}.
\end{aligned}
$$
The two $M$ constraints are an either-or pair ([[Binary Variable Modeling Techniques]]). At an optimum, $E_i$ and $T_i$ are not both positive when $h_i+c_i>0$, because reducing both by the same amount keeps the equality and lowers the cost. If the machine is never idle, $M=\sum t_i$ is enough.

### Idle time can help
Because finishing early costs money, an optimal schedule may leave the machine idle. If every $h_i=0$, idle time never helps. An algorithm that only searches orders and starts each job at once solves a restricted problem.

<!-- ADDED: canonical, not in course sources -->
### Easy special cases
| Objective | Optimal rule |
|---|---|
| total completion time $\sum C_i$ | shortest processing time first |
| weighted completion time $\sum w_iC_i$ | decreasing $w_i/t_i$ (Smith's rule) |
| maximum lateness $\max(C_i-d_i)$ | earliest due date first |

*Smith's rule by exchange.* Let $i$ be immediately before $j$. Swapping them affects no other job: $C_j$ falls by $t_i$ and $C_i$ rises by $t_j$. The cost changes by $w_it_j-w_jt_i$, which is negative exactly when $w_i/t_i<w_j/t_j$. So any order that is not sorted can be improved. $\square$

With due dates and different weights, no such rule exists and the problem is [[NP-Hardness|NP-hard]].

### Genetic encoding
The chromosome is a permutation of the jobs, so it needs order-based crossover and swap or insertion mutation ([[Crossover and Mutation Operators]]). Here the absolute position matters, while in the [[Traveling Salesman Problem]] only the neighbours do.

## Examples
**Course instance.**

| Job | $t_i$ | $d_i$ | $h_i$ | $c_i$ |
|---|---|---|---|---|
| 1 | 10 | 15 | 3 | 10 |
| 2 | 8 | 20 | 2 | 22 |
| 3 | 6 | 10 | 5 | 10 |
| 4 | 7 | 30 | 4 | 8 |
| 5 | 4 | 12 | 6 | 15 |

Checking the $5!=120$ orders gives the optimum $3,5,2,1,4$:

| Job | $C_i$ | Early or late | Cost |
|---|---|---|---|
| 3 | 6 | 4 early | 20 |
| 5 | 10 | 2 early | 12 |
| 2 | 18 | 2 early | 4 |
| 1 | 28 | 13 late | 130 |
| 4 | 35 | 5 late | 40 |

The total is **206**. Allowing idle time (whole units) does not improve it. The earliest-due-date order $3,5,1,2,4$ costs 298: it makes job 2 late, and job 2 has the highest penalty.

## See also
[[Integer Programming]], [[Binary Variable Modeling Techniques]], [[Traveling Salesman Problem]], [[NP-Hardness]], [[Crossover and Mutation Operators]], [[Genetic Algorithm]]
