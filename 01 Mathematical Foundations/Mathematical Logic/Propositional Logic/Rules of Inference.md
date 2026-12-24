---
title: "Rules of Inference"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 2.1 - Inferencia Proposicional"
unit: "Propositional Logic"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Rosen, Discrete Mathematics and Its Applications, ch. 1; Russell & Norvig, AIMA 4e, ch. 7"
tags: [knowledge-based-systems, logic, propositional-logic, inference]
---
## Definition
A **rule of inference** is a pattern that lets you write a new sentence (the conclusion) once sentences of a given form (the premises) are already written. A **proof** (derivation) of $\alpha$ from $KB$ is a finite list of sentences ending in $\alpha$, each of which is in $KB$ or follows from earlier lines by a rule.

| Rule | Premises | Conclusion |
|---|---|---|
| Modus ponens | $p\to q$, $p$ | $q$ |
| Modus tollens | $p\to q$, $\neg q$ | $\neg p$ |
| Hypothetical syllogism | $p\to q$, $q\to r$ | $p\to r$ |
| Disjunctive syllogism | $p\lor q$, $\neg p$ | $q$ |
| Addition | $p$ | $p\lor q$ |
| Simplification (and-elimination) | $p\land q$ | $p$ |
| Conjunction (and-introduction) | $p$, $q$ | $p\land q$ |
| Constructive dilemma | $p\to r$, $q\to s$, $p\lor q$ | $r\lor s$ |
| Resolution | $p\lor q$, $\neg p\lor r$ | $q\lor r$ |

Any [[Logical Equivalence]] may also be used, in both directions and inside a larger formula. Rules may only be applied to whole lines.

## Properties
### Each rule is sound
A rule with premises $\varphi_1,\dots,\varphi_k$ and conclusion $\psi$ is sound when $\varphi_1,\dots,\varphi_k\models\psi$, that is, when $(\varphi_1\land\dots\land\varphi_k)\to\psi$ is a tautology ([[Logical Entailment]]).

*Resolution.* Let $m$ make $p\lor q$ and $\neg p\lor r$ true. If $p$ is true in $m$, the second premise forces $r$. If $p$ is false, the first forces $q$. Either way $q\lor r$ is true. $\square$

Modus ponens is the case with $q$ absent: $p$ and $\neg p\lor r$ give $r$. Disjunctive and hypothetical syllogism are also instances of resolution once $\to$ is rewritten with $\lor$.

### A proof with sound rules is sound
*Proof.* By induction on the line number, every line is true in every model of $KB$: a premise is true by assumption, and a derived line is true because its rule preserves truth. So the last line is entailed. $\square$

### Proof strategies
- **Conditional proof.** To prove $\alpha\to\beta$, assume $\alpha$, derive $\beta$, then discharge the assumption. Justified by the deduction theorem.
- **Reductio ad absurdum.** To prove $\alpha$, assume $\neg\alpha$ and derive a contradiction.
- **Proof by cases.** From $p\lor q$, derive $r$ from $p$ and derive $r$ from $q$.
- **Work backwards.** Ask which rule could have produced the goal, and make its premises the new goals. [[Backward Chaining]] automates this.

### Classic fallacies

| Fallacy | Invalid step | Countermodel |
|---|---|---|
| Affirming the consequent | $p\to q$, $q$, so $p$ | $p$ F, $q$ T |
| Denying the antecedent | $p\to q$, $\neg p$, so $\neg q$ | $p$ F, $q$ T |

## Examples
**The unicorn puzzle** (a standard textbook exercise). If the unicorn is mythical it is immortal; if it is not mythical it is a mortal mammal; if it is immortal or a mammal it is horned; if it is horned it is magical. Is it horned? Magical? Mythical?

Let $Y$ = mythical, $I$ = immortal, $A$ = mammal, $H$ = horned, $G$ = magical.

| Line | Sentence | Reason |
|---|---|---|
| 1 | $Y\to I$ | premise |
| 2 | $\neg Y\to(\neg I\land A)$ | premise |
| 3 | $(I\lor A)\to H$ | premise |
| 4 | $H\to G$ | premise |
| 5 | $Y\lor\neg Y$ | excluded middle |
| 6 | $I\lor(\neg I\land A)$ | constructive dilemma 1, 2, 5 |
| 7 | $(I\lor\neg I)\land(I\lor A)$ | distributive, 6 |
| 8 | $I\lor A$ | simplification, 7 |
| 9 | $H$ | modus ponens 3, 8 |
| 10 | $G$ | modus ponens 4, 9 |

So it is horned and magical. Whether it is mythical is **not** decided: the premises have models with $Y$ true and models with $Y$ false. No proof of $Y$ or of $\neg Y$ exists, and the way to show that is to exhibit the two models, not to search longer for a proof.

## See also
[[Propositional Logic]], [[Logical Entailment]], [[Logical Equivalence]], [[Truth Table]], [[Resolution Refutation]], [[Quantifiers]], [[Proof Methods]]
