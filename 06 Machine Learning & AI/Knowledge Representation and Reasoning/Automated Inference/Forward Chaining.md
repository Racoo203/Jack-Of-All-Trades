---
title: "Forward Chaining"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 4.1 - Razonamiento en Logica de Primer Orden y Prolog"
unit: "Automated Inference"
level: BSc
status: seeding
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 7 and 9"
tags: [knowledge-based-systems, inference, rule-based-systems]
---
<!-- UNVERIFIED: check against your class notes. The activities show resolution and Prolog (backward chaining), but nothing downloaded shows that forward chaining was taught in TC2033. -->
## Definition
**Forward chaining** is data-driven inference on definite clauses ([[Horn Clause]]). It starts from the known facts, fires every rule whose premises are all known, adds the conclusions as new facts, and repeats until the query appears or nothing new can be added.

**Propositional algorithm.** For each rule keep `count`, the number of premises not yet known to be true.
1. Put all facts in a queue (`agenda`).
2. Pop an atom $p$. If $p$ is the query, return true.
3. If $p$ has not been processed, mark it. For each rule with $p$ in its body, decrease its `count`. If it reaches 0, push the head of the rule.
4. When the agenda is empty, return false.

**First-order version.** On each pass, find every substitution $\theta$ that makes the body of a rule match known facts ([[Unification]]), and add the head under $\theta$ unless it is already known.

## Properties
### Soundness
Each step is an application of (generalised) modus ponens, so everything added is entailed. $\square$

### Completeness for definite clauses
Every entailed atom is eventually derived.

*Proof.* Let $M$ be the set of derived atoms when nothing more can be added. View $M$ as a model: atoms in $M$ true, the rest false. $M$ satisfies every fact, and every rule: if some rule $p_1\land\dots\land p_k\to q$ were false in $M$, all $p_i$ would be in $M$ and $q$ would not, so the rule could still fire, a contradiction. So $M$ is a model of $KB$. If $KB\models q$, then $q$ is true in $M$, that is, it was derived. $\square$

With soundness, $M$ is exactly the least model of $KB$.

### Complexity and termination
- **Propositional:** each atom is processed once and each premise occurrence decrements one counter once, so the time is linear in the size of $KB$.
- **First-order without function symbols (Datalog):** there are finitely many ground facts, so it terminates, in time polynomial in the number of constants for a fixed set of rules.
- **With function symbols:** it may run forever, for example with $N(0)$ and $N(x)\to N(s(x))$.

### Making it efficient
Most of the work is matching rule bodies to facts. A new conclusion on pass $t$ must use at least one fact that was new on pass $t-1$, so only rules touched by new facts need rechecking. The **Rete** network stores partial matches between passes. This is the core of production systems used in [[Expert System|expert systems]].

### Compared with backward chaining

| | Forward | [[Backward Chaining]] |
|---|---|---|
| Driven by | facts | the goal |
| Good for | monitoring, reacting to new data, deriving everything | one specific question |
| Weakness | derives facts irrelevant to the question | may repeat work or loop |

## Examples
Colonel West (clauses in [[Resolution Refutation]]). Facts: $\mathit{Owns}(\mathit{Nono},M_1)$, $\mathit{Missile}(M_1)$, $\mathit{American}(\mathit{West})$, $\mathit{Enemy}(\mathit{Nono},\mathit{America})$.

- **Pass 1** adds $\mathit{Sells}(\mathit{West},M_1,\mathit{Nono})$, $\mathit{Weapon}(M_1)$ and $\mathit{Hostile}(\mathit{Nono})$.
- **Pass 2** matches the crime rule with $\{x/\mathit{West},y/M_1,z/\mathit{Nono}\}$ and adds $\mathit{Criminal}(\mathit{West})$.
- **Pass 3** adds nothing. The fixed point is reached.

## See also
[[Backward Chaining]], [[Horn Clause]], [[Unification]], [[Rules of Inference]], [[Expert System]], [[Knowledge-Based Agent]]
