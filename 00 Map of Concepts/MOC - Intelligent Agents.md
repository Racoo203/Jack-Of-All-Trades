---
subject: Intelligent Agents
type: MOC
course_code: TC2032
course_name_es: "Diseño de agentes inteligentes"
domain: multiple
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - intelligent-agents
---
## Where the notes live

A Tec class taught in Spanish, built on Russell & Norvig's *Artificial Intelligence: A Modern Approach*. Its project (reto) was a rover on Mars: characterise it as an agent, plan its route over a height map, and descend into a crater. Notes are filed by concept:

- `06 Machine Learning & AI/Intelligent Agents/`: what an agent is (flat folder)
- `06 Machine Learning & AI/Search and Problem Solving/`: five units, from problem formulation to constraint satisfaction
- `04 Optimization & Control/Metaheuristics/`: local search, which optimises a state and ignores the path
- notes from MA3001B that this class extended: [[Breadth First Search]] and [[Depth First Search]]. They keep their original course code and carry headings marked "(TC2032)".

New notes carry `course_code: TC2032` and the tag `intelligent-agents`.

```base
views:
  - type: table
    name: "Intelligent Agents notes"
    filters:
      and:
        - 'note.course_code == "TC2032"'
    groupBy:
      property: note.course_unit
      direction: ASC
    order:
      - file.name
      - note.status
```

## Concept narrative

An agent perceives and acts. A rational agent chooses the action with the best expected performance given what it has perceived, so designing one starts by describing its task environment (PEAS) and its properties. The harder the environment, the more the agent program needs: reflexes, a model of the world, goals, utilities, and learning.

An agent with a goal can plan by search. The world becomes a problem with states, actions, costs and a goal test, and the algorithms differ only in which node they expand next. Without extra knowledge they are breadth-first, depth-first, uniform-cost, iterative deepening and bidirectional search. With a heuristic they are greedy search and A*, which is optimal if the heuristic never overestimates (and is consistent, for graph search). The rover's route over the Mars map is this problem at real size.

When only the final state matters, local search keeps one state and improves it. Hill climbing gets stuck in local optima, simulated annealing escapes by accepting worse moves at first, and genetic algorithms recombine a population. The crater descent shows the difference: hill climbing stops on the slope, slow annealing reaches the bottom.

The last unit relaxes the assumptions (uncertain outcomes, partial observation, unknown maps) and exploits structure: a constraint satisfaction problem exposes its variables and constraints, so general heuristics and propagation prune the search without knowledge of the domain.

## Concept map

### 1. Inteligencia artificial, fundamentos y retos
- [[Artificial Intelligence]]: thinking or acting, like humans or rationally; history, Turing test, strong and weak AI
- Logic and expert systems appear in the first slides; their notes come from [[MOC - Knowledge-Based Systems]]

### 2. Teoría de agentes inteligentes
- [[Rational Agent]]: maximises expected performance given percepts and prior knowledge; rational is not omniscient
- [[Task Environment]]: PEAS, and the properties observable, deterministic, episodic, static, discrete, single-agent
- [[Agent Program Types]]: simple reflex, model-based, goal-based, utility-based, learning

### 3. Agentes inteligentes de búsqueda
**Formulation**
- [[Search Problem]]: initial state, actions, transition model, goal test, path cost
- [[Tree Search and Graph Search]]: frontier and explored set; comparison table of the uninformed strategies

**Uninformed**
- [[Breadth First Search]]: queue; fewest edges; $O(b^d)$ memory
- [[Depth First Search]]: stack; $O(bm)$ memory; neither complete nor optimal
- [[Uniform-Cost Search]]: smallest $g(n)$; optimal for costs $\ge\varepsilon$
- [[Iterative Deepening Search]]: depth limits $0,1,2,\dots$; $O(bd)$ memory
- [[Bidirectional Search]]: $2b^{d/2}\ll b^d$

