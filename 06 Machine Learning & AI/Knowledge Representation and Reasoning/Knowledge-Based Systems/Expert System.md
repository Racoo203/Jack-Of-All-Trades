---
title: "Expert System"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Evidencia 1 - Proyecto Integrador, KBA en Prolog"
unit: "Knowledge-Based Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2033 problem statement and Evidencia 1 (project brief); Shortliffe & Buchanan (1975), certainty factors in MYCIN"
tags: [knowledge-based-systems, expert-systems, rule-based-systems]
---
## Definition
An **expert system** is a [[Knowledge-Based Agent]] that reproduces the decisions of a human expert in a narrow domain, usually from IF-THEN rules obtained from experts.

| Component | Role |
|---|---|
| Knowledge base | general rules and facts of the domain |
| Working memory | facts of the current case |
| Inference engine | applies rules: [[Forward Chaining]], [[Backward Chaining]] or both |
| User interface | asks questions, shows recommendations |
| Explanation facility | says *why* a question is asked and *how* a conclusion was reached |
| Knowledge acquisition | tools for adding and correcting rules |

Keeping the knowledge base separate from the engine is the defining design choice. An engine with an empty knowledge base is an **expert system shell**, reusable in other domains.

## Properties
### The recognise-act cycle
In a forward-chaining system the engine repeats:
1. **Match** the rules whose conditions hold in working memory (the *conflict set*).
2. **Resolve conflicts:** choose one, for example by priority, by specificity (more conditions first) or by recency of the facts.
3. **Act:** execute its conclusion, which updates working memory.

### Explanation comes from the proof
The chain of rules used is a proof of the conclusion. Showing it answers "how?", and showing the rule currently being tested answers "why do you ask?". A trained classifier offers no such trace by default, which is a main reason to prefer rules when decisions must be justified.

### Certainty factors
Medical rules are rarely certain. MYCIN attached to each rule and fact a **certainty factor** $CF\in[-1,1]$, from definitely false to definitely true.
- **Conjunction of conditions:** $CF(A\land B)=\min(CF(A),CF(B))$. **Disjunction:** the maximum.
- **Applying a rule** IF $E$ THEN $H$ with factor $c$: $CF(H)=c\cdot\max(0,CF(E))$.
- **Combining two rules** that give $a$ and $b$ for the same conclusion:
$$
a\oplus b=\begin{cases}a+b(1-a)&a,b\ge0\\[2pt] a+b(1+a)&a,b\le0\\[2pt] \dfrac{a+b}{1-\min(\lvert a\rvert,\lvert b\rvert)}&\text{opposite signs.}\end{cases}
$$

For $a,b\ge0$ we have $1-(a\oplus b)=(1-a)(1-b)$. So the operation is commutative and associative, evidence accumulates, and it never exceeds 1.

Certainty factors are **not probabilities**. The same identity shows the hidden assumption: rules for the same conclusion are combined as if they were independent, so two rules based on related symptoms count the same evidence twice. A [[Bayesian Network]] models those dependences explicitly, and [[Bayes' theorem]] also uses how common the illness is, which certainty factors ignore.

### Limits
- **Knowledge acquisition bottleneck:** experts find it hard to state their own rules, and extracting them is slow.
- **Brittleness:** outside its narrow domain the system does not know that it does not know.
- **Maintenance:** in large rule bases, new rules interact with old ones in unexpected ways.
- **No learning:** performance improves only when someone edits the rules. [[Supervised Learning]] trades explicit rules for data. A [[Decision Tree]] is a middle ground: learned, but readable as rules.

## Examples
### The course problem: a medical orientation chat
A company's two doctors answer employees' health questions by chat, and demand is growing. The proposal is an expert system that asks the same screening questions and gives basic recommendations.

- **Knowledge base:** illnesses, symptoms, symptom categories, over-the-counter recommendations.
- **Working memory:** the employee's yes/no answers.
- **Engine:** backward chaining from each possible illness, so that only relevant questions are asked. The [[Prolog]] note has a working version.

Design questions the brief asks you to discuss: where the medical knowledge comes from and who validates it, and who is responsible when a recommendation harms someone. A cautious design gives orientation rather than a diagnosis, sends warning signs and undecided cases to a doctor, and records the reasoning behind each answer.

### Combining certainty factors
Two rules support illness $H$ (numbers invented for the example):
- IF fever AND cough THEN $H$, with $c=0.8$. The user is sure of the cough ($1.0$) and fairly sure of the fever ($0.9$). Condition: $\min(0.9,1.0)=0.9$. Contribution: $0.8\times0.9=0.72$.
- IF recent contact with a case THEN $H$, with $c=0.5$, and contact is certain. Contribution: $0.5$.

Combined: $0.72+0.5(1-0.72)=0.86$. A third rule against $H$ with $-0.4$ then gives $\dfrac{0.86-0.4}{1-0.4}\approx0.77$.

## See also
[[Knowledge-Based Agent]], [[Prolog]], [[Forward Chaining]], [[Backward Chaining]], [[Horn Clause]], [[Bayesian Network]], [[Decision Tree]], [[Data Ethics and Privacy]]
