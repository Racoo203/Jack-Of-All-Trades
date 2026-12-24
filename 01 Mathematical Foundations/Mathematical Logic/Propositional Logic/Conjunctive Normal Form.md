---
title: "Conjunctive Normal Form"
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
source_ref: "Russell & Norvig, AIMA 4e, ch. 7"
tags: [knowledge-based-systems, logic, propositional-logic, normal-forms]
---
## Definition
A **clause** is a disjunction of literals, such as $p\lor\neg q\lor r$. A formula is in **conjunctive normal form (CNF)** if it is a conjunction of clauses:
$$
\bigwedge_{i=1}^{m}\ \bigvee_{j=1}^{k_i}\ell_{ij},\qquad \ell_{ij}\ \text{literals}.
$$
**Disjunctive normal form (DNF)** is the dual: a disjunction of conjunctions of literals. The **empty clause** $\square$ has no literals and is false in every model, since a disjunction is true only if some member is.

**Conversion to CNF.**
1. Eliminate $\leftrightarrow$: $\alpha\leftrightarrow\beta\equiv(\alpha\to\beta)\land(\beta\to\alpha)$.
2. Eliminate $\to$: $\alpha\to\beta\equiv\neg\alpha\lor\beta$.
3. Push $\neg$ inwards with De Morgan and double negation until it touches only atoms.
4. Distribute $\lor$ over $\land$: $\alpha\lor(\beta\land\gamma)\equiv(\alpha\lor\beta)\land(\alpha\lor\gamma)$.
5. Simplify: drop repeated literals and any clause containing both $p$ and $\neg p$.

Every step is a [[Logical Equivalence]], so the result is equivalent to the input. For first-order sentences, quantifiers must be removed too: see [[Skolemization]].

## Properties
### Every formula has a CNF and a DNF
*Proof.* Take the [[Truth Table]] of $\varphi$. **DNF:** for each true row write the conjunction of literals that holds in exactly that row (use $p$ if $p$ is T there, $\neg p$ if F), and join them with $\lor$. The result is true exactly in the true rows. If there are none, use $\bot$. **CNF:** apply this to $\neg\varphi$, negate, and use De Morgan. Each false row of $\varphi$ becomes one clause that excludes it. $\square$

As a corollary $\{\neg,\land,\lor\}$ is **functionally complete**: it expresses all $2^{2^n}$ truth functions. By De Morgan, $\{\neg,\lor\}$ and $\{\neg,\land\}$ also suffice.

### Which questions each form makes easy
- CNF is a **tautology** iff every clause contains some $p$ and $\neg p$: quick to check.
- DNF is **satisfiable** iff some conjunction has no complementary pair: quick to check.
- Satisfiability of CNF is the hard direction (SAT, and already 3-SAT, is NP-complete).

A knowledge base is naturally a CNF: it is a conjunction of facts and rules, and each rule $(p_1\land\dots\land p_k)\to q$ is one clause $\neg p_1\lor\dots\lor\neg p_k\lor q$. Clauses of this shape are [[Horn Clause|Horn clauses]].

### Distribution can blow up exponentially
$(a_1\land b_1)\lor(a_2\land b_2)\lor\dots\lor(a_n\land b_n)$ has $2n$ literals, but distributing gives $2^n$ clauses, one for each way of picking $a_i$ or $b_i$ from every term.

The **Tseitin transformation** avoids this by naming each subformula with a new atom, for example $x_i\leftrightarrow(a_i\land b_i)$. The output grows linearly. It is not equivalent to the input, since it mentions new atoms, but it is **equisatisfiable**, which is enough for refutation.

## Examples
**Convert $B\leftrightarrow(P\lor Q)$** ("there is a breeze exactly when a neighbouring square has a pit").
$$
\begin{aligned}
&\big(B\to(P\lor Q)\big)\land\big((P\lor Q)\to B\big)\\
\equiv\ &(\neg B\lor P\lor Q)\land(\neg(P\lor Q)\lor B)\\
\equiv\ &(\neg B\lor P\lor Q)\land\big((\neg P\land\neg Q)\lor B\big)\\
\equiv\ &(\neg B\lor P\lor Q)\land(\neg P\lor B)\land(\neg Q\lor B).
\end{aligned}
$$
**Convert $(p\to q)\to r$.** $\neg(\neg p\lor q)\lor r\equiv(p\land\neg q)\lor r\equiv(p\lor r)\land(\neg q\lor r)$.

## See also
[[Propositional Logic]], [[Logical Equivalence]], [[Resolution Refutation]], [[Horn Clause]], [[Skolemization]], [[Truth Table]], [[Boolean Algebra]]
