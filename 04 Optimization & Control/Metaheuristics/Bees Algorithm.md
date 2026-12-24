---
title: "Bees Algorithm"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "3. Inteligencia de enjambre"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Bee Algorithm; Actividad 6 (Algoritmo de abejas); Pham et al., The Bees Algorithm (2006)"
tags: [bioinspired-algorithms, metaheuristics, swarm-intelligence]
---
## Definition
The **bees algorithm** (BA) combines random search over the whole space with local search around the best points. It imitates honeybees: scouts explore, and the dance at the hive recruits more bees for the richest flower patches.

| Parameter | Meaning |
|---|---|
| $n$ | number of scout bees |
| $m$ | sites selected for local search, $m\le n$ |
| $e$ | elite sites among the $m$, $e\le m$ |
| $n_{ep}$ | bees recruited for each elite site |
| $n_{sp}$ | bees recruited for each of the other $m-e$ sites, $n_{sp}<n_{ep}$ |
| $n_{gh}$ | size of the patch around a site |
| $i_{max}$ | maximum number of iterations |

```
place n scouts at random and evaluate them
repeat until the stopping condition:
    select the m best sites
    recruit nep bees around each of the e best, nsp around each of the other m - e
    keep the best bee of each patch
    send the other n - m bees to random positions and evaluate them
```

> [!warning] Names of the parameters
> The course deck writes the recruits of the elite sites as `nos` or `n2`, and those of the other sites as `nsp` or `n1`.

## Properties
### Exploration and exploitation are separate
The $n-m$ scouts explore, and the recruits exploit. The balance is set directly by the numbers, whereas in a [[Genetic Algorithm]] it results from selection pressure and mutation.

### Evaluations per iteration
$$e\,n_{ep}+(m-e)\,n_{sp}+(n-m).$$
For the example of the deck ($n=10$, $m=5$, $e=2$, $n_{ep}=4$, $n_{sp}=2$) this is $8+6+5=19$, almost twice the number of bees. Comparisons with other methods should use evaluations, not iterations.

### Keep the centre of the patch
If the site itself does not compete with its recruits, its value can get worse from one iteration to the next. Including the centre makes the best value of a selected patch non-decreasing (in maximisation). Otherwise, the best solution must be stored separately.

<!-- ADDED: canonical, not in course sources -->
### Scouts guarantee eventual success
Suppose that $n>m$ and that the set $G$ of good enough solutions has probability $q>0$ under a random scout. After $T$ iterations, the probability of never having hit $G$ is at most $(1-q)^{(n-m)T}\to0$. This is the guarantee of pure random search. The local search is what makes the algorithm fast in practice.

### Shrinking patches
Reducing the patch at each iteration, for example $n_{gh}\leftarrow0.95\,n_{gh}$, gives coarse search first and precision later. After 50 iterations the patch has $0.95^{50}\approx7.7\%$ of its original size. **Site abandonment** drops a patch that has stopped improving and sends its bee to scout.

## Examples
**One iteration by hand** (function of Actividad 6). Maximise $f(x)=\frac{x\sin x}{2}+10$ on $[0,15]$. It has local maxima near $2.03$, $7.98$ and $14.21$. The global maximum is $f(14.21)=17.09$.

Take $n=5$, $m=2$, $e=1$, $n_{ep}=3$, $n_{sp}=2$, and a patch of $\pm1$.
1. **Scouts:** $f(1)=10.42$, $f(4)=8.49$, $f(7)=12.30$, $f(10)=7.28$, $f(13)=12.73$.
2. **Selection:** $x=13$ is the elite site and $x=7$ the other one.
3. **Recruits at 13:** $12.4\to8.97$, $13.3\to14.45$, $13.9\to16.76$. The site moves to $13.9$.
4. **Recruits at 7:** $6.5\to10.70$, $7.8\to13.89$. The site moves to $7.8$.
5. **New scouts:** $2.4\to10.81$, $5.6\to8.23$, $11.2\to4.52$.

After 8 evaluations the best value has risen from $12.73$ to $16.76$. The two sites are climbing different peaks, so the method also reports good alternatives.

## See also
[[Swarm Intelligence]], [[Particle Swarm Optimization]], [[Local Beam Search]], [[Niching Methods]], [[Metaheuristic]], [[Exploration vs Exploitation]]
