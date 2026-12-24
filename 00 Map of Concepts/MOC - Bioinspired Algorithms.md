---
subject: Bioinspired Algorithms
type: MOC
course_code: MA2015
course_name_es: "Diseño de algoritmos matemáticos bioinspirados"
domain: Optimization & Control
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - bioinspired-algorithms
---
## Where the notes live

The vault is filed by concept, not by course, so this page is the course index. The algorithms are in `04 Optimization & Control/Metaheuristics/`, shared with [[MOC - Intelligent Agents]]. The problems are filed by type in `04 Optimization & Control/Network Optimization/` and `04 Optimization & Control/Integer Programming/`.

```base
views:
  - type: table
    name: "MA2015 notes"
    filters:
      and:
        - 'note.course_code == "MA2015"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.status
      - note.course_unit
```

[[Genetic Algorithm]] (TC2032) and [[Knapsack Problem]] (MA2001B) keep the code of the course that created them, and have sections marked MA2015. [[NP-Hardness]] has no code, because it is background that the course only touches.

## Concept narrative
A parcel company must visit many addresses in a crowded city. The shortest tour is a [[Traveling Salesman Problem]], and an exact solver becomes slow as the number of addresses grows. This course borrows strategies from nature to find good tours quickly, and compares them with the exact answer.

1. **Why not solve it exactly?** Many useful problems are [[NP-Hardness|NP-hard]]. A [[Metaheuristic]] gives up the guarantee of optimality in exchange for a good answer in reasonable time.
2. **Evolution.** A [[Genetic Algorithm]] selects, recombines and mutates. [[Crossover and Mutation Operators]] must suit the encoding, and [[Constraint Handling in Evolutionary Algorithms]] deals with children that break the rules. The [[Schema Theorem]] explains what spreads, and the [[Deceptive Problem]] shows when that misleads. [[Genetic Programming]] evolves programs instead of strings.
3. **Swarms.** In [[Swarm Intelligence]] the agents cooperate instead of competing: ants through pheromone ([[Ant Colony Optimization]]), bees through recruitment ([[Bees Algorithm]]), particles through their best positions ([[Particle Swarm Optimization]]).
4. **More than one answer.** [[Niching Methods]] keep several peaks of one objective. [[Multi-Objective Optimization]] handles objectives that conflict, and [[NSGA-II]] approximates the whole set of trade-offs.

## Concept map

### 1 - Complejidad y sistemas basados en la naturaleza
- [[Metaheuristic]]: black-box search; exploration against exploitation; no free lunch.
- [[Swarm Intelligence]]: self-organisation, positive and negative feedback, stigmergy.
- [[NP-Hardness]]: $A\le_pB$; why exact methods do not scale.

### 2 - Algoritmos genéticos
- [[Genetic Algorithm]]: select, cross, mutate, repeat.
- [[Crossover and Mutation Operators]]: one-point, uniform, bit flip; order crossover for permutations.
- [[Constraint Handling in Evolutionary Algorithms]]: penalty, repair, closed operators.
- [[Schema Theorem]]: $\mathbb E[m(H,t+1)]\ge m(H,t)\frac{f(H)}{\bar f}\left(1-p_c\frac{\delta(H)}{L-1}\right)(1-p_m)^{o(H)}$.
- [[Deceptive Problem]]: low-order schemata that point away from the optimum.
- [[Genetic Programming]]: syntax trees; closure and sufficiency.

### 3 - Inteligencia de enjambre
- [[Ant Colony Optimization]]: $p_{ij}\propto\tau_{ij}^\alpha\eta_{ij}^\beta$, then evaporation and deposits $Q/L_k$.
- [[Bees Algorithm]]: scouts explore, recruits exploit; $e\,n_{ep}+(m-e)n_{sp}+(n-m)$ evaluations.
- [[Particle Swarm Optimization]]: inertia + own best + group best; stable for $\lvert C_0\rvert<1$ and $0<\varphi<2(1+C_0)$.

