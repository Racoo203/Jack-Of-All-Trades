---
title: "Schema Theorem"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "2. Algoritmos genéticos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Schemata; Munakata, Fundamentals of the New Artificial Intelligence (2008); Holland, Adaptation in Natural and Artificial Systems (1975)"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms]
---
## Definition
A **schema** $H$ is a string over $\{0,1,*\}$ of length $L$, where $*$ matches either bit. It stands for the set of binary strings that agree with it on the fixed positions, a hyperplane of $\{0,1\}^L$.
- The **order** $o(H)$ is the number of fixed positions.
- The **defining length** $\delta(H)$ is the distance between the first and the last fixed position.

For $H=01{*}1$: $o(H)=3$ and $\delta(H)=4-1=3$. For $H=1{*}{*}{*}$: $o(H)=1$ and $\delta(H)=0$.

**Schema theorem** (Holland). In a [[Genetic Algorithm]] with fitness-proportional selection, one-point crossover with probability $p_c$ and bit-flip mutation with probability $p_m$, let $m(H,t)$ be the number of individuals that match $H$ in generation $t$, $f(H)$ their average fitness, and $\bar f$ the average fitness of the population. Then
$$
\mathbb E[m(H,t+1)]\ \ge\ m(H,t)\,\frac{f(H)}{\bar f}\left(1-p_c\frac{\delta(H)}{L-1}\right)(1-p_m)^{o(H)}.
$$

## Properties
### Proof
1. **Selection.** Each of the $n$ places in the mating pool receives individual $i$ with probability $f_i/\sum_jf_j$. The expected number that match $H$ is
$$n\,\frac{\sum_{i\in H}f_i}{\sum_jf_j}=n\,\frac{m(H,t)f(H)}{n\bar f}=m(H,t)\frac{f(H)}{\bar f}.$$
2. **Crossover.** The cut is uniform over $L-1$ places. It can break $H$ only if it falls between the first and last fixed positions, which happens with probability $\delta(H)/(L-1)$. Even then the mate may supply the missing part. So $H$ survives with probability **at least** $1-p_c\,\delta(H)/(L-1)$.
3. **Mutation.** $H$ survives if none of its $o(H)$ fixed bits flips: probability $(1-p_m)^{o(H)}$.

The three steps are independent, so the factors multiply. The result is a lower bound because it ignores copies of $H$ created by crossover or mutation. $\square$

### Reading the theorem
Schemata that are **short**, of **low order** and **above average** receive more copies. Such schemata are called **building blocks**. The *building block hypothesis* says that a genetic algorithm works by combining them. It is a hypothesis, and the [[Deceptive Problem]] shows how it can fail.

### What it does not say
- It bounds one generation in expectation. It does not imply convergence to the optimum.
- "Exponential growth" would need $f(H)/\bar f$ to stay constant, but $\bar f$ rises as $H$ spreads.
- It assumes $f>0$ and fitness-proportional selection. With tournaments, the first factor changes.

### Counting schemata
- There are $3^L$ schemata of length $L$.
- A string matches $2^L$ of them, because each position is either kept or replaced by $*$.
- A schema with $\ell$ asterisks contains $2^\ell$ strings.
- A population of $n$ strings contains between $2^L$ (all equal) and $n2^L$ schemata. The upper bound cannot be reached for $n>1$, since $*\cdots*$ is always shared.

The population $\{010,101,110,000\}$ contains 21 different schemata, between the bounds 8 and 32.

## Examples
**Class exercise.** The fitness is the value of the string as a binary number, with $p_c=1$ and $p_m=0$.

| Individual | String | Fitness | Expected copies |
|---|---|---|---|
| $A_1$ | 1010 | 10 | 1.38 |
| $A_2$ | 0010 | 2 | 0.28 |
| $A_3$ | 0101 | 5 | 0.69 |
| $A_4$ | 1100 | 12 | 1.66 |

The total is 29 and $\bar f=7.25$.

| Schema | Matches | $f(H)$ | After selection | Bound after crossover |
|---|---|---|---|---|
| $H_1=0{*}{*}{*}$, $\delta=0$ | $A_2,A_3$ | 3.5 | $2\cdot\frac{3.5}{7.25}=0.97$ | 0.97 |
| $H_2=1{*}0{*}$, $\delta=2$ | $A_4$ | 12 | $1\cdot\frac{12}{7.25}=1.66$ | $1.66\left(1-\tfrac23\right)=0.55$ |

Suppose selection gives the pairs $(A_4,A_3)$, cut after bit 3, and $(A_1,A_4)$, cut after bit 2:
$$110\mid0,\ 010\mid1\to1101,\ 0100\qquad 10\mid10,\ 11\mid00\to1000,\ 1110.$$
The new fitness values are $13,4,8,14$, with average $9.75$. Now $H_1$ has one copy, and $H_2$ has two (1101 and 1000), more than the bound of 0.55. In the second pair the cut fell inside $H_2$, but the mate supplied what was missing.

## See also
[[Genetic Algorithm]], [[Deceptive Problem]], [[Crossover and Mutation Operators]], [[Genetic Programming]]
