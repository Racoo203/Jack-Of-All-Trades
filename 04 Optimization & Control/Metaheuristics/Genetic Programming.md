---
title: "Genetic Programming"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "2. Algoritmos genéticos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Genetic programming; Actividad 4 (Ejercicio de programación genética); Koza, Genetic Programming (1992)"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms, genetic-programming]
---
## Definition
**Genetic programming** (GP) is an evolutionary algorithm whose individuals are **programs**, usually written as syntax trees. The user says how to measure a good program, not what form it has.
- **Terminals** $T$: the leaves, which are variables and constants.
- **Functions** $F$: the internal nodes, such as arithmetic, Boolean or conditional operators.
- The **primitive set** is $F\cup T$.

The loop is that of a [[Genetic Algorithm]]: create random programs, run each one to get its fitness, select, vary, repeat. The tree of $x\cdot\max(\sin y,\ y+x)$ is
```
        *
      /   \
     x    max
         /   \
       sin    +
        |    / \
        y   y   x
```

## Properties
### Closure and sufficiency
- **Closure:** every function accepts any value that any function or terminal can produce. Otherwise crossover creates programs that crash.
- **Sufficiency:** the primitives can express a solution. With only positive constants, $+$ and $\times$, no negative number can be produced.

Closure is obtained with **protected** functions:

| Function | Normal case | Protected case |
|---|---|---|
| `pdiv(x, y)` | $x/y$ if $y\ne0$ | $0$ |
| `psqrt(x)` | $\sqrt x$ if $x\ge0$ | $-\sqrt{\lvert x\rvert}$ |
| `plog(x)` | $\ln x$ if $x>0$ | $0$ |

> [!warning] The slide on the protected root
> The deck writes the case $x<0$ as $-\sqrt x$, which is still undefined. The absolute value is needed.

### Initial population
- **Full:** choose functions until the maximum depth, then terminals. All branches have the same length.
- **Grow:** choose from $F\cup T$ at each node, so branches end at different depths.
- **Ramped half-and-half:** half of the population with each method, normally over a range of maximum depths. It gives the most varied shapes and sizes.

### Operators
| Operator | Action |
|---|---|
| Subtree crossover | choose a node in each parent and exchange the subtrees |
| Subtree mutation | replace a random subtree by a new random one |
| Permutation | reorder the arguments of a function node |
| Editing | simplify, for example $x+0\to x$ |
| Encapsulation | turn a subtree into a new function without arguments, so it can no longer be broken |

Unlike string crossover, crossing two *identical* trees usually gives different children, because the two cut points differ. This is why GP relies less on mutation to keep diversity.

### Constants
An **ephemeral random constant** is a special terminal $\mathcal R$. When it appears in a new tree, it is replaced by a random number, which stays fixed afterwards. Later constants arise by combining these.

<!-- ADDED: canonical, not in course sources -->
### Bloat
Average tree size tends to grow without a matching gain in fitness, because large trees with useless parts are protected against harmful changes. The usual controls are a maximum depth and a penalty on size (parsimony pressure). It is a form of overfitting control, like pruning a [[Decision Tree]].

## Examples
**Crossover of expressions** (class deck). From $x+\sin(y)\,(x-\sin y)$ and $\sin(2x-y)$, exchanging the subtrees $x-\sin y$ and $2x-y$ gives $x+\sin(y)\,(2x-y)$ and $\sin(x-\sin y)$.

**Finding a Boolean function** (Actividad 4). The fitness is the fraction of the four cases that are correct.

| $x$ | $y$ | Target | $x\land\neg y$ | $(x\land\neg y)\lor\neg(x\lor y)$ |
|---|---|---|---|---|
| F | F | T | F | T |
| F | T | F | F | F |
| T | F | T | T | T |
| T | T | F | F | F |

- $x\land\neg y$ has fitness $3/4$.
- $(x\land\neg y)\lor\neg(x\lor y)$ has fitness $1$. By [[Logical Equivalence]] it equals $(x\land\neg y)\lor(\neg x\land\neg y)=\neg y$.
- The target is therefore $\neg y$. The minimal sufficient sets are $F=\{\text{NOT}\}$ and $T=\{y\}$, and no constants are needed.

## See also
[[Genetic Algorithm]], [[Crossover and Mutation Operators]], [[Metaheuristic]], [[Logical Equivalence]], [[Decision Tree]]
