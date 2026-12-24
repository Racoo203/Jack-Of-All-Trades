---
title: "Backtracking Search"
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
source_ref: "TC2032 deck S07, sample code (backtracking with SimpleAI); Russell & Norvig, AIMA 4e, §6.3"
tags: [intelligent-agents, constraint-satisfaction, algorithms]
---
## Definition
**Backtracking search** (BT) solves a [[Constraint Satisfaction Problem]] by extending a consistent partial assignment one variable at a time, and undoing the last decision when no value fits. It is [[Depth First Search]] with one variable per level and a consistency check at every step.

```
function BACKTRACK(assignment, csp):
    if assignment is complete: return it
    X = SELECT-VARIABLE(csp, assignment)
    for each v in ORDER-VALUES(X, assignment, csp):
        if v is consistent with assignment:
            add {X = v};  inferences = INFER(csp, X, v)
            if inferences != failure:
                result = BACKTRACK(assignment + inferences, csp)
                if result != failure: return result
            remove {X = v} and inferences
    return failure
```

## Properties
### Correctness
Only consistent partial assignments are extended, so any complete one is a solution. A discarded branch contains no solution, because adding variables cannot repair a violated constraint. So BT is complete: it finds a solution or proves there is none. Time is $O(d^n)$ in the worst case, and memory is linear in $n$.

### What goes wrong with plain BT
- **Late detection of conflicts**: a doomed branch is explored until the conflict shows up.
- **Redundant work (thrashing)**: the same failure is rediscovered in many branches, because chronological backtracking changes the *most recent* variable even if it had nothing to do with the failure.

### Four places to improve it
| Question | Technique |
|---|---|
| Which variable next? | MRV, degree: [[CSP Ordering Heuristics]] |
| Which value first? | LCV: [[CSP Ordering Heuristics]] |
| What does this choice imply for the rest? | look ahead: [[Constraint Propagation]] |
| Where to return after a failure? | look back: [[Look-Back Techniques]] |

These improvements are independent of the domain and combine well.

## Examples
**Map colouring** with the graph of [[Constraint Satisfaction Problem]], in the order $R_1,R_2,R_3,R_4$ and colours blue, green, yellow:
1. $R_1$ = blue.
2. $R_2$: blue conflicts; green.
3. $R_3$: blue and green conflict; yellow.
4. $R_4$: blue (it only touches $R_2$). First solution.

Continuing from there, $R_4$ = yellow gives a second one.

**$n$ queens**, one variable per column, trying rows in order. Assignments made until the first solution:
<!-- ADDED: computed for this note -->

| $n$ | Plain BT | BT + forward checking | BT + MRV + forward checking |
|---|---|---|---|
| 8 | 113 | 88 | 75 |
| 20 | 199,635 | 145,151 | 145 |

With 8 queens the improvements hardly matter. With 20, choosing the variable well divides the work by more than a thousand.

## See also
[[Constraint Satisfaction Problem]], [[Depth First Search]], [[CSP Ordering Heuristics]], [[Constraint Propagation]], [[Look-Back Techniques]], [[Branch and Bound]]
