---
title: "Counting Techniques"
domain: "Probability & Statistics"
course: "Probability Theory"
course_code: "MA1001B"
course_name: "Statistical Modeling for Decision Making"
course_unit: "Módulo 1 - Teoría de probabilidad"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1001B slides 1.3 Técnicas de conteo y probabilidad"
tags: [statistical-modeling, probability, combinatorics]
---
## Definition
Classical probability $P(A)=\lvert A\rvert/\lvert\Omega\rvert$ needs the sizes of sets of outcomes. The basic tools:

- **Multiplication (fundamental counting) principle**: if a task is a sequence of $k$ steps and step $i$ can be done in $n_i$ ways whatever happened before, the task can be done in $n_1n_2\cdots n_k$ ways.
- **Permutations** (order matters, no repetition): arrangements of $r$ of $n$ distinct objects,
$$
{}_nP_r=\frac{n!}{(n-r)!}=n(n-1)\cdots(n-r+1).
$$
- **Permutations with repeated objects**: arrangements of $n$ objects of which $n_1$ are alike, $n_2$ alike, …, $n_k$ alike ($\sum n_i=n$):
$$
\frac{n!}{n_1!\,n_2!\cdots n_k!}\quad\text{(multinomial coefficient).}
$$
- **Combinations** (order does not matter, no repetition): subsets of size $r$ from $n$,
$$
\binom nr={}_nC_r=\frac{n!}{r!\,(n-r)!}.
$$
- **Sequences with repetition** (order matters, repetition allowed): $n^r$.

In R: `factorial(n)`, `choose(n, r)`, and ${}_nP_r$ as `choose(n, r) * factorial(r)`.

## Properties
### Combinations from permutations
Each subset of size $r$ can be ordered in $r!$ ways, and each ordering is one permutation, so ${}_nP_r=r!\binom nr$, which gives the formula for $\binom nr$.

### Identities
$\binom nr=\binom n{n-r}$ (choosing who is in = choosing who is out); Pascal's rule $\binom nr=\binom{n-1}{r-1}+\binom{n-1}{r}$ (split on whether a given object is chosen); binomial theorem $(a+b)^n=\sum_r\binom nr a^rb^{n-r}$, which makes the [[Binomial distribution]] sum to 1.

### Which formula?
Ask two questions: does order matter, and can objects repeat? Order + repetition: $n^r$. Order, no repetition: ${}_nP_r$. No order, no repetition: $\binom nr$. Identical objects in a line: multinomial coefficient.

### Counting and sampling distributions
Choosing $x$ successes out of $M$ and $n-x$ failures out of $N-M$, over all $\binom Nn$ samples, gives the [[Hypergeometric distribution]]; the $\binom nx$ orderings of $x$ successes in $n$ trials give the binomial coefficient in the [[Binomial distribution]].

## Examples
- First, second and third place among 6 contestants: ${}_6P_3=120$.
- Parking 7 cars that differ only by colour (2 white, 4 red, 1 black): $7!/(2!\,4!\,1!)=105$.
- President and vice-president from 10 representatives: ${}_{10}P_2=90$; president, vice-president and secretary: ${}_{10}P_3=720$.
- Cleaning teams of 5 from 14 students: $\binom{14}{5}=2002$. With 8 women among the 14, teams with exactly 3 women: $\binom83\binom62=840$; with at most 3 women: $\sum_{k=0}^{3}\binom8k\binom6{5-k}=1526$, so a random team has at most 3 women with probability $1526/2002=0.762$.
- A 4-digit padlock with repetition: $10^4$ combinations, at most 10 000 s ≈ 2.8 h at one try per second.

## See also
[[Probability Space]], [[Binomial distribution]], [[Hypergeometric distribution]], [[Multinomial distribution]], [[Permutation and Cycle Notation]]
