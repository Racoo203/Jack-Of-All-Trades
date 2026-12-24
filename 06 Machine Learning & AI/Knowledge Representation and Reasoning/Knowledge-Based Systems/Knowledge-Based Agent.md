---
title: "Knowledge-Based Agent"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Evidencia 1 - Proyecto Integrador, KBA en Prolog"
unit: "Knowledge-Based Systems"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 7-8"
tags: [knowledge-based-systems, knowledge-representation, agents]
---
## Definition
A **knowledge-based agent (KBA)** chooses its actions by reasoning over an explicit store of what it knows. It has two separate parts:
- the **knowledge base (KB)**: a set of sentences in a formal language such as [[Propositional Logic]] or [[First-Order Logic]];
- the **inference engine**: a domain-independent procedure that derives consequences of the KB.

It interacts with the KB through two operations: **TELL** adds a sentence, and **ASK** queries whether a sentence follows. Answers to ASK must respect [[Logical Entailment]]: they follow from what the KB was told.

```
KB-Agent(percept):
    TELL(KB, sentence describing percept at time t)
    action = ASK(KB, "which action should I take at time t?")
    TELL(KB, sentence saying action was taken at time t)
    t = t + 1
    return action
```

The initial content of the KB is its **background knowledge**.

## Properties
### Declarative versus procedural
In the **declarative** approach the designer states facts and rules one at a time, and behaviour emerges from inference. In the **procedural** approach the behaviour is coded directly. The declarative approach makes it easier to add or correct knowledge and to explain a conclusion. The procedural one is usually faster. Practical systems combine them, often by compiling frequent inferences into direct code.

### Two levels of description
- **Knowledge level:** what the agent knows and what its goals are. This is enough to predict what it will do.
- **Implementation level:** how the sentences are stored and how inference runs. It can be changed without changing the knowledge level.

### Correctness depends on the premises
If the inference engine is sound and every sentence in the KB is true in the real world, then every derived sentence is also true in the real world.

*Proof.* The real world is then one of the models of the KB. A sound engine derives only sentences true in all models of the KB, so in particular in this one. $\square$

The converse is the practical warning: with one false rule, the guarantee is gone, and an inconsistent KB entails everything. The link between sentences and reality (**grounding**) comes from sensors and from whoever wrote the rules, not from logic.

### Knowledge engineering
Building the KB is a process:
1. Identify the questions the system must answer.
2. Gather the relevant knowledge, usually from experts.
3. Choose the vocabulary: predicates, functions and constants.
4. Write the general axioms of the domain.
5. Describe the specific problem instance.
6. Pose queries and check the answers.
7. Debug: a missing answer points to a missing or weak axiom, and a wrong answer to a false one.

## Examples
**A cave with pits.** Squares next to a pit are breezy. Let $P_{ij}$ = "pit in square $(i,j)$" and $B_{ij}$ = "breeze in $(i,j)$". The KB contains
$$
B_{11}\leftrightarrow(P_{12}\lor P_{21}),\qquad \neg P_{11}.
$$
The agent stands in $(1,1)$ and feels no breeze: TELL$(\neg B_{11})$. In [[Conjunctive Normal Form]] the rule includes the clauses $\neg P_{12}\lor B_{11}$ and $\neg P_{21}\lor B_{11}$. Resolving each with $\neg B_{11}$ gives $\neg P_{12}$ and $\neg P_{21}$. So ASK$(\neg P_{12})$ answers yes and both neighbours are safe to enter, although the agent has never seen them.

If it had felt a breeze, $P_{12}\lor P_{21}$ would follow but neither $P_{12}$ nor $P_{21}$ would. Logic can only say "one of these". Choosing the *less likely* pit needs probability, as in a [[Bayesian Network]].

## See also
[[Expert System]], [[Logical Entailment]], [[Rational Agent]], [[Agent-environment Interface]], [[Prolog]], [[Forward Chaining]], [[Backward Chaining]]
