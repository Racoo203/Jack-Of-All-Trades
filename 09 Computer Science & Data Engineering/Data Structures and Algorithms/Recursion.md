---
title: "Recursion"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 slides, Functions (recursion, Fibonacci, recursion vs. iteration); Cormen et al., Introduction to Algorithms, 4e, ch. 4 and 14"
tags: [data-structures-algorithms, recursion]
---
## Definition
A function is **recursive** when it calls itself. It is the program version of a [[Recursive Definition]]. It needs two parts:
- a **base case**, answered directly;
- a **recursive case**, which reduces the problem to a smaller one of the same kind.

$$
n!=\begin{cases}1,&n=0\\ n\,(n-1)!,&n\ge1\end{cases}
$$

## Properties
### Correctness is induction
The argument is [[Mathematical Induction]] on the size of the problem:
1. The base case is right.
2. *If* the smaller calls are right, the recursive case is right.
3. A non-negative integer (the size) decreases in each call, so the base case is reached.

This is also the way to *write* a recursive function: assume that the smaller call works, and use it. Following all the calls in the head is not necessary.

### Each call uses the stack
Each active call keeps its parameters, its local variables and the place to return to. A depth of $d$ uses $O(d)$ memory in the [[Stack|call stack]], even if the function has no arrays. A missing base case, or one that is jumped over (`fact(-1)`), ends with a *stack overflow*. See [[Virtual Memory Model]].

### The naive Fibonacci is exponential
With $F_0=0$, $F_1=1$ and $F_n=F_{n-1}+F_{n-2}$, let $C(n)$ be the number of calls. Then $C(0)=C(1)=1$ and $C(n)=1+C(n-1)+C(n-2)$.

*Claim:* $C(n)=2F_{n+1}-1$.

*Proof.* For $n=0$ and $n=1$ it gives $2\cdot1-1=1$. If it holds for $n-1$ and $n-2$,
$$
C(n)=1+(2F_n-1)+(2F_{n-1}-1)=2(F_n+F_{n-1})-1=2F_{n+1}-1 .\qquad\blacksquare
$$
Since $F_n$ grows like $\varphi^n$ with $\varphi\approx1.618$, so does the time. The cause is that the same values are computed again and again.

### Memoisation
<!-- ADDED: canonical, not in source notes -->
Store each result the first time. There are only $n+1$ different subproblems, so the time falls to $O(n)$. This is the idea of dynamic programming, and it works whenever the subproblems repeat.

### Recursion or iteration
| | Recursion | Iteration |
|---|---|---|
| Ends with | a base case | a false condition |
| Memory | one stack frame per level | usually constant |
| Natural for | trees, divide and conquer, backtracking | sequences and counters |

Every recursion can be written with a loop and an explicit [[Stack]]. If the recursive call is the last operation (*tail recursion*), a loop without a stack is enough. C++ compilers may do that change, but the language does not guarantee it.

### Divide and conquer
<!-- ADDED: canonical, not in source notes -->
Splitting in halves gives a depth of only $\log_2 n$, so the stack is no problem. Examples: [[Merge Sort]], [[Quick Sort]] (when the parts are balanced) and [[Binary Search]].

## Examples
```cpp
#include <iostream>
#include <vector>

long calls = 0;
long fib(int n) { calls++; return n < 2 ? n : fib(n - 1) + fib(n - 2); }

long fibMemo(int n, std::vector<long>& memo) {
    if (n < 2) return n;
    if (memo[n] != 0) return memo[n];
    return memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
}

long fibLoop(int n) {
    long a = 0, b = 1;
    for (int i = 0; i < n; i++) { long t = a + b; a = b; b = t; }
    return a;
}

int main() {
    std::vector<long> memo(91, 0);
    long value = fib(30);
    std::cout << value << " with " << calls << " calls\n";
    std::cout << fibMemo(90, memo) << " " << (fibLoop(90) == memo[90]) << "\n";
}
```
Output:
```text
832040 with 2692537 calls
2880067194370816120 1
```
The formula agrees: $2F_{31}-1=2\cdot1\,346\,269-1=2\,692\,537$.

## See also
[[C++ Functions]], [[Stack]], [[Merge Sort]], [[Depth First Search]], [[Big-O Notation]]
