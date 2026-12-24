---
title: "Look-Back Techniques"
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
source_ref: "TC2032 deck S07 (Técnicas de look back); Russell & Norvig, AIMA 4e, §6.3.3-6.3.4"
tags: [intelligent-agents, constraint-satisfaction, backtracking]
---
## Definition
**Look-back techniques** use what was learned from a failure in [[Backtracking Search]] to avoid repeating it. Chronological backtracking returns to the previous variable; these methods ask *which* variables caused the failure.

The **conflict set** of a variable $X$ is the set of earlier assignments that rule out some value of $X$.

- **Backjumping**: return to the most recent variable in the conflict set, skipping those that had no influence.
- **Backchecking**: remember pairs of assignments found to be incompatible, so as not to check them again.
- **Backmarking**: also remember which checks *succeeded* and are still valid because the variables involved have not changed.

Backjumping prunes the search tree. Backchecking and backmarking visit the same tree and save compatibility checks. They work best with a fixed variable order.

## Properties
### Backjumping is safe
If $X$ has no legal value, every value was ruled out by some variable in $\text{conf}(X)$. Changing a variable outside $\text{conf}(X)$ leaves all those conflicts in place, so $X$ would fail again. Jumping to the most recent member of $\text{conf}(X)$ therefore skips no solution. $\blacksquare$

### Simple backjumping adds nothing to forward checking
<!-- ADDED: canonical, not in course sources -->
Backjumping acts when a domain has become empty. Forward checking ([[Constraint Propagation]]) detects that empty domain earlier, at the assignment that removed the last value. So every branch pruned by simple backjumping is also pruned by forward checking.

### Conflict-directed backjumping
<!-- ADDED: canonical, not in course sources -->
The deeper version also handles failures that come from a whole set of later variables. When $X_j$ fails and the search jumps back to $X_i$, the conflict set is passed on:
$$
\text{conf}(X_i)\leftarrow\text{conf}(X_i)\cup\text{conf}(X_j)\setminus\{X_i\}.
$$
If $X_i$ then runs out of values, the next jump uses the combined set. This does prune beyond forward checking.

### Learning no-goods
<!-- ADDED: canonical, not in course sources -->
A minimal subset of a conflict set that causes the failure is a **no-good**. Storing it as a new constraint avoids the same failure in other branches. This *clause learning* is the key to modern SAT solvers.

## Examples
Colouring Australia with three colours, in the order Queensland, New South Wales, Victoria, Tasmania, South Australia. Assignment so far: Q = red, NSW = green, V = blue, T = red. South Australia touches Q, NSW and V, so it has no colour left.
- **Chronological**: change Tasmania. It is an island with no neighbours, so South Australia fails again with every colour.
- **Backjumping**: $\text{conf}(SA)=\{Q,NSW,V\}$; jump straight to Victoria.

## See also
[[Backtracking Search]], [[Constraint Propagation]], [[Constraint Satisfaction Problem]], [[CSP Ordering Heuristics]]
