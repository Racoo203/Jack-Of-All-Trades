---
title: "Exception Handling in C++"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Exceptions"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1030 slides, Exceptions; TC1030 activities 1 and 4; cppreference.com, Exceptions; C++ Core Guidelines, E.1-E.31"
tags: [cpp-programming]
---
## Definition
An **exception** is an object that reports an error which the current function cannot solve. Three keywords:
- `throw` creates the exception and leaves the function;
- `try` marks the block where an exception may appear;
- `catch` receives it, if the type matches.

It separates the place where the error is *detected* from the place where it can be *handled*. A function that divides knows that the denominator is zero, but not whether to ask the user again or to stop.

## Properties
### What happens after `throw`
1. The normal flow stops at that line.
2. The program leaves the active functions one by one, destroying their local objects (**stack unwinding**).
3. In each `try` block it compares the type with the `catch` clauses, *in order*, and enters the first that matches.
4. If none matches in the whole program, `std::terminate` ends it.

After the `catch`, execution continues below it. It does not return to the line of the `throw`.

### Standard exceptions
They derive from `std::exception`, whose method `what()` returns the message:

| Class | Derives from | Thrown by |
|---|---|---|
| `std::invalid_argument` | `logic_error` | `stoi("abc")` |
| `std::out_of_range` | `logic_error` | `v.at(10)`, `stoi` of a number too large |
| `std::runtime_error` | `exception` | your own code |
| `std::bad_alloc` | `exception` | `new` without memory |

> [!warning] C++ does not throw for everything
> Dividing an *integer* by zero, reading outside an array and using a null pointer throw nothing: they are undefined behaviour. A `double` divided by zero gives infinity. The programmer must check and throw.

### Your own exceptions
Derive from a standard class, so that a general `catch (const std::exception&)` also receives them:
```cpp
class InvalidConfiguration : public std::runtime_error {
public:
    explicit InvalidConfiguration(const std::string& field)
        : std::runtime_error("Invalid value for " + field) {}
};
```

### Rules
- Throw by value and catch by `const&`. Catching by value *slices* a derived exception (see [[Pass by Value and Pass by Reference]]).
- Put the most specific `catch` first. After `catch (const std::exception&)`, a `catch` of a derived class is never reached.
- Do not use exceptions for the normal flow: if something happens often, it is a case and not an error. A wrong option in a menu can be an `if`.
- Do not catch what you cannot handle. An empty `catch (...) {}` hides the error.
- `throw;` inside a `catch` sends the same exception further up.
- A constructor has no return value, so throwing is its way to refuse invalid data. The object is then never created.

### Exceptions and resources
<!-- ADDED: canonical, not in source notes -->
Unwinding destroys local *objects*, but it does not run a `delete` that was further down. This is the reason for RAII, in [[Dynamic Memory in C++]]. For the same reason a destructor must not throw: if it does while another exception is active, the program terminates.

Operations are classified by what they guarantee if they fail: **no-throw** (never fails), **strong** (everything stays as before), **basic** (valid, but perhaps changed). To get the strong guarantee, do the work that may fail on a copy, and swap at the end.

## Examples
```cpp
#include <iostream>
#include <stdexcept>
#include <string>

class ZeroDenominator : public std::invalid_argument {
public:
    ZeroDenominator() : std::invalid_argument("The denominator is zero") {}
};

double ratio(int a, int b) {
    if (b == 0) throw ZeroDenominator();
    return double(a) / b;
}

void test(const std::string& a, const std::string& b) {
    try {
        std::cout << ratio(std::stoi(a), std::stoi(b)) << "\n";
    } catch (const ZeroDenominator& e) {
        std::cout << "Math: " << e.what() << "\n";
    } catch (const std::exception& e) {
        std::cout << "Other: bad number\n";
    }
}

int main() {
    test("1", "4");
    test("1", "0");
    test("one", "4");
    std::cout << "still running\n";
}
```
Output:
```text
0.25
Math: The denominator is zero
Other: bad number
still running
```
`ZeroDenominator` and the error of `stoi` are both `invalid_argument`. Only the order of the clauses, from specific to general, tells them apart.

## See also
[[Inheritance]], [[Dynamic Memory in C++]], [[Constructor and Destructor]], [[C++ Streams and Text Files]], [[Test Case Design]]
