---
title: "CSP Ordering Heuristics"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "4. Búsqueda con información parcial, incertidumbre y restricciones"
unit: "Constraint Satisfaction"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S07 (Heurísticas de propósito general); Russell & Norvig, AIMA 4e, §6.3.1"
tags: [intelligent-agents, constraint-satisfaction, heuristics]
---
## Definition
General-purpose rules for the two choices of [[Backtracking Search]].

**Which variable next?**
- **MRV** (minimum remaining values, "most constrained variable"): the one with the fewest values left in its domain.
- **Degree heuristic** ("most constraining variable"): the one in the most constraints with unassigned variables. Often the tie-breaker for MRV.
- **Relaxation factor**: the variables of the tightest constraints first, where the looseness of a constraint $c$ on variables with domains $D_x$ is
$$
R_c=\frac{|T_c|}{\left|\prod_{x\in c}D_x\right|},\qquad T_c=\text{tuples that satisfy } c .
$$

**Which value first?**
- **LCV** (least constraining value): the value that removes the fewest options from the neighbouring variables.

## Properties
### Variables fail first, values fail last
The two rules seem contradictory, and are not:
- *Every* variable must be assigned sooner or later, so it pays to start with the one most likely to fail: the failure prunes a larger subtree. If some variable has an empty domain, MRV picks it and detects the failure at once.
- Only *one* value per variable is needed, so it pays to try the most promising first.

If all the solutions are wanted, or there are none, the order of the values does not matter, because all of them get tried.

### Static or dynamic order
Degree and relaxation factor can be computed once, before searching. MRV is useful when it is dynamic, that is, when the domains shrink during the search. It therefore needs [[Constraint Propagation]] (at least forward checking) to maintain them.

### Interpretation of $R_c$
<!-- ADDED: canonical, not in course sources -->
$R_c$ is the probability that a uniformly random assignment satisfies $c$. If constraints were independent, the expected number of solutions would be $\prod_i|D_i|\cdot\prod_cR_c$. Problems where this is near 1 tend to be the hardest: with far more, a solution is easy to find; with far fewer, failure is quick to prove.

## Examples
The deck's CSP: $z_1\in\{1\}$, $z_2\in\{1,2\}$, $z_3\in\{1,2,3\}$, $z_4\in\{1,2,3,4\}$ with $z_1\le z_2$, $z_2\le z_3$, $z_2z_4>1$ and $z_3=z_4+2$.

**MRV**: sizes 1, 2, 3, 4, so the order is $z_1,z_2,z_3,z_4$.

**Degree**: $z_2$ is in 3 constraints, $z_3$ and $z_4$ in 2, $z_1$ in 1. Order $z_2,z_3,z_4,z_1$ (or $z_2,z_4,z_3,z_1$).

**Relaxation factor**:

| Constraint | $R_c$ |
|---|---|
| $z_3=z_4+2$ | $1/12\approx8\%$ |
| $z_2\le z_3$ | $5/6\approx83\%$ |
| $z_2z_4>1$ | $7/8\approx88\%$ |
| $z_1\le z_2$ | $2/2=100\%$ |

The tightest involves $z_3$ and $z_4$, so those go first. Only the pair $z_3=3$, $z_4=1$ satisfies it.

**LCV for $z_3$**: count the values removed from $z_2$ and $z_4$.
- $z_3=1$: $z_2$ loses 1 and $z_4$ loses all 4. Total 5.
- $z_3=2$: $z_4$ loses all 4. Total 4.
- $z_3=3$: $z_4$ keeps only 1, losing 3. Total 3. **Chosen.**

It leads to the unique solution $z_1=1$, $z_2=2$, $z_3=3$, $z_4=1$.

## See also
[[Backtracking Search]], [[Constraint Propagation]], [[Constraint Satisfaction Problem]], [[Heuristic Function]]
