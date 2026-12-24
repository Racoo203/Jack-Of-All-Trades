---
title: "Partially Observable Markov Decision Process"
domain: "Dynamic Programming & Reinforcement Learning"
course: "Markov Decision Processes"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 17 (POMDPs); Kaelbling, Littman & Cassandra, Planning and acting in partially observable stochastic domains (Artificial Intelligence 101, 1998)"
tags: [reinforcement-learning, mdp, pomdp]
---
## Definition
A **partially observable Markov decision process** (POMDP) is a [[Markov Decision Process]] in which the agent does not see the state. It is a tuple $(\mathcal S,\mathcal A,T,R,\Omega,O,\gamma)$:
- states $\mathcal S$, actions $\mathcal A$, transition model $T(s'\mid s,a)$, [[Reward function]] $R(s,a)$ and [[Discount factor]] $\gamma$, as in an MDP;
- observations $\Omega$ and a sensor model $O(o\mid s',a)$, the probability of observing $o$ after action $a$ leads to $s'$.

The agent keeps a **belief state** $b$, a probability distribution over $\mathcal S$. After taking $a$ and observing $o$ it updates
$$
b'(s')=\alpha\,O(o\mid s',a)\sum_{s}T(s'\mid s,a)\,b(s),
$$
which is one step of the [[Forward Algorithm]] of a [[Hidden Markov Model]] whose transition matrix depends on the action. A policy maps beliefs to actions, $\pi(b)$.

## Properties
### The belief MDP
The belief is a sufficient statistic for the whole action-observation history, and it evolves as a Markov process: the next belief depends only on $b$, $a$ and $o$, and $P(o\mid b,a)=\sum_{s'}O(o\mid s',a)\sum_sT(s'\mid s,a)b(s)$. So a POMDP is an MDP over the continuous space of beliefs, with reward $\rho(b,a)=\sum_s b(s)R(s,a)$. Its [[Bellman equation]] is
$$
V^*(b)=\max_{a}\Big[\rho(b,a)+\gamma\sum_{o}P(o\mid b,a)\,V^*\big(b'_{a,o}\big)\Big].
$$
The optimal policy of the POMDP is the optimal policy of this belief MDP.

### Value functions are piecewise-linear and convex
For a finite horizon, $V^*(b)=\max_{\alpha\in\Gamma}\sum_s\alpha(s)\,b(s)$ for a finite set $\Gamma$ of "alpha vectors", each the value of following one conditional plan from each state. Exact value iteration ([[Value Iteration Equation]]) builds $\Gamma$ backwards, but the set can grow exponentially per step, and solving finite-horizon POMDPs exactly is PSPACE-hard. Practical methods approximate: point-based value iteration on sampled beliefs, online look-ahead search from the current belief, or deep RL with a recurrent network that keeps an implicit belief.

### Information-gathering actions
Because the value depends on the belief, actions that only reduce uncertainty (look, listen, test) can be optimal even though they earn no reward. In an MDP such actions are never worth taking; in a POMDP their worth is the value of information, as in a [[Decision Network]] ([[Expected Value of Perfect Information]]).

### Why a reactive policy is not enough
A policy that maps only the current observation to an action can be arbitrarily worse than a belief-based one, and the best memoryless policy may need to be stochastic ([[Deterministic & Stochastic policies]]). This is the partial-observability failure mode mentioned in [[Bellman equation]] and [[Value-based]].

## Examples
**Tiger problem.** A tiger is behind the left or the right door, $b=\langle0.5,0.5\rangle$. Opening the tiger door costs 100, the other door pays 10; "listen" costs 1 and reports the correct side with probability 0.85. After one "hear left", $b(\text{left})=0.85$. After two consistent readings, $b(\text{left})=0.85^2/(0.85^2+0.15^2)\approx0.970$ (the transition is the identity while listening, so only the update step changes the belief). Opening the right door at $b=0.5$ has expected reward $0.5(10)+0.5(-100)=-45$, so listening first is clearly better.

## See also
[[Markov Decision Process]], [[Hidden Markov Model]], [[Forward Algorithm]], [[Bellman equation]], [[Value Iteration Equation]], [[Kalman Filter]], [[Exploration vs Exploitation]], [[Sufficient statistic]], [[Belief-State Search]]
