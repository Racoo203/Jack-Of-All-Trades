---
title: "Bidirectional Search"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
unit: "Uninformed Search"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S04; Russell & Norvig, AIMA 4e, §3.4.5"
tags: [intelligent-agents, search, uninformed-search]
---
## Definition
**Bidirectional search** runs two searches at once, one forward from the initial state and one backward from the goal, and stops when they meet. A solution of length $d$ is found as two halves of length about $d/2$.

## Properties
### Why it helps
$$
b^{d/2}+b^{d/2}\ll b^{d}.
$$
With $b=10$ and $d=6$, two breadth-first searches to depth 3 generate $2(10+100+1000)=2220$ nodes, against $1{,}111{,}110$ for a single one. Time and space are both $O(b^{d/2})$. Space is the bottleneck, since at least one frontier must stay in memory to detect the meeting.

### Requirements
- **Predecessors must be computable**: easy if the actions are reversible, hard otherwise.
- **The goal must be explicit.** With several goal states, add a dummy goal whose predecessors are all of them. With an implicit goal such as "no queen attacks another", backward search has nowhere to start.

### Stopping rule
<!-- ADDED: canonical, not in course sources -->
The first meeting does not have to be optimal when costs differ. Let $\mu$ be the cheapest complete path found so far, and $g_F$, $g_B$ the smallest path costs in the forward and backward frontiers. For [[Uniform-Cost Search]] in both directions it is safe to stop when
$$
g_F+g_B\ge\mu,
$$
because any path not yet found must cross both frontiers and so costs at least $g_F+g_B$.

## Examples
**Paris to Cannes** (map in [[Tree Search and Graph Search]]), breadth-first both ways.
- Forward level 1: Bordeaux, Strasbourg.
- Backward level 1: Barcelona, Geneva, Grenoble.
- Forward level 2: San Sebastián, Lyon, **Geneva**. Geneva is in the backward frontier, so the route is Paris, Strasbourg, Geneva, Cannes, with 3 roads and cost 1460.

That is optimal in number of roads. By distance, continuing until $g_F+g_B\ge\mu=1460$ finds the route through Lyon and Grenoble, with cost 1455.

## See also
[[Breadth First Search]], [[Uniform-Cost Search]], [[Tree Search and Graph Search]], [[Shortest Path Problem]]
