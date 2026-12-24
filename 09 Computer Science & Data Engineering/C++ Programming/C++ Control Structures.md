---
title: "C++ Control Structures"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 support material, session 1; TC1033 activity on control structures and functions"
tags: [cpp-programming]
---
## Definition
**Control structures** decide which statements run and how many times. Three are enough to write any algorithm (the Böhm-Jacopini theorem): sequence, selection and repetition.

| Structure | Use it when |
|---|---|
| `if` / `else if` / `else` | the condition is a comparison or a range |
| `switch` | one integer or character is compared with constants, as in a menu |
| `for` | the number of repetitions is known |
| `while` | it is not known, and may be zero |
| `do ... while` | the body must run at least once, as when validating input |
| `for (x : v)` | every element of a collection is visited |

## Properties
### The loops are equivalent
```cpp
for (int i = 0; i < n; i++) { body(i); }

int i = 0;
while (i < n) { body(i); i++; }
```
They differ in the scope of `i`, which with `for` ends with the loop, and in `continue`, which in the `while` version would skip the `i++`.

### `switch` falls through
Execution continues into the next case unless there is a `break`:
```cpp
switch (option) {
    case 1: load(); break;
    case 2: show(); break;
    default: std::cout << "Invalid option\n";
}
```

### Sentinel loop
It repeats until a special value arrives. The first read goes before the loop, so that the sentinel is never processed:
```cpp
std::cin >> x;
while (x != 0) {
    product *= x;
    n++;
    std::cin >> x;
}
```

### Conditional operator
`condition ? a : b` is an expression, so it can be assigned: `hour = (h >= 0 && h < 24) ? h : 0;`.

### Proving that a loop is right
<!-- ADDED: canonical, not in source notes -->
A **loop invariant** is a statement that is true before every iteration. For a loop that adds the terms $a+(i-1)d$ into `sum`, the invariant is "before iteration $i$, `sum` holds the first $i-1$ terms".
1. *Start*: before $i=1$ the sum is 0, the sum of no terms.
2. *Step*: iteration $i$ adds term $i$, so the statement holds for $i+1$.
3. *End*: the loop stops with $i=n+1$, so `sum` holds the $n$ terms.

Termination is a separate argument: $n+1-i$ is a non-negative integer that decreases every time.

> [!warning] Common mistakes
> - `i <= n` where `i < n` was meant: one iteration too many, which on an [[C++ Arrays|array]] reads outside it.
> - `while (cond);` with a semicolon: the body is empty and the loop may never end.
> - Changing the loop variable in two places.

## Examples
The arithmetic series with $a=1$, $d=3$ and $n=25$:
```cpp
#include <iostream>

int main() {
    int a = 1, d = 3, n = 25, sum = 0;
    for (int i = 1; i <= n; i++) {
        int term = a + (i - 1) * d;
        if (i <= 3 || i == n) std::cout << "Term " << i << ": " << term << "\n";
        sum += term;
    }
    std::cout << "Sum: " << sum << "\n";
}
```
Output:
```text
Term 1: 1
Term 2: 4
Term 3: 7
Term 25: 73
Sum: 925
```
The closed form agrees: $\frac n2\,(2a+(n-1)d)=\frac{25}{2}\,(2+72)=925$.

*Guess the number.* The program picks an integer from 1 to 100 and answers "more" or "less". Always guessing the middle needs at most 7 attempts, because $2^7=128>100$. That strategy is [[Binary Search]].

## See also
[[C++ Types and Expressions]], [[C++ Functions]], [[Recursion]], [[Test Case Design]]
