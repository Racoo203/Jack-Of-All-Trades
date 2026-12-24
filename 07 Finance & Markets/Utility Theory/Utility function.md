---
title: Utility function
domain: Finance & Markets
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Russell & Norvig, AIMA 4e, ch. 16; MA2014 Actividad PBL 4 spec (utility_function)"
tags: [utility-theory, decision-theory, reasoning-uncertainty]
---

Non-satiation

## Definition
<!-- ADDED: canonical (AIMA 4e ch. 16; von Neumann-Morgenstern), from the MA2014 batch -->
A **utility function** $U$ assigns a real number to each outcome (state of the world) so that the agent prefers outcomes with higher utility: $U(A)>U(B)\iff A\succ B$. When preferences over lotteries satisfy the von Neumann-Morgenstern axioms, $U$ can be chosen so that the value of an uncertain prospect is its [[Expected utility]].

## Properties
### Ordinal and cardinal utility
For choices without uncertainty only the ranking matters, so any increasing transformation of $U$ represents the same preferences (ordinal utility). For choices under uncertainty the expected-utility representation is unique only up to positive affine maps $aU+b$, $a>0$ (cardinal, interval scale).

### Utility of money and attitude to risk
For wealth $x$, non-satiation means $U'(x)>0$. The curvature encodes the attitude to risk:
- concave ($U''<0$): [[Risk Aversion]]; a sure amount equal to a lottery's expected value is preferred to the lottery;
- linear: risk neutrality; expected utility ranks like expected money ([[Decision Making Under Risk]]);
- convex ($U''>0$): risk seeking.

By Jensen's inequality, a concave $U$ gives $E[U(X)]\le U(E[X])$. The **certainty equivalent** $CE$ solves $U(CE)=E[U(X)]$, and the **risk premium** is $E[X]-CE$. The local measures are [[Absolute Risk Aversion]] $-U''/U'$ and [[Relative Risk Aversion]] $-xU''/U'$.

### Eliciting a utility function
Fix a best outcome $S_\top$ with $U=1$ and a worst $S_\bot$ with $U=0$. For any outcome $S$, ask for the probability $p$ that makes the agent indifferent between $S$ for sure and the standard lottery $[p,S_\top;\,1-p,S_\bot]$; then $U(S)=p$. In a [[Decision Network]] the utility node is built this way, or directly as a formula of its parents (PBL 4's `utility_function`).

## Examples
$U(x)=\sqrt x$ for a lottery paying 1,000 or 0 with equal probability: $E[U]=15.8$, $CE=250$, risk premium $500-250=250$.

## See also
[[Expected utility]], [[Non-satiation]], [[Risk Aversion]], [[Absolute Risk Aversion]], [[Relative Risk Aversion]], [[Decision Network]], [[Expected Value]], [[Convex Function]], [[Prospect Theory]], [[Optimal Portfolio Choice under Expected Utility]]
