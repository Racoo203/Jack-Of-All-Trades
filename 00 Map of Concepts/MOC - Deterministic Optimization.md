---
subject: Deterministic Optimization
type: MOC
course_code: MA2001B
course_name_es: "Optimización determinista"
domain: Optimization & Control
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - deterministic-optimization
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA2001B` in its frontmatter (plus `course_name` and `course_unit`), so this page is the course index. Concept folders holding its notes:

- `04 Optimization & Control/Linear Optimization/` (9: 3 in `LP Foundations/`, 3 in `Simplex Method/`, 3 in `Sensitivity and Duality/`)
- `04 Optimization & Control/Integer Programming/` (4, flat)
- `04 Optimization & Control/Network Optimization/` (6, flat)

Also written in the same batch, without a course code because the course did not teach it as such: [[Farkas' Lemma]] (`Linear Optimization/Sensitivity and Duality/`). Notes from other courses that this one connects to: [[Problem-Solving Cycle for Mathematical Modeling]] (MA2004B), [[Convex Set]], [[Karush–Kuhn–Tucker conditions]], [[Lagrange Multipliers]], [[Barrier Method]] (MA2008B), [[Dynamic programming]], [[Bellman equation]], [[Breadth First Search]], [[Graph (Topology)]].

```base
views:
  - type: table
    name: "MA2001B notes"
    filters:
      and:
        - 'note.course_code == "MA2001B"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

MA2001B (Tecnológico de Monterrey, spring 2024, taught in Spanish; solved with Excel Solver and GAMS) is an operations-research course in two halves.

The first half is linear programming. It starts with formulation: [[Linear Programming]] and its assumptions, then the [[Classic Linear Programming Models|classic model patterns]] (product mix, blending, multiperiod inventory, shift scheduling, cutting stock, cash flow). Next comes solution: the graphical method on the [[Feasible Region]], the [[Simplex Method]] in algebraic, tabular and matrix ([[Revised Simplex Method]]) form, and [[Big M and Two-Phase Methods|Big M and two-phase]] starts. It ends with post-optimal analysis: [[Sensitivity Analysis (LP)]] (shadow prices, ranges, reduced costs, 100% rule) explained by [[LP Duality]], with the [[Dual Simplex Method]] for re-optimization.

Módulo 2 adds modeling techniques with binary variables: [[Integer Programming]] and its [[Binary Variable Modeling Techniques|logical constraints]], the [[Knapsack Problem]].

The second half (the reto) is network models: the [[Minimum-Cost Flow Problem]] family, which includes the [[Transportation Problem]] (northwest corner, Vogel, $u_i+v_j$), the [[Assignment Problem]] (Hungarian method), the [[Shortest Path Problem]] and the [[Maximum Flow Problem]]. It also covers [[Branch and Bound]] for integer programs. The team challenge was a [[Vehicle Routing Problem]] for delivering seedlings to reforestation sites.

## Concept map

### Tema 1–2. Investigación de operaciones y formulación
- [[Linear Programming]]: $\max c^Tx$, $Ax\le b$, $x\ge0$; proportionality, additivity, divisibility, certainty; standard form with slack and surplus variables.
- [[Classic Linear Programming Models]]: blending ratios linearized; inventory balance $I_{t-1}+x_t-d_t=I_t$; covering constraints; cutting patterns.

### Tema 3. Método gráfico y método simplex
- [[Feasible Region]]: polyhedron; vertices = basic feasible solutions; an optimum is attained at a vertex.
- [[Simplex Method]]: entering variable by most negative $\bar c_j$; ratio test $\min\bar b_i/\bar a_{ik}$; special cases.
- [[Big M and Two-Phase Methods]]: artificial variables; infeasibility iff $w^*>0$.
- [[Revised Simplex Method]]: $x_B=B^{-1}b$, $y^T=c_B^TB^{-1}$, $\bar c_j=y^Ta_j-c_j$.

