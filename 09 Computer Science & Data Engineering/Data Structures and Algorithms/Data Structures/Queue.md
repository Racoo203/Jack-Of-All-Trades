---
title: "Queue"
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
A **queue** is a collection where the first element to enter is the first to leave (**FIFO**: first in, first out), like a line of people.

| Operation | What it does | Cost |
|---|---|---|
| enqueue(x) | add x at the back | $O(1)$ |
| dequeue() | remove and return the front | $O(1)$ |

This is the data structure. For lines with random arrivals and service times, see [[Queueing System]].

## Properties
### Implementations
- **[[Linked List]]** with pointers to both ends: enqueue at the last node, dequeue at the first. Not the other way round, because removing the last node of a singly linked list costs $O(n)$.
- **Circular array** of capacity $c$: keep the position `front` and the size $n$. The back is at $(\text{front}+n)\bmod c$, and dequeuing only moves `front` to $(\text{front}+1)\bmod c$. When it is full, copy to a larger one, as in a [[Dynamic Array]].

In Python use `collections.deque`. `list.pop(0)` moves all the other elements, so it costs $O(n)$.

### A queue from two stacks
Enqueue on [[Stack]] $S_1$. To dequeue, pop from $S_2$; if $S_2$ is empty, first move everything from $S_1$ to $S_2$, which reverses the order.

*Cost.* Each element is pushed at most twice and popped at most twice, so $n$ operations cost $O(n)$ in total: $O(1)$ amortized, although a single dequeue can cost $O(n)$. $\blacksquare$

### Variants
- **Deque**: insert and remove at both ends.
- **Priority queue**: the element with the highest priority leaves first, whatever the order of arrival. It is usually a [[Binary Heap]].

### Where it appears
[[Breadth First Search]]: the queue is what makes it explore by levels. If it is replaced by a stack the exploration goes depth-first, and with a priority queue it becomes [[Dijkstra's Algorithm]]. Also buffers between processes that work at different speeds.

## Examples
**Circular array** with $c=4$. Enqueue $a,b,c$; dequeue twice; enqueue $d,e$.

| After | Array | front | $n$ |
|---|---|---|---|
| enqueue a, b, c | `[a, b, c, _]` | 0 | 3 |
| dequeue twice (a, b) | `[_, _, c, _]` | 2 | 1 |
| enqueue d | `[_, _, c, d]` | 2 | 2 |
| enqueue e | `[e, _, c, d]` | 2 | 3 |

$e$ goes to position $(2+2)\bmod4=0$, reusing the space of $a$. The order of departure is still $c,d,e$.

## See also
[[Stack]], [[Breadth First Search]], [[Binary Heap]], [[Linked List]], [[Queueing System]]
