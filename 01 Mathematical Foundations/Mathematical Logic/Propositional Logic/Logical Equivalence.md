---
title: "Logical Equivalence"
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
tags: [knowledge-based-systems, logic, propositional-logic]
---
## Definition
Formulas $\varphi$ and $\psi$ are **logically equivalent**, written $\varphi\equiv\psi$, if they have the same truth value under every valuation, that is, the same column in a [[Truth Table]].

$\equiv$ is a statement *about* formulas, while $\leftrightarrow$ is a connective *inside* them. The two are linked by the first property.

## Properties
### Equivalence as a tautology and as mutual entailment
$$
\varphi\equiv\psi\iff\ \models\varphi\leftrightarrow\psi\iff \varphi\models\psi\ \text{and}\ \psi\models\varphi.
$$
*Proof.* $\varphi\leftrightarrow\psi$ is true under $v$ exactly when $v(\varphi)=v(\psi)$. So it is true under every $v$ exactly when the formulas always agree. They always agree exactly when no $v$ makes $\varphi$ true and $\psi$ false ($\varphi\models\psi$) and no $v$ does the reverse ($\psi\models\varphi$). $\square$

### Standard laws

| Law | Equivalence |
|---|---|
| Double negation | $\neg\neg p\equiv p$ |
| Commutative | $p\land q\equiv q\land p$ and $p\lor q\equiv q\lor p$ |
| Associative | $(p\land q)\land r\equiv p\land(q\land r)$, same for $\lor$ |
| Distributive | $p\land(q\lor r)\equiv(p\land q)\lor(p\land r)$ |
| Distributive | $p\lor(q\land r)\equiv(p\lor q)\land(p\lor r)$ |
| De Morgan | $\neg(p\land q)\equiv\neg p\lor\neg q$ and $\neg(p\lor q)\equiv\neg p\land\neg q$ |
| Absorption | $p\lor(p\land q)\equiv p$ and $p\land(p\lor q)\equiv p$ |
| Idempotent | $p\land p\equiv p$ and $p\lor p\equiv p$ |
| Identity | $p\land\top\equiv p$ and $p\lor\bot\equiv p$ |
| Domination | $p\lor\top\equiv\top$ and $p\land\bot\equiv\bot$ |
| Negation | $p\lor\neg p\equiv\top$ and $p\land\neg p\equiv\bot$ |
| Implication | $p\to q\equiv\neg p\lor q$ |
| Contraposition | $p\to q\equiv\neg q\to\neg p$ |
| Biconditional | $p\leftrightarrow q\equiv(p\to q)\land(q\to p)$ |
| Exportation | $p\to(q\to r)\equiv(p\land q)\to r$ |

*De Morgan, checked directly.* $\neg(p\land q)$ is true iff $p$ and $q$ are not both true, iff at least one is false, iff $\neg p\lor\neg q$ is true. The other form follows by replacing $p,q$ with $\neg p,\neg q$ and negating both sides.

### Contrapositive, converse and inverse
For $p\to q$: the **contrapositive** $\neg q\to\neg p$ is equivalent, since $\neg q\to\neg p\equiv\neg\neg q\lor\neg p\equiv\neg p\lor q$. The **converse** $q\to p$ is not equivalent ($p$ false, $q$ true separates them). The **inverse** $\neg p\to\neg q$ is the contrapositive of the converse, so it is equivalent to the converse, not to the original.

### Negating a conditional
$\neg(p\to q)\equiv\neg(\neg p\lor q)\equiv p\land\neg q$. The negation of a conditional is a conjunction, not another conditional.

### Replacement
If $\psi\equiv\psi'$ and $\varphi'$ is $\varphi$ with an occurrence of $\psi$ replaced by $\psi'$, then $\varphi\equiv\varphi'$.

*Proof.* The value of $\varphi$ under $v$ depends on $\psi$ only through $v(\psi)$, by induction on the structure above that occurrence, and $v(\psi)=v(\psi')$. $\square$

This is what justifies simplifying a formula piece by piece, and it is the engine behind [[Conjunctive Normal Form]].

## Examples
**Show $(p\lor q)\to r\equiv(p\to r)\land(q\to r)$ by laws.**
$$
\begin{aligned}
(p\lor q)\to r&\equiv\neg(p\lor q)\lor r &&\text{implication}\\
&\equiv(\neg p\land\neg q)\lor r &&\text{De Morgan}\\
&\equiv(\neg p\lor r)\land(\neg q\lor r) &&\text{distributive}\\
&\equiv(p\to r)\land(q\to r) &&\text{implication, twice.}
\end{aligned}
$$
In words, "either cause is enough for $r$" splits into two separate rules. Rule bases use this split to turn an OR in a condition into two rules.

## See also
[[Propositional Logic]], [[Truth Table]], [[Logical Entailment]], [[Conjunctive Normal Form]], [[Rules of Inference]], [[Quantifiers]], [[Boolean Algebra]], [[Set Operations]]
