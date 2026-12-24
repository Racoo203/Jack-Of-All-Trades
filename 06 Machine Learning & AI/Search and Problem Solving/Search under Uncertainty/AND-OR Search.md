---
title: "AND-OR Search"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "4. Búsqueda con información parcial, incertidumbre y restricciones"
unit: "Search under Uncertainty"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC2032 contents page, unit 4 (El algoritmo AND-OR); Russell & Norvig, AIMA 4e, §4.3"
tags: [intelligent-agents, search, nondeterminism, planning]
---
## Definition
In a **nondeterministic** environment an action can have several outcomes: the transition model returns a *set*, $\text{Results}(s,a)\subseteq\mathcal S$. A fixed sequence of actions is no longer enough. The solution is a **conditional plan** (strategy) that says what to do after each possible outcome.

The search tree alternates two kinds of node:
- **OR nodes**: the agent chooses *one* action.
- **AND nodes**: the environment chooses the outcome, so the plan must cover *all* of them.

A solution is a subtree with a goal at every leaf, one action at each OR node and every outcome at each AND node.

```
function OR-SEARCH(state, path):
    if state is a goal: return empty plan
    if state in path: return failure                 # cycle
    for each action a:
        plan = AND-SEARCH(Results(state, a), [state] + path)
        if plan != failure: return [a, plan]
    return failure

function AND-SEARCH(states, path):
    for each s in states:
        plan[s] = OR-SEARCH(s, path)
        if plan[s] == failure: return failure
    return "if s1 then plan[s1] else if s2 then plan[s2] ..."
```

## Properties
### Correctness and termination
The algorithm is depth-first. Failing on a state repeated in the current path guarantees termination in a finite space. It loses no acyclic solution: if a plan passes through $s$ twice on one branch, the subplan used at the second visit would also work at the first.

### Cyclic solutions
If an action can fail and leave the state unchanged (a slippery floor), there may be no acyclic plan. A **cyclic plan** such as "keep moving right until you are at B" is a solution if every leaf is a goal and a leaf can be reached from every point of the plan. It only works if each outcome eventually occurs, that is, if failures are random and not permanent.

### Best-first version
AO* searches the AND-OR graph with a heuristic, as [[A-Star Search]] does for ordinary graphs. The cost of an AND node combines its children: the maximum for the worst case, or the expected value if probabilities are known.

### Relation to other models
- With probabilities on the outcomes, the problem is a [[Markov Decision Process]], and the plan becomes a policy.
- With an opponent choosing the outcomes, OR and AND nodes are the MAX and MIN nodes of a game tree.
- Backward chaining over rules is also an AND-OR search: a goal can be proved by any rule (OR), and a rule needs all its premises (AND). See [[Backward Chaining]].

## Examples
**Erratic vacuum cleaner.** Two squares. Suck on a dirty square cleans it and *sometimes* cleans the other one too; on a clean square it sometimes drops dirt. Start: agent on the left, both squares dirty.

Suck has two outcomes: (i) both squares are clean, which is a goal; (ii) only the left one is clean. For (ii), Right and then Suck finishes. The plan is
$$
[\text{Suck},\ \textbf{if } \text{right is dirty } \textbf{then } [\text{Right},\text{Suck}]\ \textbf{else } [\,]\,].
$$
The last Suck is on a dirty square, so it cannot drop dirt, and every outcome is a goal.

## See also
[[Search Problem]], [[Belief-State Search]], [[Online Search]], [[Markov Decision Process]], [[Task Environment]]
