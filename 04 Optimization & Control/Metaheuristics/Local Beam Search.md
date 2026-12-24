---
title: "Local Beam Search"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S06; Russell & Norvig, AIMA 4e, §4.1.3"
tags: [intelligent-agents, local-search, metaheuristics]
---
## Definition
**Local beam search** keeps $k$ states instead of one. Start with $k$ random states; at each step generate all the successors of the $k$ states, stop if one is a goal, and otherwise keep the best $k$ of the whole list.

**Stochastic beam search** chooses the $k$ survivors at random, with probability increasing in their value.

## Properties
### Not the same as $k$ restarts
In random-restart [[Hill Climbing]] each run is independent. Here the $k$ states *share information*: if one of them has many good successors, the others are abandoned and the search concentrates there. With $k=1$ the method is hill climbing that also accepts worse moves, unless it is told to stop when nothing improves.

### Loss of diversity
Precisely because of that, the $k$ states can gather quickly in a small region, and the method becomes an expensive hill climbing. The stochastic version slows this down by letting some worse states survive.

### Cost
Each step evaluates $k\,\lvert N(s)\rvert$ states at most, and memory is $O(k)$ states plus the successors under evaluation.

### Step towards genetic algorithms
Stochastic beam search resembles natural selection with asexual reproduction: each state generates offspring on its own, and the fittest are more likely to survive. A [[Genetic Algorithm]] adds crossover, so an offspring combines two parents.

### Beam search on trees
<!-- ADDED: canonical, not in course sources -->
The same idea applied to [[Tree Search and Graph Search|tree search]] limits the frontier to the $k$ best nodes by level. It saves memory and is no longer complete, because the discarded node may have been the one that led to the solution. It is the usual decoder in sequence models such as the [[Transformer]].

## Examples
**One step with $k=2$**, maximising. The states $A$ (value 5) and $B$ (value 4) have successors $A\to\{7,6,3\}$ and $B\to\{5,4,2\}$.
- Local beam: the best two of the six are 7 and 6, both from $A$. The branch of $B$ disappears.
- Two independent hill climbs: they keep 7 (from $A$) and 5 (from $B$).
- Stochastic beam, proportional to value (total 27): the first survivor comes from $B$ with probability $11/27\approx0.41$.

## See also
[[Local Search]], [[Hill Climbing]], [[Genetic Algorithm]], [[Simulated Annealing]]
