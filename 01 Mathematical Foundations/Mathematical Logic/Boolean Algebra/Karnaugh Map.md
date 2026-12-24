---
title: "Karnaugh Map"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Project stage 2, Compuertas logicas"
unit: "Boolean Algebra"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Tool named in the TC1003B project deck, not developed there"
tags: [computational-mathematics, mathematical-logic, boolean-algebra, digital-circuits]
---
## Definition
A **Karnaugh map** is a [[Truth Table]] drawn as a grid, so that neighbouring cells differ in **exactly one** variable. It is used to simplify by eye functions of up to four or five variables.

The rows and columns follow the order $00,01,11,10$ (**Gray code**), and not the numerical order. The edges also touch: the first column is next to the last.

## Properties
### Why it works
Two neighbouring ones are two products that differ in one variable, and that variable disappears:
$$
Xp+Xp'=X(p+p')=X.
$$
A group of 4 is two joined pairs, and removes two variables. A group of $2^k$ ones removes $k$ variables.

### Method
1. Put the ones in the map.
2. Circle rectangles of 1, 2, 4, 8… cells that contain only ones, as **large** as possible. They can overlap and cross the edges.
3. Choose the **smallest number** of groups that covers all the ones. Begin with the ones that only one group can cover.
4. Each group is a product with the variables that do *not* change inside it. Add them.

The result is a minimal sum of products. It may not be unique.

### Cells that do not matter
If some combinations of inputs never occur, they are marked X. They are used as 1 when this makes a group larger, and as 0 otherwise.

### Limits
With more than about five variables the neighbours are not seen. Programs use the Quine-McCluskey method (exact and exponential) or heuristics. Minimal as a sum of products does not mean a minimal circuit: with factors or XOR there may be fewer gates.

## Examples
**The Boolean function of the functions deck**, $s=qr'+pr'+pq$:

| $p$ \ $qr$ | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| **0** | 0 | 0 | 0 | 1 |
| **1** | 1 | 0 | 1 | 1 |

Column 10 is the pair $qr'$. In row 1, the edges 00 and 10 are the pair $pr'$, and 11 with 10 is the pair $pq$. The ones at $(0,10)$, $(1,00)$ and $(1,11)$ each need a different group, so the three products are necessary.

**With two groups of four.** If $f$ is 1 in the whole row $p=1$ and in the whole column $qr=11$, then $f=p+qr$. The table had 5 ones, which would be 5 products of three variables.

## See also
[[Logic Gates]], [[Boolean Algebra]], [[Truth Table]], [[Conjunctive Normal Form]]
