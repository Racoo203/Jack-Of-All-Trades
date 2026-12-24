---
title: "Test Case Design"
domain: "Computer Science & Data Engineering"
course: "Software Engineering"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 slides, Casos de prueba; Myers, Sandler and Badgett, The Art of Software Testing, 3e, ch. 4"
tags: [software-engineering, software-testing]
---
## Definition
A **test case** is a set of input values together with the result that is expected, decided *before* running the program. **Designing** the cases means choosing few that find many errors, since testing every input is impossible: a function of two 32-bit integers has $2^{64}$ of them.

## Properties
### Equivalence classes
Divide the inputs into groups that the program should treat in the same way, and take one value of each. If one value of the group works, the others probably do too. Include the invalid groups.

| Input | Groups | Cases |
|---|---|---|
| Range $[a,b]$ | before, inside, after | 3 |
| Set (even numbers) | inside, outside | 2 |

### Boundary values
Errors gather at the limits, because `<` is written where `<=` was meant. For a range $[a,b]$ test
$$
a-1,\quad a,\quad b,\quad b+1 .
$$
The value in the middle does not tell `<` from `<=`, and the limits do.

<!-- ADDED: canonical, not in source notes -->
With $n$ independent inputs, all the combinations of the four limits are $4^n$. Usually one input is moved at a time while the rest keep a normal value, which gives $4n+1$ cases. It finds the errors of one input, and misses those that need two at once.

### Loops
Run the loop 0 times (if it makes sense), once, twice, and more than twice. Zero finds divisions by $n=0$. Two finds variables that were not reset between iterations.

### Black box and white box
<!-- ADDED: canonical, not in source notes -->
The techniques above look only at the specification (*black box*). *White box* testing looks at the code and asks that every line, or better, every branch, is run by some case. Coverage of 100% shows that everything was executed, not that it is right: a condition that is *missing* has no line to cover.

### What testing proves
A test can show that there are errors, not that there are none (Dijkstra). For a proof there is the loop invariant, in [[C++ Control Structures]].

### Automatic tests
<!-- ADDED: canonical, not in source notes -->
Written as code, the cases are repeated after each change, for example in the pipeline of [[CI-CD for Machine Learning]]. When an error appears, first write the case that shows it, then correct the code. That error cannot come back unnoticed.

## Examples
Plan for the method `setHour` of a clock, which accepts values from 0 to 23 and ignores the rest. The clock starts at 10.

| Case | Input | Expected hour | What it tests |
|---|---|---|---|
| 1 | -1 | 10 | below the range |
| 2 | 0 | 0 | lower limit |
| 3 | 23 | 23 | upper limit |
| 4 | 24 | 10 | above the range |

```cpp
#include <iostream>

int setHour(int current, int h) { return (h >= 0 && h <= 23) ? h : current; }

int main() {
    int input[]    = {-1, 0, 23, 24};
    int expected[] = {10, 0, 23, 10};
    int failed = 0;
    for (int i = 0; i < 4; i++)
        if (setHour(10, input[i]) != expected[i]) failed++;
    std::cout << failed << " failed\n";
}
```
Output:
```text
0 failed
```
If the condition were `h < 23`, only case 3 would fail. A test with 12 would not notice.

## See also
[[C++ Control Structures]], [[C++ Functions]], [[Exception Handling in C++]], [[Coding Standards]], [[CI-CD for Machine Learning]]
