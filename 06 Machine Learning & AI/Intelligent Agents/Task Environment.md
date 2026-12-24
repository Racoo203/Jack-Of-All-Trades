---
title: "Task Environment"
domain: "Machine Learning & AI"
course: "Intelligent Agents"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "2. Teoría de agentes inteligentes"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S02; Ejercicio 2, Actividad 1 and project stage 1 (rover characterisation); Russell & Norvig, AIMA 4e, §2.3"
tags: [intelligent-agents, agents, peas]
---
## Definition
A **task environment** is the "problem" to which a [[Rational Agent]] is the "solution". It is specified by its **PEAS** description:
- **P**erformance measure: the criterion of success;
- **E**nvironment: what the agent operates in;
- **A**ctuators: how it acts;
- **S**ensors: how it perceives.

Writing the PEAS description is the first step of any agent design, and it determines which algorithms apply.

## Properties
### The seven dimensions
| Dimension | Question to ask |
|---|---|
| Fully / partially observable | Do the sensors give all the information relevant to the choice of action? |
| Single-agent / multi-agent | Does another entity's performance depend on mine (or mine on its)? Competitive or cooperative? |
| Deterministic / nondeterministic | Is the next state completely fixed by the current state and my action? |
| Episodic / sequential | Is each percept-action episode independent of the earlier ones? |
| Static / dynamic / semi-dynamic | Does the world change while I deliberate? Semi-dynamic: the world does not, but my score does. |
| Discrete / continuous | Are states, time, percepts and actions finite or discrete? |
| Known / unknown | Do I (or my designer) know the rules of the environment? |

A few distinctions are easy to blur:
- **Stochastic** means the uncertainty comes with probabilities; **nondeterministic** in the strict sense only lists the possible outcomes. The first leads to a [[Markov Decision Process]], the second to [[AND-OR Search]].
- **Strategic**: deterministic except for the actions of other agents, as in chess.
- **Known vs observable** are independent. Solitaire has known rules but hidden cards; a new video game may show the whole screen while its rules are unknown.

### Which method each combination allows
<!-- ADDED: canonical, not in course sources -->
| Environment | Method |
|---|---|
| fully observable, deterministic, static, discrete, known | classical search ([[Search Problem]]); the plan can be executed with eyes closed |
| nondeterministic | conditional plans: [[AND-OR Search]] |
| partially observable | [[Belief-State Search]], [[Hidden Markov Model]] filtering, [[Partially Observable Markov Decision Process]] |
| unknown | [[Online Search]], reinforcement learning ([[Q-learning]]) |
| stochastic, sequential, fully observable | [[Markov Decision Process]] |

The hardest case (partially observable, multi-agent, nondeterministic, sequential, dynamic, continuous, unknown) is the real world; driving a taxi has all of these except that its rules are mostly known.

### Classified examples
| Environment | Observable | Deterministic | Episodic | Static | Discrete | Agents |
|---|---|---|---|---|---|---|
| Crossword | fully | deterministic | sequential | static | discrete | single |
| Chess with a clock | fully | strategic | sequential | semi | discrete | multi |
| Backgammon | fully | stochastic | sequential | static | discrete | multi |
| Taxi driving | partially | stochastic | sequential | dynamic | continuous | multi |
| Medical diagnosis | partially | stochastic | sequential | dynamic | continuous | single |
| Image analysis | fully | deterministic | episodic | semi | continuous | single |
| Part-picking robot | partially | stochastic | episodic | dynamic | continuous | single |

> [!warning] Slide inconsistency
> The deck's table lists poker as *strategic*, but the same deck says games of chance are not strategic. The cards are dealt at random, so poker is **stochastic** (and partially observable).

The answers depend on how the task is framed. A chess *tournament* is episodic across games but sequential within one.

## Examples
**Mars rover** (the course project).
- **P**: samples and evidence collected, distance covered, energy used, staying undamaged.
- **E**: craters, rocks, sand, slopes, dust storms, temperature changes.
- **A**: wheels and motors, robotic arm, drill, antenna.
- **S**: navigation cameras, depth sensors, inclinometer, temperature and gas sensors, wheel odometry.

| Dimension | Value | Reason |
|---|---|---|
| Observable | partially | sensors reach only the surroundings; orbital maps miss detail |
| Agents | single | nothing else on site optimises against it |
| Deterministic | stochastic | wheels slip, terrain gives way |
| Episodic | sequential | each move limits the later ones |
| Static | dynamic | weather and light change while it plans |
| Discrete | continuous | position, time and readings are real-valued |
| Known | partly unknown | physics is known, the local terrain is not |

The route-planning stage of the project replaced this with a grid height map: fully observable, deterministic, static, discrete and known. That simplification is what made [[A-Star Search|A*]] applicable.

## See also
[[Rational Agent]], [[Agent Program Types]], [[Search Problem]], [[AND-OR Search]], [[Belief-State Search]], [[Online Search]], [[Markov Decision Process]]
