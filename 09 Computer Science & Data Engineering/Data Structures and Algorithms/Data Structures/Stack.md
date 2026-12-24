---
title: "Stack"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
unit: "Data Structures"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Cormen et al., Introduction to Algorithms, 4e, §10.1"
tags: [data-structures-algorithms, abstract-data-types]
---
## Definition
A **stack** is a collection where the last element to enter is the first to leave (**LIFO**: last in, first out). Like a pile of plates, only the top is accessible.

| Operation | What it does | Cost |
|---|---|---|
| push(x) | put x on top | $O(1)$ |
| pop() | remove and return the top | $O(1)$ |
| top() | read the top without removing it | $O(1)$ |

It is an *abstract* type: it says what the operations do, not how they are stored.

## Properties
### Implementations
- **[[Dynamic Array]]**: the top is the end of the array. Push is $O(1)$ amortized. In Python, a `list` with `append` and `pop`.
- **[[Linked List]]**: the top is the first node. Every operation is $O(1)$, with one pointer more per element.

Putting the top at the *start* of an array would make each operation $O(n)$.

### Recursion is a stack
Each function call pushes its parameters, local variables and return address on the call stack ([[Virtual Memory Model]]), and returning pops them. So:
- any recursive algorithm can be written as a loop with its own stack;
- recursion of depth $d$ uses $O(d)$ memory, even if it creates no variables;
- recursion that is too deep overflows the stack.

[[Depth First Search]] is the typical case: the recursive version and the version with an explicit stack explore a graph with the same idea.

### Where it appears
Checking parentheses, evaluating expressions, undoing actions, going back in [[Backtracking Search]].

## Examples
**Balanced brackets.** Push each opening bracket. At each closing one, pop and check that they match. The text is balanced if no check fails and the stack ends empty. With `{[()]}(`:

| Read | Stack |
|---|---|
| `{` | `{` |
| `[` | `{ [` |
| `(` | `{ [ (` |
| `)` | `{ [` |
| `]` | `{` |
| `}` | empty |
| `(` | `(` |

The stack is not empty at the end, so it is not balanced.

**Postfix expression** `3 4 + 2 *`: push the numbers, and at each operator pop two and push the result. $[3]$, $[3,4]$, $[7]$, $[7,2]$, $[14]$. This is $(3+4)\cdot2=14$.

## See also
[[Queue]], [[Depth First Search]], [[Dynamic Array]], [[Linked List]], [[Virtual Memory Model]], [[Recursion]]
