---
title: "Rational Agent"
domain: "Machine Learning & AI"
course: "Intelligent Agents"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "2. Teoría de agentes inteligentes"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S02 (Agentes inteligentes); Russell & Norvig, AIMA 4e, §2.1-2.2"
tags: [intelligent-agents, agents, rationality]
---
## Definition
An **agent** is anything that perceives its environment through **sensors** and acts on it through **actuators** (effectors).
- A **percept** is what the sensors report at one instant. The **percept sequence** is everything perceived so far.
- The **agent function** maps every percept sequence to an action, $f:\mathcal P^{*}\to\mathcal A$. It is the external, mathematical description of the behaviour.
- The **agent program** is the implementation: it receives the *current* percept and returns an action. Agent = architecture + program.

A **rational agent** chooses, for each possible percept sequence, an action expected to maximise its **performance measure**, given the evidence in the percept sequence and its built-in knowledge:
$$
f(p_{1:t})\in\arg\max_{a\in\mathcal A}\ \mathbb E\left[\,\text{performance}\mid p_{1:t},\,a,\,\text{prior knowledge}\,\right].
$$

## Properties
### What rationality depends on
Four things, so "is this agent rational?" has no answer until all four are fixed:
1. the performance measure that defines success;
2. the agent's prior knowledge of the environment;
3. the actions it can perform;
4. the percept sequence to date.

### Rational is not omniscient
Rationality maximises *expected* performance; omniscience would maximise *actual* performance. An agent that crosses a street after looking both ways and is hit by a falling aircraft door acted rationally. Judging by the outcome alone would demand knowledge the agent could not have.

Two consequences:
- **Information gathering** is part of rationality. Crossing without looking is irrational, because looking has positive expected value. The [[Expected Value of Perfect Information]] measures how much.
- **Learning and autonomy.** A rational agent should compensate for missing or wrong prior knowledge by learning from its percepts. An agent that relies only on its designer's knowledge lacks autonomy.

### Measure the environment, not the behaviour
The performance measure should score the states of the *environment*, not what the designer imagines the agent should do. A vacuum cleaner paid per unit of dirt collected can maximise its score by dumping the dirt and collecting it again. Paying per clean square per time step removes the loophole. The same failure appears in reinforcement learning when a [[Reward function]] is badly specified.

### The agent function can be astronomically large
With $|\mathcal P|$ possible percepts and a lifetime of $T$ steps, a table of the agent function needs
$$
\sum_{t=1}^{T}|\mathcal P|^{t}
$$
entries. The task of AI is to find small programs that produce rational behaviour without that table; [[Agent Program Types]] lists the standard designs.

### Relation to reinforcement learning and decision theory
The [[Agent-environment Interface]] is the same loop with the performance measure delivered as a reward signal. If performance is a [[Utility function]] over outcomes, rationality is the principle of maximum [[Expected utility]].

## Examples
**Vacuum world.** Two squares, $A$ and $B$, each clean or dirty. Percept: (location, dirty?). Actions: Left, Right, Suck. Program: if dirty, Suck; else move to the other square.
- With one point per clean square per time step, and known dynamics where clean squares stay clean, this agent is rational.
- Add a penalty of one point per movement and it is not: once both squares are clean it keeps oscillating. A better agent remembers what it has cleaned and stops.

The program is the same in both cases. Only the performance measure changed.

## See also
[[Task Environment]], [[Agent Program Types]], [[Agent-environment Interface]], [[Expected utility]], [[Artificial Intelligence]], [[Expected Value of Perfect Information]]
