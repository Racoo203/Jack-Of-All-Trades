---
title: "Agent Program Types"
domain: "Machine Learning & AI"
course: "Intelligent Agents"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "2. Teoría de agentes inteligentes"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S02 (Estructura de agentes inteligentes); Russell & Norvig, AIMA 4e, §2.4"
tags: [intelligent-agents, agents, agent-architecture]
---
## Definition
An **agent program** maps the current percept to an action, keeping whatever internal state it needs. The course distinguishes a table-driven baseline, four basic designs of increasing power, and a learning wrapper that can be put around any of them.

| Type | Keeps | Chooses by | Enough when |
|---|---|---|---|
| Table-driven | the percept sequence | table look-up | never practical |
| Simple reflex | nothing | condition-action rules on the current percept | the environment is fully observable |
| Model-based reflex | internal state | rules on the estimated state | partially observable, rules suffice |
| Goal-based | state + goal | does this action lead to the goal? | the goal varies; needs search or planning |
| Utility-based | state + utility function | which action has the highest expected utility? | goals conflict or outcomes are uncertain |

## Properties
### Table-driven agent
Append the percept to the sequence, look the sequence up, return the action. It implements any agent function, but the table has $\sum_{t=1}^T|\mathcal P|^t$ entries: nobody can store it, fill it or learn it.

### Simple reflex agent
```
function SIMPLE-REFLEX-AGENT(percept):
    state  = INTERPRET(percept)
    rule   = MATCH(state, rules)
    return rule.action
```
The action depends only on the current percept: $a=\pi(\text{percept})$. A thermostat is the standard case. With partial observability, two different states can look the same and need different actions, and a deterministic reflex agent can then loop forever. Randomising the action can break the loop.

### Model-based reflex agent
```
function MODEL-BASED-AGENT(percept):
    state  = UPDATE(state, last_action, percept, model)
    rule   = MATCH(state, rules)
    last_action = rule.action
    return last_action
```
The model has two parts: how the world changes (by itself and through the agent's actions), and how states produce percepts. In a probabilistic world, UPDATE is the filtering step of the [[Forward Algorithm]].

### Goal-based agent
It combines the model with a description of desirable states and asks what will happen if it does $A$. The knowledge that supports its decisions is explicit, so changing the goal changes the behaviour without rewriting rules. The problem-solving agents of this course are goal-based: they look for an action sequence with a [[Search Problem]].

### Utility-based agent
A goal only separates success from failure. A [[Utility function]] $U:\text{states}\to\mathbb R$ ranks states, which matters when goals conflict (fast vs safe) or none is certain to be reached. The agent maximises [[Expected utility]]; [[Decision Network]] and [[Markov Decision Process]] are its computational forms.

### Learning agent
Four components:
- **Performance element**: chooses the actions (any of the designs above).
- **Critic**: compares the results with a fixed performance standard and gives feedback.
- **Learning element**: uses the feedback to change the performance element.
- **Problem generator**: proposes exploratory actions that may be worse now and informative later. This is [[Exploration vs Exploitation]].

The performance standard has to stay outside the agent. If the agent could change it, it would lower the bar instead of improving.

### Each design contains the previous one
<!-- ADDED: canonical, not in course sources -->
A simple reflex agent is a model-based one whose state is just the percept. A goal is a utility with values 0 and 1. So the ladder is one of generality, and the cost of computing the action grows with it. Use the simplest design that is rational for the [[Task Environment]].

## Examples
**Taxi driver as a learning agent.** The performance element drives. The critic notices the reaction of other drivers when the taxi changes lane without signalling. The learning element adds a rule against it. The problem generator suggests trying the brakes on different surfaces.

**Choosing a type.**
- Greenhouse temperature control: simple reflex, or model-based if the heating acts with delay.
- Fire-fighting robot in a maze: goal-based, with a model, because it must remember the map.
- Investment agent: utility-based, because return and risk conflict.

## See also
[[Rational Agent]], [[Task Environment]], [[Search Problem]], [[Utility function]], [[Expected utility]], [[Knowledge-Based Agent]], [[Markov Decision Process]]
