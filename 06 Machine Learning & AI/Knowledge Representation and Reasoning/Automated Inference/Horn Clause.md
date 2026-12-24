---
title: "Horn Clause"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 4.1 - Razonamiento en Logica de Primer Orden y Prolog"
unit: "Automated Inference"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 7 and 9"
tags: [knowledge-based-systems, inference, logic-programming]
---
## Definition
A **Horn clause** is a clause with **at most one positive literal**.

| Type | Clause | As a rule | Reads as |
|---|---|---|---|
| Definite clause (rule) | $\neg p_1\lor\dots\lor\neg p_k\lor q$ | $p_1\land\dots\land p_k\to q$ | if all $p_i$ then $q$ |
| Fact | $q$ | $\top\to q$ | $q$ holds |
| Goal clause | $\neg p_1\lor\dots\lor\neg p_k$ | $p_1\land\dots\land p_k\to\bot$ | not all $p_i$ hold |

A **definite clause** has exactly one positive literal. The left side of a rule is its **body** and the right side its **head**. In [[First-Order Logic]] the variables of a clause are universally quantified.

## Properties
### Closed under resolution
The resolvent of two Horn clauses is a Horn clause.

*Proof.* Resolution removes one positive literal from one parent and one negative from the other. Together the parents have at most two positive literals, so the resolvent has at most one. $\square$

### Models are closed under intersection
Identify a model with the set of atoms it makes true. If $M_1$ and $M_2$ are models of a set of definite clauses, so is $M_1\cap M_2$.

*Proof.* Take $p_1\land\dots\land p_k\to q$ and suppose every $p_i\in M_1\cap M_2$. Each $M_j$ satisfies the clause, so $q\in M_1$ and $q\in M_2$. $\square$

### Least model
A set of definite clauses is always satisfiable (make every atom true), and the intersection of all its models is its **least model** $M^*$. For an atom $q$,
$$
KB\models q\iff q\in M^*,
$$
because $q$ is true in all models exactly when it is in their intersection. Entailment of atoms therefore reduces to computing one model, which is what [[Forward Chaining]] does. For propositional definite clauses this takes time linear in the size of $KB$, against the exponential worst case for general clauses.

### What cannot be expressed
$p\lor q$ (two positive literals) is not equivalent to any set of Horn clauses. Its models include $\{p\}$ and $\{q\}$, but their intersection $\varnothing$ is not a model, contradicting closure (which also holds for goal clauses, since shrinking a model only makes more negative literals true). So Horn knowledge bases cannot state "one or the other, unknown which", nor conclude a negative fact. [[Prolog]] approximates the latter with negation as failure.

## Examples
- "A missile is a weapon": $\mathit{Missile}(x)\to\mathit{Weapon}(x)$ is a definite clause.
- "Fever or cough suggests an infection": $(f\lor c)\to i\equiv(f\to i)\land(c\to i)$, two definite clauses.
- "If it is an infection, it is viral or bacterial": $i\to(v\lor b)$ is **not** Horn.
- $M^*$ of $\{a,\ a\to b,\ b\land c\to d\}$ is $\{a,b\}$. So $b$ is entailed and $c,d$ are not.

## See also
[[Conjunctive Normal Form]], [[Forward Chaining]], [[Backward Chaining]], [[Resolution Refutation]], [[Prolog]], [[Expert System]]