### Tema 4. Análisis de sensibilidad y dualidad
- [[Sensitivity Analysis (LP)]]: shadow price, feasibility and optimality intervals, reduced cost, 100% rule, new activity or constraint.
- [[LP Duality]]: dual construction table; weak and strong duality; complementary slackness; economic interpretation.
- [[Dual Simplex Method]]: optimal but infeasible tableau; leave by most negative $\bar b_r$, enter by $\min\lvert\bar c_j/\bar a_{rj}\rvert$.
- [[Farkas' Lemma]] (canonical): $Ax=b,\ x\ge0$ or $A^Ty\ge0,\ b^Ty<0$.

### Módulo 2. Algunas técnicas de modelación
- [[Integer Programming]]: IP, MIP, BIP; LP relaxation bound; total unimodularity.
- [[Binary Variable Modeling Techniques]]: $y_i\le y_j$; $x\le My$; either–or with $M$; semicontinuous $Ly\le x\le Uy$.
- [[Knapsack Problem]]: greedy LP relaxation; dynamic programming in $O(nW)$.

### Reto. Redes, transporte, programación entera y ruteo
- [[Minimum-Cost Flow Problem]]: conservation equations; integrality; spanning-tree bases.
- [[Transportation Problem]]: balancing with dummies; northwest corner, Vogel; $u_i+v_j$ test and loops.
- [[Assignment Problem]]: Hungarian method.
- [[Shortest Path Problem]]: Dijkstra; Bellman–Ford.
- [[Maximum Flow Problem]]: augmenting paths; max-flow min-cut; bipartite matching.
- [[Branch and Bound]]: branch on a fractional variable, fathom by infeasibility, bound or integrality.
- [[Vehicle Routing Problem]]: CVRP; Clarke–Wright savings; nearest neighbour; 2-opt.

## Key dependency chains

```
Linear Programming ──> Feasible Region (vertices = BFS) ──> Simplex Method ──> Big M / Two-Phase
Simplex Method ──> Revised Simplex (B⁻¹, y = c_B B⁻¹) ──> LP Duality ──> Sensitivity Analysis
LP Duality ──> Dual Simplex ──> re-optimization (new constraint, RHS out of range) ──> Branch and Bound
LP Duality ──> Farkas' Lemma ──> KKT conditions (MA2008B)
Linear Programming + integrality ──> Integer Programming ──> Binary Modeling Techniques, Knapsack
Minimum-Cost Flow (total unimodularity) ──> Transportation ──> Assignment
Minimum-Cost Flow ──> Shortest Path, Maximum Flow (max-flow min-cut = LP duality)
Shortest Path + Integer Programming ──> Vehicle Routing (heuristics)
```

## Exam focus

The argumentative exams were graded on model construction, analytical technique and systems thinking. Typical tasks:
- formulate an LP or IP from a word problem (variables with units, every constraint, the objective), and solve it in Excel Solver or GAMS;
- solve a two-variable LP graphically, naming the binding constraints;
- run the tabular simplex by hand, including Big M, and recognize unbounded, infeasible and alternative-optimum cases;
- read a sensitivity report: shadow prices and their ranges, reduced costs, the 100% rule, and whether to buy a resource at a given price;
- write the dual, interpret it economically, and re-optimize after adding a constraint or activity;
- for transportation problems, find an initial solution by northwest corner and by Vogel and test it with $u_i+v_j$; solve assignment problems by the Hungarian method;
- formulate network models (shortest path, maximum flow, minimum-cost flow) and run branch and bound on a small IP.

## Glossary (ES → EN)

| Español | Note |
|---|---|
| Investigación de operaciones, programación lineal (PL), supuestos | [[Linear Programming]] |
| Región factible, vértice, restricción activa, restricción redundante | [[Feasible Region]] |
| Problemas de mezclas, producción, inversión, turnos, corte | [[Classic Linear Programming Models]] |
| Método simplex algebraico / tabular, variables básicas y no básicas, variable de entrada / salida | [[Simplex Method]] |
| Variable de holgura / de exceso / artificial, método de la M grande, método de dos fases | [[Big M and Two-Phase Methods]] |
| Método simplex matricial | [[Revised Simplex Method]] |
| Análisis de sensibilidad, precio sombra, costo reducido, intervalo de factibilidad / optimalidad, regla del 100% | [[Sensitivity Analysis (LP)]] |
| Problema primal y dual, holgura complementaria, tabla primal-dual | [[LP Duality]] |
| Método simplex dual, reoptimización | [[Dual Simplex Method]] |
| Programación entera (PE, PEM, PEB), relajación lineal | [[Integer Programming]] |
| Decisiones binarias, condicionales, restricciones del tipo una u otra, costo fijo | [[Binary Variable Modeling Techniques]] |
| Problema de la mochila | [[Knapsack Problem]] |
| Ramificación y acotamiento | [[Branch and Bound]] |
| Flujo de costo mínimo, nodos fuente / de trasbordo / de demanda | [[Minimum-Cost Flow Problem]] |
| Problema de transporte, esquina noroeste, método de Vogel | [[Transportation Problem]] |
| Problema de asignación, método húngaro | [[Assignment Problem]] |
| Camino (ruta) más corto | [[Shortest Path Problem]] |
| Flujo máximo, corte mínimo | [[Maximum Flow Problem]] |
| Ruteo de vehículos, ahorros | [[Vehicle Routing Problem]] |

## Open questions

- [ ] The course slides keep their models and tableaux as images (no text layer in the pptx), so the notes' worked examples were rebuilt and re-solved, not copied. The machines example (30/20 revenue, 8 h per machine) and the car/van example are the course's; all others are standard textbook instances.
- [ ] Reduced-cost sign convention: the sensitivity slides say a negative reduced cost in a max problem "improves" the objective, which is impossible at an optimum under the $z_j-c_j$ convention the slides define. Flagged UNVERIFIED in [[Sensitivity Analysis (LP)]]; check against the solver output used in class.
- [ ] Not ingested: `Ejemplos.pdf` and `DantzigLP.pdf` (scanned, no text layer); the Excel workbook *Modelación de problemas lineales* (Solver models of the examples); `cplex.opt`; the OM Summer 2020 lecture notes (external reading, used only to check content); WebAssign/Canvas quizzes and rubric pages; the reto deliverables (team work, LaTeX reports).
- [ ] The reto's data (customer volumes and travel times) were not reproduced in [[Vehicle Routing Problem]]; its savings example is a separate small instance.
- [ ] Quadratic Programming remains a red link (it belongs to MA2008B, not this course).
