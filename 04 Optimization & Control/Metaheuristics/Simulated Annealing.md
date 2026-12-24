---
title: "Simulated Annealing"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S06, Ejercicio 6, Actividad 4, project stage 3 (crater descent) with the crater map from the TC2032.101 repo; Russell & Norvig, AIMA 4e, §4.1.2; Hajek, Cooling schedules for optimal annealing (Math. Oper. Res. 13, 1988)"
tags: [intelligent-agents, local-search, metaheuristics, stochastic-optimization]
---
## Definition
**Simulated annealing** (SA) is [[Local Search]] that sometimes accepts a worse state, with a probability that falls over time. The name comes from metallurgy: a metal cooled slowly settles into a low-energy crystal, and one cooled fast keeps its defects.

To minimise a cost $E$, with temperature $T_k$ at step $k$:
```
function SIMULATED-ANNEALING(problem, schedule):
    current = initial state
    for k = 1, 2, ...:
        T = schedule(k)
        if T is (almost) 0: return current        # or the best state seen
        next = a random neighbour of current
        dE = E(next) - E(current)
        if dE < 0: current = next                 # better: always
        else: current = next with probability exp(-dE / T)
```
So a move that worsens the cost by $\Delta E\ge0$ is accepted with probability $e^{-\Delta E/T}$.

> [!warning] Sign of the exponent
> The course slide defines $\Delta E=\text{Value(current)}-\text{Value(next)}$ and accepts when $\Delta E>0$, which is minimisation, but then writes the probability as $e^{-\Delta E/T}$. For a worse state that $\Delta E$ is negative and the expression exceeds 1, so it would accept everything. With that definition the exponent is $+\Delta E/T$. Check: the probability must be below 1 for a worse move.

## Properties
### Effect of the temperature
Probability of accepting a move that is worse by 1:

| $T$ | 12 | 10 | 2 | 1 | 0.5 |
|---|---|---|---|---|---|
| $e^{-1/T}$ | 0.920 | 0.905 | 0.607 | 0.368 | 0.135 |

High $T$ is nearly a random walk (exploration). As $T\to0$ it becomes first-choice [[Hill Climbing]] (exploitation). What matters is the ratio $\Delta E/T$, so $T_0$ has to be chosen in the scale of the objective.

### Stationary distribution at a fixed temperature
<!-- ADDED: canonical, not in course sources -->
At constant $T$, SA is a [[Discrete-Time Markov Chain|Markov chain]] with the Metropolis rule. Suppose the proposal is symmetric, $q(s,s')=q(s',s)$, and the neighbourhood graph is connected. Then the stationary distribution is the Boltzmann distribution
$$
\pi_T(s)=\frac{e^{-E(s)/T}}{\sum_u e^{-E(u)/T}}.
$$
*Proof.* Check detailed balance. For $E(s')\ge E(s)$,
$$
\pi_T(s)\,q(s,s')\,e^{-(E(s')-E(s))/T}=\frac{e^{-E(s')/T}}{Z}\,q(s',s)\cdot1=\pi_T(s')\,P(s',s),
$$
since the move back is always accepted. Summing over $s$ gives $\pi_TP=\pi_T$. $\blacksquare$

**As $T\to0$ it concentrates on the global minima.** Let $E^*$ be the minimum and $\mathcal S^*$ the set where it is attained. Multiplying above and below by $e^{E^*/T}$, each term with $E(s)>E^*$ tends to 0 and each minimum contributes 1, so $\pi_T(s)\to1/\lvert\mathcal S^*\rvert$ on $\mathcal S^*$ and 0 elsewhere.

### Cooling schedule
<!-- ADDED: canonical, not in course sources -->
The chain has to stay close to $\pi_T$ while $T$ falls. Hajek's theorem: with $T_k=c/\log(k+1)$, SA converges in probability to the set of global minima if and only if $c\ge d^*$, where $d^*$ is the depth of the deepest local minimum that is not global (the climb needed to reach a lower state).

Logarithmic cooling is too slow in practice. The usual choices give up the guarantee:
- **geometric**: $T_k=T_0\,\alpha^k$, $\alpha$ slightly below 1;
- **linear**: $T_k=T_0-\beta k$.

### Practical choices
- $T_0$ high enough to accept most moves at the start.
- Cool slowly: the number of steps to go from $T_0$ to $T_f$ is $\ln(T_f/T_0)/\ln\alpha$.
- Save the best state visited, because the last one may not be the best.

## Examples
**Exercise 6.** Constant cooling: $T_0=12$ and $T$ falls by 2 per step. A move from cost 3 to cost 4 has $\Delta E=1$. At $T=12$ it is accepted if a uniform random number is below 0.920; at $T=2$, below 0.607.

**Crater descent**, same crater and start as in [[Hill Climbing]], where that method stops at 114.6 m.
<!-- ADDED: recomputed for this note from the project map -->

| $T_0$ | $\alpha$ | Final height |
|---|---|---|
| 1 | 0.999 or 0.9999 | 87.0 and 104.4 m |
| 5 | 0.9999 | 0.3 m in all 5 seeds |

The lowest point of the map is at 0.10 m. A high temperature and slow cooling cost about 62,000 steps. At $T_0=1$, climbs of 1 to 2 m are accepted too rarely to leave the pits.

**Fitting a curve** (Actividad 4, see [[Local Search]]). The course's SA found $(a,b,c)=(14,11,6)$ with maximum error 0.270. Checking all 4096 combinations confirms that it is the global optimum; the second best is $(14,12,7)$ with 0.480.

## See also
[[Local Search]], [[Hill Climbing]], [[Genetic Algorithm]], [[Local Beam Search]], [[Discrete-Time Markov Chain]], [[Exploration vs Exploitation]], [[Vehicle Routing Problem]]
