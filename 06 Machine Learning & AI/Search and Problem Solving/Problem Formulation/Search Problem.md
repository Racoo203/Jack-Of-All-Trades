---
title: "Search Problem"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
unit: "Problem Formulation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S03 (Agentes que resuelven problemas), Programación de PSA, Ejercicio 3, Actividad 2; Russell & Norvig, AIMA 4e, §3.1-3.2"
tags: [intelligent-agents, search, problem-formulation]
---
## Definition
A **problem-solving agent** (PSA) is a goal-based agent that finds a sequence of actions before it acts: it formulates a goal, formulates a problem, **searches** for a solution and executes it.

A well-defined **search problem** consists of:
1. a **state** representation and an **initial state** $s_0$;
2. the **actions** $\text{Actions}(s)$ applicable in each state;
3. a **transition model** $\text{Result}(s,a)$ (the *successor function* returns the pairs of action and successor);
4. a **goal test** on states;
5. an **action cost** $c(s,a,s')\ge0$.

The first three define the **state space**: the set of states reachable from $s_0$, seen as a directed graph with states as nodes and actions as arcs. A **path** is a sequence of states joined by actions, a **solution** is a path from $s_0$ to a goal state, and an **optimal solution** has the lowest total cost.

## Properties
### Assumptions
The plan is executed without looking at the percepts (open-loop control), which is only safe if the [[Task Environment]] is fully observable, deterministic, static, discrete and known. Dropping an assumption leads to [[AND-OR Search]] (nondeterministic), [[Belief-State Search]] (partially observable) or [[Online Search]] (unknown).

### A formulation is an abstraction
Details are removed from states and actions. The abstraction is *valid* if any abstract solution can be expanded into a real one, and *useful* if carrying out the abstract actions is easier than the original problem. Two rules help:
- Put in the state only what the actions and the goal test need.
- Put constraints in Actions, so illegal states are never generated.

### The formulation decides the size of the space
For 8 queens, placing 8 queens on any squares one at a time gives $64\cdot63\cdots57\approx1.8\times10^{14}$ sequences. Placing one queen per column, only on squares not yet attacked, leaves 2,057 states. The algorithm is the same; only the formulation changed.

### States as logical sentences
For planning problems such as stacking blocks, a state is a set of facts and an action is an operator with **preconditions**, a **delete list** and an **add list**. For example:

| Operator | Preconditions | Delete | Add |
|---|---|---|---|
| PickUp(X) | hand-empty, on-table(X), clear(X) | hand-empty, on-table(X), clear(X) | holding(X) |
| PutDown(X) | holding(X) | holding(X) | hand-empty, on-table(X), clear(X) |
| Unstack(X,Y) | hand-empty, on(X,Y), clear(X) | hand-empty, on(X,Y), clear(X) | holding(X), clear(Y) |
| Stack(X,Y) | holding(X), clear(Y) | holding(X), clear(Y) | hand-empty, on(X,Y), clear(X) |

The facts are atoms of [[First-Order Logic]], and the operators define the transition model.

### Standard and real-world problems
Standardised problems (vacuum world, 8-puzzle, $n$ queens, water jugs, cryptarithmetic) exist to compare methods. Real-world ones include route finding, the travelling salesman problem, VLSI layout, robot navigation and assembly sequencing.

## Examples
**Missionaries and cannibals.** Three of each must cross a river in a boat for one or two people, and cannibals may never outnumber missionaries on a bank that has missionaries.
- State: $(m,c,b)$ = missionaries, cannibals and boats on the starting bank. Initial state $(3,3,1)$, goal $(0,0,0)$.
- Actions: cross with 1M, 1C, 2M, 2C or 1M+1C. Each crossing costs 1.
- Only 16 states are reachable, and the shortest solution takes **11 crossings**.

**Three jugs** (capacities 8, 5 and 3; split 8 litres into 4 and 4 with no marks). State $(a,b,c)$, initial $(8,0,0)$, goal $(4,4,0)$. The action "pour $i$ into $j$" moves $\min(\text{content}_i,\ \text{room}_j)$. [[Breadth First Search]] gives 7 pours:
$$(8,0,0)\to(3,5,0)\to(3,2,3)\to(6,2,0)\to(6,0,2)\to(1,5,2)\to(1,4,3)\to(4,4,0).$$

**Cleanup puzzle** (Actividad 2: clicking a cell of an $n\times n$ board flips its horizontal and vertical neighbours; empty the board).
<!-- ADDED: canonical, not in course sources -->
As a search problem, the states are the $2^{n^2}$ boards. A better formulation notices that clicks commute and that clicking twice does nothing, so a solution is just a *set* of cells $x\in\{0,1\}^{n^2}$ with
$$
Mx=b \pmod 2,
$$
where $M$ is the adjacency matrix of the grid and $b$ the starting board. Gaussian elimination over $\mathbb F_2$ solves this in polynomial time. For $n=11$, $M$ has rank 110 out of 121, so only one board in $2^{11}$ is solvable, and each solvable board has $2^{11}$ solutions. The fewest-clicks solution is the lightest of these.

## See also
[[Tree Search and Graph Search]], [[Agent Program Types]], [[Task Environment]], [[Heuristic Function]], [[Constraint Satisfaction Problem]], [[Graph Codifying]], [[Shortest Path Problem]]
