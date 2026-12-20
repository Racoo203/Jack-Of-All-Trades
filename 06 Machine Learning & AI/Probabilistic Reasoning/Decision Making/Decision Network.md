---
title: "Decision Network"
domain: "Machine Learning & AI"
course: "Probabilistic Reasoning"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 4 - Toma de decisiones"
unit: "Decision Making"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2014 Actividad PBL 4 spec (utility_function, maximize_utility); Russell & Norvig, AIMA 4e, ch. 16 (decision networks)"
tags: [reasoning-uncertainty, decision-theory, probabilistic-graphical-models]
---
## Definition
A **decision network** (influence diagram) extends a [[Bayesian Network]] with two new node types:
- **chance nodes** (ovals): random variables with CPTs, as in a Bayesian network;
- **decision nodes** (rectangles): variables whose value the agent chooses;
- **utility nodes** (diamonds): a deterministic function $U$ of their parents (chance and decision nodes), the agent's [[Utility function]].

Arcs into a chance node mean probabilistic dependence; arcs into a decision node mean "known when the decision is made" (information arcs).

**Evaluation (single decision).**
1. Set the evidence variables to their observed values $e$.
2. For each possible action $a$: set the decision node to $a$, compute the posterior of the utility node's chance parents with any Bayesian-network inference algorithm, and compute the [[Expected utility]]
$$
EU(a\mid e)=\sum_{s}P(s\mid a,e)\,U(s,a).
$$
3. Return $a^*=\arg\max_a EU(a\mid e)$, the **maximum expected utility** (MEU) action.

## Properties
### What the network adds over a payoff table
In [[Decision Making Under Risk]], states have fixed probabilities and the payoff table is given. A decision network computes the probabilities from a causal model and the current evidence, so the same network answers "what should I do?" for any combination of observations. PBL 4 does exactly this: `utility_function` encodes $U$, and `maximize_utility` runs step 2 for each action under different evidence.

### Utility nodes vs action-utility tables
If the outcome nodes are summed out, one can store $U(a,e)$ directly (an action-utility table, the decision-network analogue of a Q-function). It is more compact but must be rebuilt when the model changes.

### Value of information
Adding a chance node that could be observed before deciding, and comparing MEU with and without it, gives the [[Expected Value of Perfect Information]] of that observation. Information can never lower the expected utility, but it can be worth nothing when no outcome of the observation changes the decision.

### Sequential decisions
A network with several ordered decision nodes is solved backwards (the last decision first), which is [[Dynamic programming]]; decision trees in decision analysis are the unrolled form. Over an unbounded horizon this becomes a [[Markov Decision Process]], or a [[Partially Observable Markov Decision Process]] when the state is hidden.

## Examples
Decide whether to **take** or **leave** an umbrella. Chance nodes: Rain ($P(\text{rain})=0.3$) and Forecast, a child of Rain with $P(\text{rainy forecast}\mid\text{rain})=0.7$ and $P(\text{rainy forecast}\mid\text{dry})=0.2$. Utility: take and rain 70, take and dry 20, leave and rain 0, leave and dry 100.
- No forecast: $EU(\text{take})=0.3(70)+0.7(20)=35$; $EU(\text{leave})=0.7(100)=70$. Leave it.
- Forecast "rainy": $P(\text{rain}\mid\text{rainy})=0.21/0.35=0.6$; $EU(\text{take})=50$, $EU(\text{leave})=40$. Take it.
- Forecast "sunny": $P(\text{rain}\mid\text{sunny})=0.09/0.65\approx0.138$; $EU(\text{take})\approx26.9$, $EU(\text{leave})\approx86.2$. Leave it.

With the forecast, expected utility is $0.35(50)+0.65(86.15)=73.5$, against $70$ without it, so the forecast is worth $3.5$ utility units. The computation is worked out in [[Expected Value of Perfect Information]].

## See also
[[Bayesian Network]], [[Expected utility]], [[Utility function]], [[Expected Value of Perfect Information]], [[Decision Making Under Risk]], [[Markov Decision Process]]
