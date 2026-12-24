---
title: "Genetic Algorithm"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S06 (Algoritmos genéticos); Russell & Norvig, AIMA 4e, §4.1.4; Holland, Adaptation in Natural and Artificial Systems (1975); MA2015 deck Fundamentals of Genetic Algorithms"
tags: [intelligent-agents, metaheuristics, evolutionary-algorithms]
---
## Definition
A **genetic algorithm** (GA) is a population [[Local Search]] in which new states come from combining two parents.

- **Chromosome** (individual): a candidate solution encoded as a string. Each position is a **gene**.
- **Population**: the set of individuals at one generation.
- **Fitness** $f$: how good an individual is; larger is better.

```
function GENETIC-ALGORITHM(population, fitness):
    repeat:
        new = []
        while size(new) < size(population):
            x, y = SELECT(population, fitness), SELECT(population, fitness)
            c1, c2 = CROSSOVER(x, y)          # with probability pc
            add MUTATE(c1), MUTATE(c2) to new # each gene with probability pm
        population = new                      # optionally keeping the best (elitism)
    until an individual is good enough, or time runs out
    return the best individual
```

## Properties
### Selection
| Method | How it works |
|---|---|
| Roulette wheel | probability $p_i=f_i/\sum_jf_j$; needs $f\ge0$ |
| Stochastic universal sampling | one spin with $N$ equally spaced pointers; same expectation, less variance |
| Tournament | draw $k$ individuals at random, keep the best; only needs comparisons |
| Truncation | keep only the best fraction |

Roulette selection depends on the scale: adding a constant to $f$ changes the probabilities. If one individual dominates, the population becomes uniform too soon (premature convergence). Tournament selection avoids the first problem and controls the second through $k$.

### Crossover and mutation have different roles
**Crossover** recombines material already present. If every individual has the same gene in one position, crossover cannot change it. **Mutation** can, so it keeps diversity and makes every state reachable. With $p_m$ too high the search becomes random.

With $0<p_m<1$ on every gene, any string can be produced from any other in one generation with positive probability. If the best individual is also kept (elitism), the global optimum is found with probability 1 as the number of generations grows. This says nothing about how long it takes.

### Schema theorem
<!-- ADDED: canonical, not in course sources -->
A **schema** $H$ is a pattern over $\{0,1,*\}$ such as `1**0*`. Its order $o(H)$ is the number of fixed positions, and its defining length $\delta(H)$ the distance between the first and last of them. Let $m(H,t)$ be the number of individuals of length $\ell$ that match it, $f(H)$ their mean fitness and $\bar f$ that of the population. With roulette selection, one-point crossover and mutation,
$$
\mathbb E[m(H,t+1)]\ \ge\ m(H,t)\,\frac{f(H)}{\bar f}\left(1-p_c\,\frac{\delta(H)}{\ell-1}\right)(1-p_m)^{o(H)}.
$$
*Proof.* Selection copies on average $m(H,t)f(H)/\bar f$ matching individuals. One-point crossover can break $H$ only if the cut falls inside its defining length, with probability $\delta(H)/(\ell-1)$. Mutation respects it if none of its $o(H)$ fixed genes changes. It is an inequality because crossover may also create $H$. $\blacksquare$

Short, low-order patterns with above-average fitness therefore tend to spread. The theorem covers one generation in expectation; it does not prove that the GA finds the optimum.

### The encoding matters
Crossover helps only if nearby genes form meaningful pieces. For permutations (routes, schedules), cutting and pasting repeats some elements and loses others, so special operators are needed, such as order crossover.

### Genotype, phenotype and stopping rules (MA2015)
The **genotype** is the string that the operators change. The **phenotype** is what it means in the problem, and the fitness is computed from it. With integers in binary, the genotype $11001$ has phenotype 25. The decoding decides which genotypes are near each other: 7 and 8 are neighbours as integers, but $0111$ and $1000$ differ in all four bits.

The usual stopping rules are a target fitness, a time limit, a maximum number of evaluations, no improvement for a number of generations, or a loss of diversity.

### Selection pressure of the tournament (MA2015)
Draw $k$ individuals with replacement from $N$ with different fitness. The $i$-th best wins exactly when all $k$ have rank $i$ or worse and at least one has rank $i$:
$$P(i)=\frac{(N-i+1)^k-(N-i)^k}{N^k}.$$
For $N=4$, $k=2$ the probabilities are $\tfrac7{16},\tfrac5{16},\tfrac3{16},\tfrac1{16}$. The best individual gets on average $N\,P(1)=N\left[1-\left(1-\tfrac1N\right)^k\right]\approx k$ copies, so $k$ measures the pressure directly.

### Where each part is developed (MA2015)
- [[Crossover and Mutation Operators]]: operators for binary strings and for permutations.
- [[Constraint Handling in Evolutionary Algorithms]]: what to do with infeasible children.
- [[Schema Theorem]] and [[Deceptive Problem]]: what spreads, and when it misleads.
- [[Niching Methods]] and [[NSGA-II]]: several optima, and several objectives.

## Examples
**Roulette wheel.** Fitness of six chromosomes: 8, 2, 17, 7, 4, 11, with total 49.

| Chromosome | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $p_i$ | 0.163 | 0.041 | 0.347 | 0.143 | 0.082 | 0.224 |
| Cumulative | 0.163 | 0.204 | 0.551 | 0.694 | 0.776 | 1 |

A random number 0.47 falls between 0.204 and 0.551, so chromosome 3 is selected.

**One-point crossover** after gene 5:
```
11001|00100110110       11001|11000011110
10011|11000011110  -->  10011|00100110110
```

**Mutation** of two genes (4 and 12): `1101111000011110` → `1100111000001110`.

**8 queens.** The chromosome lists the row of the queen in each column, and the fitness counts non-attacking pairs, with maximum $\binom82=28$. In the population of the textbook figure:

| Individual | Fitness | Selection probability |
|---|---|---|
| 24748552 | 24 | 31% |
| 32752411 | 23 | 29% |
| 24415124 | 20 | 26% |
| 32543213 | 11 | 14% |

Crossing the first two after the third digit gives 24752411 and 32748552. Here the encoding makes sense, because the first three digits are the placement of three queens, which can be good as a block.

## See also
[[Local Search]], [[Local Beam Search]], [[Simulated Annealing]], [[Hill Climbing]], [[Metaheuristic]], [[Genetic Programming]], [[Swarm Intelligence]], [[Traveling Salesman Problem]], [[Vehicle Routing Problem]], [[Integer Programming]]
