---
title: "Swarm Intelligence"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "3. Inteligencia de enjambre"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 Tema 1 and Tema 3 (Contenidos; decks Ant Systems, Bee Algorithm, Particle Swarm Optimization); Bonabeau, Dorigo & Theraulaz, Swarm Intelligence (1999)"
tags: [bioinspired-algorithms, metaheuristics, swarm-intelligence]
---
## Definition
**Swarm intelligence** is the collective problem solving that emerges when many simple agents follow local rules and share information, with no central control. As an optimisation technique, it is a [[Metaheuristic]] whose population consists of agents that communicate, instead of individuals that reproduce.

It comes from the study of **complex systems**: systems of many interacting parts whose global behaviour is not visible in any single part, such as ant trails, beehives and flocks of birds.

## Properties
### Ingredients of self-organisation
- **Positive feedback:** good options attract more agents (a pheromone trail, a dance).
- **Negative feedback:** something limits growth (evaporation, exhausted food, crowding).
- **Randomness:** agents get lost or explore, and so discover new options.
- **Many interactions:** each agent uses the results of others.

Without negative feedback, the swarm locks onto the first acceptable solution.

### Direct and indirect communication
**Stigmergy** is communication through changes in the environment. An ant does not tell another ant where the food is. It leaves pheromone, and the other reads it. Bees and particles exchange information directly.

| Algorithm | Shared information | Search space | Natural model |
|---|---|---|---|
| [[Ant Colony Optimization]] | pheromone on the edges of a graph | combinatorial | foraging ants |
| [[Bees Algorithm]] | quality of the sites, by recruitment | mainly continuous | honeybees and their dance |
| [[Particle Swarm Optimization]] | best position of the neighbours | continuous | flocks of birds |

### Compared with evolutionary algorithms
| | [[Genetic Algorithm]] | Swarm |
|---|---|---|
| New candidates | recombination of two parents | movement or construction guided by shared memory |
| Individuals | replaced every generation | persist (particles) or are rebuilt (ants) |
| Memory | only the current population | pheromone, personal and global best |

### Advantages and limits
The agents work in parallel, the failure of one does not matter, and the rules are short. On the other hand there is no guarantee of optimality, there are several parameters to tune, and the reason for a result is hard to explain.

## Examples
<!-- ADDED: canonical, not in course sources -->
**The double bridge.** Ants can reach food by a short or a long branch. At first they choose at random. Those on the short branch return sooner, so its pheromone grows faster, more ants choose it, and soon almost all do. No ant ever compared the two lengths.

**Flocking.** Three local rules (avoid collisions, match the velocity of the neighbours, stay close to them) are enough to simulate a realistic flock.

## See also
[[Ant Colony Optimization]], [[Bees Algorithm]], [[Particle Swarm Optimization]], [[Metaheuristic]], [[Rational Agent]]
