---
title: "C++ Types and Expressions"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 support material, session 1; cppreference.com, Arithmetic operators and Implicit conversions"
tags: [cpp-programming]
---
## Definition
C++ is **statically typed**: every variable has a type, fixed when it is declared and checked by the compiler. The elementary types are:

| Type | Holds | Usual size |
|---|---|---|
| `int` | integers | 4 bytes, up to $2^{31}-1=2\,147\,483\,647$ |
| `long long` | larger integers | 8 bytes, up to $2^{63}-1$ |
| `float` | real numbers, about 7 significant digits | 4 bytes |
| `double` | real numbers, about 15 significant digits | 8 bytes |
| `char` | one character, `'a'` | 1 byte |
| `bool` | `true` or `false` | 1 byte |

Text is `std::string`, which is a [[Class and Object|class]] and not an elementary type.

## Properties
### Operators and precedence
From highest to lowest:

| Level | Operators |
|---|---|
| 1 | `!`, unary `-` |
| 2 | `*`, `/`, `%` |
| 3 | `+`, `-` |
| 4 | `<`, `<=`, `>`, `>=` |
| 5 | `==`, `!=` |
| 6 | `&&` |
| 7 | the logical or, two vertical bars |
| 8 | `=`, `+=`, `-=` and the rest |

There is no power operator. `2^5` compiles and gives 7, because `^` is a bitwise exclusive or. The power is `pow(2, 5)`, from `<cmath>`.

### Division depends on the types
If both operands are integers, `/` truncates toward zero and `%` is the remainder, so that always
$$
a=(a/b)\cdot b+(a\,\%\,b).
$$
Hence `-7 / 2` is `-3` and `-7 % 2` is `-1`. Python rounds down instead, and gives `-4` and `1`.

If one operand is real, the other is converted first. The conversion must come *before* the division: `double(16)/3` is 5.33333, while `double(16/3)` is 5.

### Logical operators short-circuit
`a && b` does not evaluate `b` when `a` is false. This makes it safe to write the check and the use in one condition:
```cpp
if (i < n && v[i] > 0) { /* v[i] is read only if i is valid */ }
```

### Limits of the types
<!-- ADDED: canonical, not in source notes -->
- **Overflow**: going past the largest `int` is *undefined behaviour*, so the compiler may assume that it never happens. An `unsigned` value wraps around modulo $2^{32}$.
- **Rounding**: `0.1 + 0.2 == 0.3` is false, because none of them is exact in binary. Compare with a tolerance, $\lvert a-b\rvert\le\varepsilon$.
- **Narrowing**: `int x = 3.9;` silently stores 3. With braces, `int x{3.9};` does not compile.
- **No value**: a local variable declared without a value holds garbage, not 0.

> [!warning] `=` and `==`
> `if (x = 5)` assigns 5 and is always true. `-Wall` warns about it.

## Examples
```cpp
#include <cmath>
#include <iostream>

int main() {
    std::cout << 1 + 2 * 3 - 4 << " " << (1 + 2) * (3 - 4) << "\n";
    std::cout << 16 / 3 << " " << double(16) / 3 << " " << double(16 / 3) << "\n";
    std::cout << 7 % 3 << " " << 1 / 2 << " " << 3 % 6 << "\n";
    std::cout << -7 / 2 << " " << -7 % 2 << "\n";
    std::cout << std::pow(2, 5) << " " << (2 ^ 5) << "\n";
    std::cout << (0.1 + 0.2 == 0.3) << " " << (std::abs(0.1 + 0.2 - 0.3) < 1e-9) << "\n";
}
```
Output:
```text
3 -3
5 5.33333 5
1 0 3
-3 -1
32 7
0 1
```

A body mass index with integer input shows the usual mistake. With weight 70 kg and height 175 cm, `(175/100)*(175/100)` is 1, so the index would be 70. With `175/100.0` it is 22.86.

## See also
[[C++ Control Structures]], [[C++ Functions]], [[C++ Streams and Text Files]], [[SQL Data Types]]