**Informed**
- [[Heuristic Function]]: admissible $h\le h^*$; consistent $h(n)\le c+h(n')$; relaxed problems
- [[Greedy Best-First Search]]: $f=h$; fast, not optimal
- [[A-Star Search]]: $f=g+h$

**Local search**
- [[Local Search]]: landscape, neighbourhoods, metaheuristics
- [[Hill Climbing]]: best neighbour; random restarts need $1/p$ runs on average
- [[Simulated Annealing]]: accept a worse move with probability $e^{-\Delta E/T}$
- [[Local Beam Search]]: $k$ states that share information
- [[Genetic Algorithm]]: selection, crossover, mutation

### 4. Búsqueda con información parcial, incertidumbre y restricciones
**Uncertainty**
- [[AND-OR Search]]: nondeterministic actions, conditional plans
- [[Belief-State Search]]: search over sets of possible states
- [[Online Search]]: act while exploring; LRTA*

**Constraints**
- [[Constraint Satisfaction Problem]]: variables, domains, constraints; constraint graph
- [[Backtracking Search]]: depth-first, one variable per level
- [[CSP Ordering Heuristics]]: MRV, degree, relaxation factor, LCV
- [[Constraint Propagation]]: forward checking, arc consistency (AC-3)
- [[Look-Back Techniques]]: backjumping, backchecking, backmarking
- [[Min-Conflicts]]: local search for CSPs

## Key dependency chains
```
Rational Agent -> Task Environment -> Agent Program Types -> Search Problem

Search Problem -> Tree Search and Graph Search -> BFS, DFS -> Iterative Deepening
                                              |-> Uniform-Cost --+
                          Heuristic Function -> Greedy Best-First +-> A*

Search Problem -> Local Search -> Hill Climbing -> Simulated Annealing
                                              |-> Local Beam -> Genetic Algorithm

Search Problem + nondeterminism -> AND-OR -> Belief-State Search -> POMDP
Depth First Search -> Backtracking Search <- Constraint Satisfaction Problem
```

## Exam focus
Evaluation: activities and quizzes 40%, written exam 30%, project 30%. Quizzes were multiple choice, 25 minutes. The exercises show what was expected:
- Describe an agent with PEAS and classify its environment.
- Formulate a puzzle as a search problem: states, actions, goal, cost.
- Trace the order of expansion of BFS, DFS, uniform-cost, greedy and A* on a small graph, and compare the routes.
- Check whether a heuristic is admissible and whether it is consistent.
- Trace hill climbing and simulated annealing by hand, with the acceptance probability at each temperature.
- Formulate a CSP (variables, domains, constraints), draw its graph, and solve it with ordering heuristics and forward checking.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Agente racional | [[Rational Agent]] |
| Entorno de trabajo (PEAS) | [[Task Environment]] |
| Agente reactivo simple, basado en modelos, metas o utilidad | [[Agent Program Types]] |
| Agente que resuelve problemas (PSA) | [[Search Problem]] |
| Búsqueda primero en anchura | [[Breadth First Search]] |
| Búsqueda primero en profundidad | [[Depth First Search]] |
| Búsqueda de costo uniforme | [[Uniform-Cost Search]] |
| Profundización iterativa | [[Iterative Deepening Search]] |
| Búsqueda bidireccional | [[Bidirectional Search]] |
| Heurística admisible, consistente | [[Heuristic Function]] |
| Búsqueda voraz (codiciosa) | [[Greedy Best-First Search]] |
| Búsqueda local | [[Local Search]] |
| Alpinista | [[Hill Climbing]] |
| Recocido simulado | [[Simulated Annealing]] |
| Búsqueda por haz local | [[Local Beam Search]] |
| Algoritmos genéticos | [[Genetic Algorithm]] |
| Problema de satisfacción de restricciones | [[Constraint Satisfaction Problem]] |
| Backtracking | [[Backtracking Search]] |
| Búsqueda en línea | [[Online Search]] |

## Open questions
- [ ] The Canvas contents list AND-OR search, partial information, online search and local search for constraints in unit 4, but no slides for them were downloaded. Those four notes are canonical. Were they taught?
- [ ] Not written: minimax and game playing (only a link to the EasyAI library), planning languages, multi-agent systems, and the beliefs-desires-intentions (BDI) architecture mentioned by [[MOC - Reasoning and Uncertainty Methods]]. Nothing here shows they were taught.
- [ ] The Mars and crater results in [[A-Star Search]], [[Hill Climbing]] and [[Simulated Annealing]] were recomputed from the scaled maps in the course repository. They need not match your project report.
