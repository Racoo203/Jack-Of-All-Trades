---
title: "Belief-State Search"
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
source_ref: "TC2032 contents page, unit 4 (Problemas de búsqueda con información parcial); Russell & Norvig, AIMA 4e, §4.4"
tags: [intelligent-agents, search, partial-observability, planning]
---
## Definition
When the agent cannot observe the full state, it reasons about its **belief state** $b$: the *set* of physical states it could be in. Searching in belief space turns a partially observable problem into a fully observable one, because the agent always knows its own belief.

From a physical problem with Actions, Results, goal test and percepts:
- **Predict**: $\hat b=\text{Predict}(b,a)=\bigcup_{s\in b}\text{Results}(s,a)$.
- **Possible percepts**: $\{\text{Percept}(s):s\in\hat b\}$.
- **Update**: $b_o=\text{Update}(\hat b,o)=\{s\in\hat b:\ \text{Percept}(s)=o\}$.
- **Goal test**: every $s\in b$ is a goal.

## Properties
### Two cases
- **Sensorless (conformant) problem**: no percepts. The solution is a fixed sequence that works from every initial state, found by ordinary [[Tree Search and Graph Search|graph search]] over beliefs. The actions *coerce* the world into known states.
- **Partially observable**: the percept chooses among the $b_o$, which plays the role of nondeterminism, so [[AND-OR Search]] over beliefs gives a conditional plan.

### Perceiving never increases uncertainty
$b_o\subseteq\hat b$ for every percept. Acting can increase it: if the action is nondeterministic, $|\hat b|$ can exceed $|b|$. With deterministic actions $|\hat b|\le|b|$, and several states may merge into one.

### Size and pruning
With $N$ physical states there are $2^N-1$ non-empty beliefs, though few are usually reachable. Two facts prune the search:
- if a plan solves $b$, it solves every subset of $b$;
- so if $b$ cannot be solved, no superset of it can.

A graph search can therefore discard a belief that contains one already explored on a path at least as cheap.

### Relation to filtering
Predict and Update are the logical version of the two steps of the [[Forward Algorithm]]. Replacing sets by probability distributions gives the belief of a [[Hidden Markov Model]], and adding rewards gives the [[Partially Observable Markov Decision Process]].

## Examples
**Sensorless vacuum cleaner.** Two squares, 8 physical states: 2 positions times 4 dirt patterns. The agent knows nothing at the start.

| Action | What the agent knows afterwards | States left |
|---|---|---|
| (start) | nothing | 8 |
| Right | it is on the right | 4 |
| Suck | it is on the right, which is clean | 2 |
| Left | it is on the left, and the right is clean | 2 |
| Suck | both are clean | 1 |

The plan [Right, Suck, Left, Suck] works from any start, without a single percept.

**Localisation.** A robot with a map and four wall sensors starts with every cell possible. Each reading keeps the cells that match, and each move shifts the set. After a few steps, usually one cell is left.

## See also
[[AND-OR Search]], [[Online Search]], [[Partially Observable Markov Decision Process]], [[Forward Algorithm]], [[Task Environment]]
