---
title: "Constraint Propagation"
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
source_ref: "TC2032 deck S07 (Look ahead, forward checking), Ejercicio 7; Russell & Norvig, AIMA 4e, §6.2, §6.3.2"
tags: [intelligent-agents, constraint-satisfaction, inference]
---
## Definition
**Constraint propagation** uses the constraints to remove values that cannot be part of any solution, before or during [[Backtracking Search]]. It is the "look ahead" family: it acts on the variables not yet assigned.

- **Forward checking** (FC): after $X=v$, remove from every unassigned neighbour of $X$ the values incompatible with $v$. If a domain becomes empty, backtrack at once.
- **Arc consistency**: the arc $X\to Y$ is consistent if for every $x\in D_X$ there is some $y\in D_Y$ that satisfies the constraint. A CSP is arc consistent if all its arcs are, in both directions.

**AC-3** makes a binary CSP arc consistent:
```
queue = all arcs (X, Y), in both directions
while queue is not empty:
    (X, Y) = pop(queue)
    remove from D_X every x with no compatible y in D_Y
    if D_X changed:
        if D_X is empty: return failure
        add (Z, X) for every neighbour Z of X other than Y
```

## Properties
### AC-3 is correct and costs $O(ed^3)$
It only removes values with no support, so it loses no solution. It ends when no arc can remove anything, which is arc consistency. *Cost*: with $e$ constraints and domains of size at most $d$, an arc $(Z,X)$ returns to the queue only when $D_X$ shrinks, at most $d$ times, so there are $O(ed)$ checks of $O(d^2)$ each. $\blacksquare$

### Forward checking vs arc consistency
FC only checks the arcs that point to the variable just assigned, so it misses conflicts between two unassigned variables. **MAC** (maintaining arc consistency) runs AC-3 after each assignment, starting from the neighbours of that variable. It detects strictly more than FC and costs more per node; on hard problems it usually pays off.

### Arc consistency is not enough
Three variables, all different, with domains $\{1,2\}$: every arc is consistent and there is no solution. Stronger levels exist:
- **Path consistency** considers triples.
- **$k$-consistency**: every consistent assignment of $k-1$ variables extends to any $k$-th one. If a CSP with $n$ variables is $i$-consistent for all $i\le n$, it is solved without backtracking, but reaching that costs exponential time in general.
- **Global constraints**: AllDifferent on $m$ variables with fewer than $m$ values in total fails immediately. That is the pigeonhole principle, and it detects the example above.

### Effect on the search
FC keeps the current domains up to date, which is what MRV needs ([[CSP Ordering Heuristics]]). The combination solves 20 queens with 145 assignments instead of 199,635 (table in [[Backtracking Search]]).

## Examples
**Exercise 7: solved by propagation alone.** $A,D,E\in\{1,2,3,4\}$, $B\in\{1,2,4\}$, $C\in\{1,3,4\}$, with $A=D$, $A\ne B$, $B\ne C$, $B\ne D$, $C<D$, and $E$ smaller than $A$, $B$, $C$ and $D$.
1. $C<D\le4$ removes 4 from $C$: $C\in\{1,3\}$.
2. $E<C$ removes 1 from $C$: $C=3$. So $E\in\{1,2\}$.
3. $C<D$: $D=4$. Then $A=D$ gives $A=4$.
4. $B\ne D$ removes 4 from $B$, and $E<B$ removes 1: $B=2$.
5. $E<B$: $E=1$.

The unique solution is $A=4,\ B=2,\ C=3,\ D=4,\ E=1$, with no backtracking.

**Forward checking with 8 queens.** The first queen at the top of column 1 removes its row and diagonal from the other columns: two values each, so every domain goes from 8 to 6.

## See also
[[Constraint Satisfaction Problem]], [[Backtracking Search]], [[CSP Ordering Heuristics]], [[Look-Back Techniques]], [[Unification]]
