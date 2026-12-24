---
title: "C++ Functions"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 slides, Functions; TC1033 slides on constructors (signature and overloading); cppreference.com, Overload resolution"
tags: [cpp-programming]
---
## Definition
A **function** is a named block of code that receives **parameters** and may return a value. It divides a problem into parts that can be written, tested and reused separately.
```cpp
double square(double x);      // prototype: enough to compile a call

double square(double x) {     // definition: exactly one in the program
    return x * x;
}
```
The names in the definition are the *parameters*; the values in the call are the *arguments*. A function without a result returns `void`. A function that belongs to a class is a *member function* or *method*, see [[Class and Object]].

## Properties
### Signature and overloading
The **signature** is the name and the types of the parameters. The return type is not part of it. Two functions may share a name if their signatures differ, which is called **overloading**. The compiler chooses one by comparing the arguments with each candidate:
1. exact match;
2. promotion, such as `char` to `int` or `float` to `double`;
3. conversion, such as `int` to `double`.

If two candidates are equally good, the call is *ambiguous* and does not compile. The choice is made at compile time, unlike [[Polymorphism]].

### Default arguments
`Fraction(int num = 0, int den = 1);` can be called with 0, 1 or 2 arguments. The defaults go in the declaration, only once, and only at the end of the list.

> [!warning] Defaults and overloads can collide
> `MatFrac(int = 2, int = 2);` next to `MatFrac(int, int);` does not compile. Defaults do not change the signature, so both are the same function.

### Scope and lifetime
| Variable | Visible in | Lives |
|---|---|---|
| Local | its block | until the block ends |
| `static` local | its block | the whole program; keeps its value between calls |
| Global | the whole file, and others with `extern` | the whole program |

Avoid globals that change: any function may modify them, so a function can no longer be understood or tested alone.

### Inline functions and templates
- `inline` allows the same definition in several translation units, which is what a function in a header needs. Whether the call is really replaced by the body is the compiler's decision.
- A **template** writes one function for many types. The compiler creates each version when it is used:
```cpp
template <typename T>
T larger(T a, T b) { return a > b ? a : b; }
```

### What a good function looks like
It does one thing completely, its name says which, it receives what it needs as parameters, and it *returns* the result. A function that prints its result cannot be reused in another calculation.

### Random numbers
`rand() % 100 + 1` gives an integer from 1 to 100, after a single `srand(time(0))` at the start.
<!-- ADDED: canonical, not in source notes -->
The remainder is slightly biased when 100 does not divide the number of values of `rand`. The library `<random>` avoids it:
```cpp
#include <iostream>
#include <random>

int main() {
    std::mt19937 gen(42);                              // fixed seed: repeatable
    std::uniform_int_distribution<int> die(1, 6);
    int count[7] = {0};
    for (int i = 0; i < 6000; i++) count[die(gen)]++;
    bool balanced = true;
    for (int f = 1; f <= 6; f++) balanced = balanced && count[f] > 850 && count[f] < 1150;
    std::cout << std::boolalpha << balanced << "\n";
}
```
Output:
```text
true
```

## Examples
```cpp
#include <iostream>
#include <string>

int counter() { static int n = 0; return ++n; }
double area(double side) { return side * side; }
double area(double w, double h) { return w * h; }
template <typename T> T larger(T a, T b) { return a > b ? a : b; }

int main() {
    counter(); counter();
    std::cout << counter() << "\n";
    std::cout << area(3) << " " << area(3, 5) << "\n";
    std::cout << larger(2, 7) << " " << larger(std::string("ab"), std::string("b")) << "\n";
}
```
Output:
```text
3
9 15
7 b
```

## See also
[[Pass by Value and Pass by Reference]], [[Recursion]], [[C++ Compilation Process]], [[Operator Overloading]], [[SQL User-Defined Function]]
