---
title: "Expected Value of Perfect Information"
domain: "Optimization & Control"
course: "Decision Analysis"
course_code: "MA2004B"
course_name: "Stochastic Optimization"
level: BSc
status: drafted
confidence: 0
source: mixed
tags: [decision-analysis, stochastic-optimization]
---
## Definition
Under [[Decision Making Under Risk]], the **expected value of perfect information** (EVPI; called **VEIP** in the course's Spanish notation) measures how much a decision-maker should be willing to pay to know, in advance, exactly which state of nature will occur.

It is computed in two steps. First, the **expected value with perfect information** (ECPI / VECIP) assumes the decision-maker learns $s_j$ *before* choosing, so a (possibly different) best alternative can be chosen for each state:
$$
ECPI = \sum_{j=1}^n \left(\max_{a_i} v(a_i, s_j)\right) P(s_j).
$$
Then
$$
EVPI = ECPI - E(a^\star), \qquad E(a^\star) = \max_{a_i} E(a_i)
$$
is the gap between the (unattainable) clairvoyant expectation and the best achievable EMV without foreknowledge — see [[Decision Making Under Risk]] for $E(a_i)$.

## Properties
### $EVPI = EOL$ at the optimal alternative
The [[Expected Opportunity Loss]] of the EMV-optimal alternative equals EVPI exactly — both measure the same gap, from opposite directions (one from the clairvoyant benchmark down, the other from the regret table up). This is a useful accuracy check when computing both.

### Worked example: dress shop
María Rojas is choosing between a small store, medium store, or no store, against a market that is good/regular/bad with $P = (0.2, 0.5, 0.3)$ and profit table

| | Bueno | Regular | Malo |
|---|---|---|---|
| Pequeña | 75,000 | 25,000 | -40,000 |
| Mediana | 100,000 | 35,000 | -60,000 |
| Ninguna | 0 | 0 | 0 |

$E(A_1) = 15{,}500$, $E(A_2) = 19{,}500$, $E(A_3) = 0$, so $a^\star = A_2$ (medium store). The clairvoyant benchmark takes the column maxima: $ECPI = (100{,}000)(0.2)+(35{,}000)(0.5)+(0)(0.3) = 37{,}500$. Hence
$$
EVPI = 37{,}500 - 19{,}500 = 18{,}000.
$$
Raúl should not pay more than \$18,000 for a perfect market forecast.

### Worked example: the farmer's problem
In the two-stage stochastic program of [[Two-Stage Stochastic Programming]], the wait-and-see profit (average of the three scenario-optimal profits, \$115,406/year) minus the stochastic-program's expected profit (\$108,390/year) gives $EVPI = \$7{,}016$/year — the value of knowing the year's yield conditions before planting.

### General form: value of information of one observation
<!-- ADDED: canonical (AIMA 4e ch. 16), from the MA2014 batch -->
Let $\alpha$ be the best action given current evidence $e$, with $EU(\alpha\mid e)=\max_a\sum_s P(s\mid a,e)U(s)$. If the agent could first observe a variable $E_j$, whose value is not yet known, it would then pick the best action $\alpha_{e_{jk}}$ for each value $e_{jk}$. The value of perfect information about $E_j$ is
$$
VPI_e(E_j)=\Big(\sum_{k}P(E_j=e_{jk}\mid e)\;EU(\alpha_{e_{jk}}\mid e,E_j=e_{jk})\Big)-EU(\alpha\mid e).
$$
The course formula $EVPI=ECPI-E(a^\star)$ is the special case where $E_j$ is the state of nature itself and utility is money. In a [[Decision Network]], $E_j$ can be any chance node, such as a test or a forecast that is only correlated with the state.

### Properties of VPI
- **Non-negative:** $VPI_e(E_j)\ge0$. *Proof.* $\sum_k P(e_{jk}\mid e)\,EU(\alpha_{e_{jk}}\mid e,e_{jk})\ge\sum_k P(e_{jk}\mid e)\,EU(\alpha\mid e,e_{jk})=EU(\alpha\mid e)$; the inequality holds term by term because $\alpha_{e_{jk}}$ is optimal given $e_{jk}$, and the equality is the [[Law of Total Probability]]. This holds in expectation; a particular observation can still lead to a worse outcome.
- **Zero when it cannot change the decision:** if the same action is optimal for every value of $E_j$, then $VPI=0$.
- **Not additive:** $VPI_e(E_j,E_k)\ne VPI_e(E_j)+VPI_e(E_k)$ in general. Two tests that reveal the same thing are each valuable alone but redundant together.
- **Order-independent:** $VPI_e(E_j,E_k)=VPI_e(E_j)+VPI_{e,e_j}(E_k)=VPI_e(E_k)+VPI_{e,e_k}(E_j)$.

A **myopic** information-gathering agent repeatedly observes the variable with the largest $VPI_e(E_j)-\text{Cost}(E_j)$ while it is positive, then acts. It is greedy, so it can miss pairs of observations that are only useful together.

### Worked example: imperfect forecast
In the umbrella decision of [[Decision Network]] ($P(\text{rain})=0.3$; forecast correct with probability 0.7 given rain and 0.8 given dry), the best action without the forecast is to leave the umbrella, with $EU=70$. With the forecast: "rainy" ($P=0.35$) leads to taking it, $EU=50$; "sunny" ($P=0.65$) to leaving it, $EU\approx86.15$. So $VPI(\text{Forecast})=0.35(50)+0.65(86.15)-70=3.5$. Perfect knowledge of the weather would be worth $0.3(70)+0.7(100)-70=21$, an upper bound for any forecast.

## See also
[[Decision Making Under Risk]], [[Expected Opportunity Loss]], [[Two-Stage Stochastic Programming]], [[Value of the Stochastic Solution]], [[Exploration vs Exploitation]], [[Decision Network]], [[Expected utility]]
