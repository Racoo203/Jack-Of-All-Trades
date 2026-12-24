---
title: "Logic Gates"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 1, Compuertas Logicas"
unit: "Boolean Algebra"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem2_c2__1 (Compuertas logicas) and project stage 2 (circuit with sensors)"
tags: [computational-mathematics, mathematical-logic, boolean-algebra, digital-circuits]
---
## Definition
A **logic gate** is a circuit that calculates a Boolean operation: its inputs and output are 0 or 1, represented by two voltage levels.

| $p$ | $q$ | AND $pq$ | OR $p+q$ | NAND $(pq)'$ | NOR $(p+q)'$ | XOR $p'q+pq'$ |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

The basic ones are AND, OR and NOT (which inverts one input). A **combinational circuit** connects gates without loops, and its output depends only on the current inputs.

## Properties
### From a formula to a circuit, and back
The formula is read from inside outwards: each operation is a gate, and the last one gives the output. In the other direction, write on each wire the expression that it carries, from the inputs to the output.

### NAND is enough
Any circuit can be built with only NAND:
$$
p'=(pp)',\qquad pq=\big((pq)'\big)',\qquad p+q=(p'q')'.
$$
As NOT, AND and OR generate all functions ([[Boolean Algebra]]), NAND does too. By duality, so does NOR. AND and OR alone are not enough: with all inputs at 1 they can only give 1, so they never produce NOT.

### Cost and delay
Fewer gates cost less. The **depth** (the longest chain of gates) determines the delay. Simplifying first is worth it ([[Karnaugh Map]]).

### Adding with gates
<!-- ADDED: canonical, not in source notes -->
**Half adder**: the sum of two bits is $s=p\oplus q$ with carry $c=pq$. **Full adder**, with an input carry $c_0$:
$$
s=p\oplus q\oplus c_0,\qquad c_1=pq+c_0(p\oplus q).
$$
A chain of $n$ full adders adds numbers of $n$ bits. The carry crosses the whole chain, so the delay grows like $n$.

### With memory
<!-- ADDED: canonical, not in source notes -->
If an output returns to an input, the circuit can remember. Two crossed NOR gates store one bit. These circuits are called **sequential**, and a truth table is no longer enough to describe them.

## Examples
**Exercise from the course**, $\big(pq'+p'r\big)'+q'$: two NOT, two AND, one OR, one NOT and one final OR. Simplified,
$$
(pq'+p'r)'+q'=(p'+q)(p+r')+q'=(p'r'+pq+qr')+q'=p+r'+q',
$$
which is $(p'qr)'$: a NOT and a NAND of three inputs. It is 0 only for $p=0$, $q=1$, $r=1$.

**A glass with a sensor**, as in the project. Inputs: $c$ (cold liquid), $m$ (it moves), $b$ (battery is low). The light turns on if it is cold or moves, unless the battery is low: $L=(c+m)b'$. Three gates.

## See also
[[Boolean Algebra]], [[Karnaugh Map]], [[Truth Table]], [[Propositional Logic]], [[Conjunctive Normal Form]]