### 4 - Algoritmos evolutivos avanzados (opcional)
- [[Niching Methods]]: fitness sharing, crowding, clearing.
- [[Multi-Objective Optimization]]: Pareto dominance, set and front.
- [[NSGA-II]]: non-dominated sorting, then crowding distance.

### Problemas de las actividades
- [[Traveling Salesman Problem]]: MTZ model, 2-opt; the final project.
- [[Knapsack Problem]]: exact and genetic solutions of the 800-tonne ship.
- [[Graph Coloring]]: $\omega\le\chi\le\Delta+1$; the class graph needs 4 colours.
- [[Graph Partitioning]]: bisection and balanced partition.
- [[Single-Machine Scheduling]]: earliness and tardiness costs.

## Key dependency chains
```
NP-Hardness -> Metaheuristic -> Genetic Algorithm -> Crossover and Mutation Operators -> Constraint Handling
                    |                  |-> Schema Theorem -> Deceptive Problem
                    |                  |-> Genetic Programming
                    |                  |-> Niching Methods -> Multi-Objective Optimization -> NSGA-II
                    |
                    |-> Swarm Intelligence -> Ant Colony Optimization
                                         |-> Bees Algorithm
                                         |-> Particle Swarm Optimization

Assignment Problem -> Traveling Salesman Problem -> Vehicle Routing Problem
```

## Exam focus
No exam questions were downloaded. The graded activities show what was expected:
- For each problem, specify a genetic algorithm completely: chromosome, length, initialisation, infeasibility, stopping rule, fitness, selection, population size, crossover, mutation and replacement.
- Compare with the exact optimum from a solver, always as a percentage, and report the computing time.
- Run by hand, showing every random number: two cycles of an ant system with 3 ants, of a bees algorithm with 5 bees, and of a particle swarm with 5 particles in rings of 3 and $V_{max}=2$.
- Count schemata and apply the schema theorem to a population of four strings.
- Explain when a simple genetic algorithm fails on deceptive blocks as the string grows from 9 to 300 bits.
- Justify closure, sufficiency and constants for a genetic programming task.
- Final project: an exact model, a genetic algorithm and an ant colony on tours of 40, 100, 150 and 200 addresses.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Metaheurística | [[Metaheuristic]] |
| Algoritmo genético, cruce, mutación | [[Genetic Algorithm]] |
| Cruce de un punto, cruce uniforme | [[Crossover and Mutation Operators]] |
| Criterio de infactibilidad, penalización | [[Constraint Handling in Evolutionary Algorithms]] |
| Teorema del esquema | [[Schema Theorem]] |
| Problema engañoso | [[Deceptive Problem]] |
| Programación genética | [[Genetic Programming]] |
| Inteligencia de enjambre | [[Swarm Intelligence]] |
| Colonia / sistema de hormigas, feromona | [[Ant Colony Optimization]] |
| Algoritmo de abejas | [[Bees Algorithm]] |
| Optimización de enjambre de partículas | [[Particle Swarm Optimization]] |
| Optimización multimodal, nichos | [[Niching Methods]] |
| Optimización multiobjetivo, frente de Pareto | [[Multi-Objective Optimization]] |
| Problema del agente viajero | [[Traveling Salesman Problem]] |
| Problema de la mochila | [[Knapsack Problem]] |
| Coloración de grafos | [[Graph Coloring]] |
| Bisección de grafos, partición balanceada | [[Graph Partitioning]] |
| Secuenciación de tareas | [[Single-Machine Scheduling]] |

## Open questions
- [ ] The course contents also name coevolution and "other evolutionary methods" (evolution strategies, differential evolution). There are no slides for them, so they have no notes. Were they taught?
- [ ] The advanced unit is marked optional. Was it covered in class, or only posted?
- [ ] A linked Drive folder named "Presentaciones" shows no files to Claude. Does it contain decks that are missing here?
- [ ] The project notebooks need a corrected crossover before their genetic and ant colony results can be compared (see the warning in [[Traveling Salesman Problem]]).
- [ ] Not used: the course policy document, and the address lists of the project.
