---
title: "Artificial Intelligence"
domain: "Machine Learning & AI"
course: "Intelligent Agents"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "1. Inteligencia artificial, fundamentos y retos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S01 (Introducción a la IA); Russell & Norvig, AIMA 4e, ch. 1"
tags: [intelligent-agents, artificial-intelligence, foundations]
---
## Definition
**Artificial intelligence** (AI) is the field that builds systems whose behaviour we would call intelligent. Definitions differ on two axes: whether the target is *thinking* or *acting*, and whether success is measured against *humans* or against an ideal of *rationality*.

| | Like humans | Rationally |
|---|---|---|
| **Think** | cognitive modelling: programs that reason the way people do | laws of thought: formal logic, correct inference |
| **Act** | Turing test: behaviour indistinguishable from a person's | rational agents: act to achieve the best expected outcome |

This course, like most of modern AI, takes the fourth view: AI is the study and design of [[Rational Agent|rational agents]].

## Properties
### Why the rational-agent view won
- It is more general than "laws of thought": correct inference is only one way of acting well. Pulling a hand off a hot stove is rational and involves no deliberation.
- Unlike human behaviour, rationality has a mathematical definition (maximise an expected performance measure), so designs can be derived and proved correct.

Perfect rationality is usually too expensive to compute, so real systems aim for *limited* rationality: act as well as possible with the time and memory available. The search algorithms of this course are a first case of that trade-off.

### Turing test
A computer passes if a human interrogator, after exchanging written questions, cannot tell whether the answers come from a person or a machine. It needs language processing, knowledge representation, reasoning and learning. The *total* Turing test adds vision and robotics. It is an operational test of behaviour, so it does not settle whether the machine "really" thinks.

### Foundations: the question each discipline contributed
| Discipline | Question |
|---|---|
| Philosophy | Can formal rules yield valid conclusions? How does knowledge lead to action? |
| Mathematics | What can be computed? How do we reason with uncertain information? |
| Economics | How do we decide so as to maximise payoff, also when others oppose us or the payoff is far in the future? |
| Neuroscience | How does the brain process information? |
| Psychology | How do humans and animals think and act? |
| Computer engineering | How do we build an efficient computer? |
| Control theory and cybernetics | How can an artefact operate under its own control? |
| Linguistics | How does language relate to thought? |

In the vault these reappear as logic ([[First-Order Logic]]), probability ([[Bayesian Network]]), utility ([[Expected utility]]), control ([[Control System Fundamentals]]) and neural models ([[Neural Networks]]).

### History in brief
| Period | What happened |
|---|---|
| 1943-1955 | Gestation: McCulloch-Pitts neurons, Turing's 1950 paper |
| 1956 | The Dartmouth workshop names the field |
| 1952-1969 | Early enthusiasm: game players, theorem provers, microworlds |
| 1966-1973 | Reality check: combinatorial explosion, limits of the [[Perceptron]] |
| 1969-1986 | Knowledge-based systems, then a commercial boom ([[Expert System]]) |
| 1986 onwards | Neural networks return with [[Backpropagation]] |
| 1987 onwards | AI adopts probability, experiments and [[Machine Learning]] |
| 2001 onwards | Very large data sets |
| 2011 onwards | Deep learning <!-- ADDED: canonical, after the deck's timeline --> |

The recurring lesson of the "reality check" is that methods that work on toy problems can fail when the state space grows exponentially. That is the motivation for heuristics in the search part of the course.

### Artificial vs natural intelligence
The deck credits artificial intelligence with being permanent, easy to copy, cheap in the long run, consistent and documentable, and natural intelligence with being creative, using sensory experience directly and drawing on a broad context.

## Examples
The same task under the four views, for a chess program:
- *Thinking humanly*: reproduce the few lines a grandmaster considers, errors included.
- *Acting humanly*: play so that opponents believe they face a person.
- *Thinking rationally*: derive the winning move as a theorem from the rules.
- *Acting rationally*: choose the move with the best expected result given the clock.

## See also
[[Rational Agent]], [[Task Environment]], [[Machine Learning]], [[Search Problem]], [[Knowledge-Based Agent]], [[Neural Networks]]
