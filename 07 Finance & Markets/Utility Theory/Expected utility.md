---
title: Expected utility
domain: Finance & Markets
course: "Utility Theory"
course_code: "MA2014"
course_name: "Reasoning and Uncertainty Methods"
course_unit: "Modulo 4 - Toma de decisiones"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 16 (utility theory); von Neumann & Morgenstern, Theory of Games and Economic Behavior (1944)"
tags: [reasoning-uncertainty, utility-theory, decision-theory]
---
## Definition
A **lottery** $L=[p_1,S_1;\dots;p_n,S_n]$ yields outcome $S_i$ with probability $p_i$ ($\sum p_i=1$); outcomes may themselves be lotteries. Given a [[Utility function]] $U$ on outcomes, the **expected utility** of a lottery is
$$
U(L)=\sum_{i=1}^{n}p_i\,U(S_i).
$$
For an action $a$ taken with evidence $e$, whose result state $S$ is uncertain,
$$
EU(a\mid e)=\sum_{s}P(\text{Result}(a)=s\mid a,e)\,U(s).
$$
The **principle of maximum expected utility (MEU)**: a rational agent chooses $a^*=\arg\max_a EU(a\mid e)$.

## Properties
### The von Neumann-Morgenstern axioms
Write $A\succ B$ (prefer), $A\sim B$ (indifferent), $A\succsim B$ (prefer or indifferent). The axioms on preferences over lotteries are:
1. **Orderability (completeness):** exactly one of $A\succ B$, $B\succ A$, $A\sim B$ holds.
2. **Transitivity:** $A\succ B$ and $B\succ C$ imply $A\succ C$.
3. **Continuity:** if $A\succ B\succ C$, there is $p$ with $[p,A;\,1-p,C]\sim B$.
4. **Substitutability (independence):** if $A\sim B$ then $[p,A;\,1-p,C]\sim[p,B;\,1-p,C]$ (also with $\succ$).
5. **Monotonicity:** if $A\succ B$, then $[p,A;\,1-p,B]\succsim[q,A;\,1-q,B]$ exactly when $p\ge q$.
6. **Decomposability:** compound lotteries reduce to simple ones by the laws of probability.

### The utility theorem
If preferences satisfy the axioms, there is a function $U$ with $U(A)>U(B)\iff A\succ B$ and $U(A)=U(B)\iff A\sim B$, and the utility of a lottery is its expected utility, $U([p_1,S_1;\dots;p_n,S_n])=\sum_i p_iU(S_i)$.

*Proof sketch (finitely many outcomes).* Let $S_{\top}$ and $S_{\bot}$ be a best and a worst outcome (they exist by orderability and transitivity), and set $U(S_{\top})=1$, $U(S_{\bot})=0$. For any outcome $S$, continuity gives a $p_S$ with $S\sim[p_S,S_{\top};\,1-p_S,S_{\bot}]$, and monotonicity makes it unique; define $U(S)=p_S$. For a lottery $L=[p_1,S_1;\dots]$, substitute each $S_i$ by its equivalent standard lottery (substitutability) and reduce the compound lottery (decomposability): $L\sim[\sum_i p_ip_{S_i},S_{\top};\,1-\sum_i p_ip_{S_i},S_{\bot}]$. By monotonicity, lotteries over $S_{\top},S_{\bot}$ are ranked by the probability of $S_{\top}$, so $L$ is ranked by $\sum_i p_iU(S_i)$. $\square$

The theorem says an agent with consistent preferences behaves *as if* it maximises expected utility; it does not say the agent computes it.

### Uniqueness up to positive affine maps
If $U$ represents the preferences, so does $U'=aU+b$ with $a>0$, and only these: expected values commute with affine maps, so all comparisons of expected utility are unchanged. Utility is therefore an interval scale, not a ratio scale.

### Expected value vs expected utility
For money, maximising expected monetary value ([[Decision Making Under Risk]]) is MEU with a linear utility, i.e. risk neutrality. A concave utility makes the agent prefer the expected value of a lottery to the lottery itself ([[Risk Aversion]]); see [[Utility function]].

### Known violations
Human choices break the axioms systematically: the Allais paradox (certainty effect) violates substitutability, and the Ellsberg paradox shows aversion to unknown probabilities (ambiguity). These motivate descriptive theories such as prospect theory; MEU stays the normative standard for designing agents.

### Allais with numbers
<!-- ADDED: canonical, not in source notes -->
Payoffs in millions:

| | 10 % | 89 % | 1 % |
|---|---|---|---|
| $A$ | 1 | 1 | 1 |
| $B$ | 5 | 1 | 0 |
| $C$ | 1 | 0 | 1 |
| $D$ | 5 | 0 | 0 |

Many people prefer $A$ to $B$ and $D$ to $C$. $A$ and $B$ coincide in the 89 % column, and so do $C$ and $D$. By independence that column does not count, and without it $A$ is the same as $C$, and $B$ as $D$. So $A\succ B$ requires $C\succ D$. No $U$ can represent both choices: $A\succ B$ says $0.11\,U(1)>0.10\,U(5)+0.01\,U(0)$, and $D\succ C$ says the opposite.

## Examples
A bet pays 1,000 with probability 0.5 and 0 otherwise. With $U(x)=\sqrt x$: $U(L)=0.5\sqrt{1000}\approx15.8$, the utility of a sure $250$. This agent would accept any sure amount above 250 instead of the bet, whose expected value is 500; the gap of 250 is its risk premium.

## See also
[[Utility function]], [[Risk Aversion]], [[Decision Network]], [[Decision Making Under Risk]], [[Expected Value of Perfect Information]], [[Expected Value]], [[First-order stochastic dominance]], [[Prospect Theory]], [[Second-order stochastic dominance]], [[Optimal Portfolio Choice under Expected Utility]]
