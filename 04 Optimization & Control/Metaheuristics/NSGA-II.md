---
title: "NSGA-II"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "4. Algoritmos evolutivos avanzados (opcional)"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Multimodal and Multi-objective Optimization (NSGA-II); Deb et al., A Fast and Elitist Multiobjective Genetic Algorithm: NSGA-II (2002)"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms, multi-objective-optimization]
---
## Definition
**NSGA-II** (Non-dominated Sorting Genetic Algorithm II) is a [[Genetic Algorithm]] for [[Multi-Objective Optimization]]. It ranks individuals first by **Pareto front** and then, inside a front, by how isolated they are.

One generation, with a population $P_t$ of size $\mu$:
1. create $\lambda$ children $Q_t$ by binary tournament, crossover and mutation;
2. join them: $R_t=P_t\cup Q_t$;
3. split $R_t$ into fronts $F_1,F_2,\dots$ by non-dominated sorting;
4. fill $P_{t+1}$ with $F_1,F_2,\dots$ while whole fronts fit;
5. fill the remaining places from the next front, taking the individuals with the **largest crowding distance** first.

In the tournament, the lower front wins, and a tie is decided by the larger crowding distance.

## Properties
### Fast non-dominated sorting
For each $p$, compute $n_p$, the number of individuals that dominate it, and $S_p$, the set that it dominates.
```
F1 = all p with n_p = 0;  i = 1
while F_i is not empty:
    Q = {}
    for p in F_i:
        for q in S_p:
            n_q = n_q - 1
            if n_q == 0: rank(q) = i + 1; add q to Q
    i = i + 1;  F_i = Q
```
*Correctness.* After fronts $1,\dots,i$ have been processed, $n_q$ counts the individuals that dominate $q$ and are in none of them. It reaches 0 exactly when all of its dominators are in earlier fronts.

*Cost.* The comparisons take $O(mN^2)$ for $m$ objectives and $N$ individuals. The loop takes $O(N^2)$, because each pair $(p,q)$ with $p\succ q$ is visited once.

> [!warning] Three slips in the course slides
> - The pseudocode writes $n_q:=n_p-1$. It must decrease $n_q$ itself, and the next front is $F_{i+1}=Q$.
> - The text says that the rank is the number of individuals that a solution dominates. The rank is the number of its front.
> - The last front is said to be sorted in ascending order of crowding distance. It must be descending, since isolated solutions are preferred.

### Crowding distance
For each objective $m$, sort the front by $f_m$, give infinite distance to both extremes, and add to each interior solution
$$\frac{f_m(i+1)-f_m(i-1)}{f_m^{\max}-f_m^{\min}}.$$
It is half the perimeter of the box formed by the two neighbours, with each objective scaled to its range. It needs no sharing radius, which is its main advantage over fitness sharing ([[Niching Methods]]).

### Elitism
Parents and children compete together, so a non-dominated solution is lost only if $F_1$ has more than $\mu$ members. The original NSGA had no elitism.

### Limits
With many objectives almost every pair is incomparable, $F_1$ fills the population, and the ranking stops guiding the search. Variants such as NSGA-III, or methods based on hypervolume, are used from about four objectives on.

## Examples
**Sorting.** Maximise both objectives: $A(1,9)$, $B(4,7)$, $C(8,3)$, $D(3,6)$, $E(7,2)$, $F(2,4)$.

| | $A$ | $B$ | $C$ | $D$ | $E$ | $F$ |
|---|---|---|---|---|---|---|
| $n_p$ | 0 | 0 | 0 | 1 | 1 | 2 |
| $S_p$ | none | $D,F$ | $E$ | $F$ | none | none |

- $F_1=\{A,B,C\}$.
- Processing $B$ lowers $n_D$ to 0 and $n_F$ to 1. Processing $C$ lowers $n_E$ to 0. So $F_2=\{D,E\}$.
- Processing $D$ lowers $n_F$ to 0, so $F_3=\{F\}$.

**Crowding distance** (class example). Front $(0,8),(4,4),(6,2),(8,0)$; both ranges are 8.
- $(0,8)$ and $(8,0)$: $\infty$.
- $(4,4)$: $\frac{6-0}{8}+\frac{8-2}{8}=1.5$.
- $(6,2)$: $\frac{8-4}{8}+\frac{4-0}{8}=1$.

If only three places remain, $(6,2)$ is dropped.

## See also
[[Multi-Objective Optimization]], [[Genetic Algorithm]], [[Niching Methods]], [[Metaheuristic]]
