---
title: "Backward Chaining"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 4.1 - Razonamiento en Logica de Primer Orden y Prolog"
unit: "Automated Inference"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 7 and 9"
tags: [knowledge-based-systems, inference, logic-programming]
---
## Definition
**Backward chaining** is goal-driven inference on definite clauses ([[Horn Clause]]). To prove a goal, find a rule whose head matches it and prove each premise of that rule, recursively, until only facts are needed.

```
prove(goals, theta):
    if goals is empty: return theta
    g = first(goals) under theta
    for each clause (head :- body), with its variables renamed:
        s = unify(head, g)
        if s succeeds:
            result = prove(body + rest(goals), compose(theta, s))
            if result succeeds: return result      # otherwise try the next clause
    return failure
```

A fact is a clause with an empty body. The search is an **AND-OR** process: a goal succeeds if *some* clause proves it (OR), and a clause works if *all* its premises are proved (AND). The returned substitution is the answer to the query.

## Properties
### Soundness
If `prove` succeeds, each goal follows from the clause used and its premises by generalised modus ponens. By induction on the recursion, from the facts upwards, every goal is entailed. $\square$

### It is resolution with a fixed strategy
Start from the negated goal $\neg g_1\lor\dots\lor\neg g_n$. Resolving its first literal with the head of a definite clause gives a new goal clause: $g_1$ is replaced by the premises of that clause. This is **SLD resolution**, a form of input resolution, and it is refutation-complete for definite clauses as a *proof system*. See [[Resolution Refutation]].

### Depth-first search makes it incomplete in practice
A proof may exist and yet not be found, because the search follows one branch to the bottom ([[Depth First Search]]). With the clauses
$$
\mathit{Path}(x,y)\leftarrow\mathit{Path}(x,z),\mathit{Link}(z,y)\qquad\text{and}\qquad\mathit{Path}(x,y)\leftarrow\mathit{Link}(x,y)
$$
in that order, the goal $\mathit{Path}(a,b)$ immediately produces $\mathit{Path}(a,z)$, which produces another $\mathit{Path}(a,z')$, and so on forever. Swapping the two clauses finds first solutions but still loops when all solutions are requested.

Remedies: put base cases first and the recursive call last, check for repeated goals, or store solved goals (**tabling**).

### Cost
Memory is linear in the depth of the proof. Time can be exponential when the same subgoal is solved again and again. Memoising solved subgoals gives the efficiency of [[Forward Chaining]] while still exploring only relevant goals.

## Examples
Colonel West, goal $\mathit{Criminal}(\mathit{West})$ (clauses in [[Resolution Refutation]]):

```
Criminal(West)
├─ American(West)              fact
├─ Weapon(y)
│   └─ Missile(y)              fact, y = M1
├─ Sells(West, M1, z)          rule 2, z = Nono
│   ├─ Missile(M1)             fact
│   └─ Owns(Nono, M1)          fact
└─ Hostile(Nono)
    └─ Enemy(Nono, America)    fact
```

Bindings found on the left ($y=M_1$) carry over to the goals on the right. Only facts relevant to the goal are touched, and $\mathit{Missile}(M_1)$ is proved twice, which shows the repeated work.

## See also
[[Forward Chaining]], [[Horn Clause]], [[Unification]], [[Resolution Refutation]], [[Prolog]], [[Depth First Search]]
