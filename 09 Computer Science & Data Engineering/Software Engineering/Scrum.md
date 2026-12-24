---
title: "Scrum"
domain: "Computer Science & Data Engineering"
course: "Software Engineering"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, Intro a Scrum"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 03, Introducción a Scrum, and the Scrum Methodology assignment; Schwaber & Sutherland, The Scrum Guide (2020)"
tags: [software-engineering, project-management, agile]
---
## Definition
**Scrum** is a lightweight framework for developing a product in short cycles of fixed length, called **Sprints**. Each one ends with something usable that can be inspected, so the plan adapts to what was learned.

It suits work where the requirements are not fully known at the start. Its basis is **empiricism**: transparency, inspection and adaptation. It is one of the **agile** methods.

## Properties
### Three accountabilities
| Role | Responsible for |
|---|---|
| **Product Owner** | the value of the product: what to build and in which order |
| **Scrum Master** | that Scrum is understood and works; removes impediments |
| **Developers** | building the increment and planning their own work |

The Scrum Master is not the boss of the team, and the Product Owner is one person, not a committee. The guide recommends 10 people or fewer.

### Three artefacts
| Artefact | Content | Commitment |
|---|---|---|
| **Product Backlog** | ordered list of everything the product may need | Product Goal |
| **Sprint Backlog** | items chosen for this Sprint and the plan | Sprint Goal |
| **Increment** | the usable result | Definition of Done |

The **Definition of Done** is a shared list of conditions, such as "reviewed, tested and documented". Without it, "finished" means something different to each person.

### Five events
The Sprint contains the others. Maximum times are for a one-month Sprint, and shorter Sprints usually take less.

| Event | Question | Maximum |
|---|---|---|
| **Sprint** | | one month |
| **Sprint Planning** | why, what and how? | 8 h |
| **Daily Scrum** | are we on track for the goal? | 15 min |
| **Sprint Review** | what did we achieve, and what next? (with stakeholders) | 4 h |
| **Sprint Retrospective** | how can we work better? (team only) | 3 h |

The length of a Sprint does not change once it starts. The scope can be renegotiated with the Product Owner, but the goal stays.

### Scrum and waterfall
| | Waterfall | Scrum |
|---|---|---|
| Plan | complete at the start | revised every Sprint |
| Delivery | at the end | every Sprint |
| Late change | expensive | expected |
| Fits | fixed, well-known requirements | uncertain requirements |

### Common failures
- The Daily becomes a status report to the boss.
- Work that is not done is presented as done.
- There is no real Product Owner, so everything is a priority.
- The retrospective produces no change.

### In data projects
Exploration is hard to estimate, because a query or model may lead nowhere. Useful adaptations are items written as **questions to answer**, research tasks with a time limit, and an increment that can be a validated table or a chart. <!-- ADDED: canonical, not in source notes -->

## Examples
**The course project.** A team of five analyses the employees database in weekly Sprints. Roles may rotate, so that everyone tries each one.

| Moment | What happens |
|---|---|
| Planning | choose two items from the backlog: a query on staff seniority and an analysis of salaries |
| Daily | 5 to 10 minutes: what was done, what is next, what blocks |
| Review | present the results of the queries |
| Retrospective | choose one improvement for next week |

An item written well: *As the HR manager, I want the average salary by department and year, to plan the budget.* **Done when** the query is commented, its totals match the source table, and the chart has a title and units.

## See also
[[Machine Learning Problem Definition]], [[SQL]], [[Tableau]], [[Test Case Design]], [[UML Class Diagram]]
