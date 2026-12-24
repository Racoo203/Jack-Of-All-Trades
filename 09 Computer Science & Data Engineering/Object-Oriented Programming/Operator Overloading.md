---
title: "Operator Overloading"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Operator overloading"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1030 slides, Sobrecarga de operadores; TC1030 activity on fractions; TC1033 material repository, slides 7; cppreference.com, operator overloading"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
**Operator overloading** gives an operator a meaning for objects of a class. It is a function whose name is `operator` and the symbol, so `a + b` is a short way to write a call:

| Written as | `a + b` means | Has access to |
|---|---|---|
| Member | `a.operator+(b)` | the private part of both |
| Free function | `operator+(a, b)` | only the public part |
| `friend` function | `operator+(a, b)` | the private part of both |

A **friend** is a free function to which the class gives access to its private members, with a declaration inside the class. It is not a member.

## Properties
### What is allowed
- At least one operand must be of a class or `enum` type. The meaning of `1 + 2` cannot change.
- New symbols cannot be created, and precedence and the number of operands stay the same. An overloaded `^` for powers would still be weaker than `+`.
- These cannot be overloaded: `::`, `.`, `.*`, `?:`, `sizeof` and `typeid`.
- `=`, `[]`, `()` and `->` must be members.
- `=` exists already: the compiler creates one that copies each attribute.

### Member or free function
| Operator | Usual form | Reason |
|---|---|---|
| `+=`, `=`, `[]` | member | they modify or belong to the left object |
| `+`, `*`, `==`, `<` | free | both sides are treated equally, `2 * f` works |
| `<<`, `>>` | free | the left operand is the stream, whose class we cannot change |

With a member `operator*`, `f * 2` compiles if there is a constructor from `int`, because 2 is converted. `2 * f` does not, since the left operand of a member is never converted.

### Correct signatures
```cpp
Fraction operator+(const Fraction& a, const Fraction& b);    // returns a new value
std::ostream& operator<<(std::ostream& os, const Fraction& f);
std::istream& operator>>(std::istream& is, Fraction& f);     // f is modified
```
`<<` receives and returns the stream *by reference*. By value it does not compile, because streams cannot be copied. Returning it is what allows `cout << a << b`.

### Different types on each side
The operands may be of different classes. Adding a polar coordinate $(\rho,\theta)$ to a rectangular one $(x,y)$ gives $(x+\rho\cos\theta,\;y+\rho\sin\theta)$. The other order is another function.

### Consistency
<!-- ADDED: canonical, not in source notes -->
- Write `+` from `+=`, and `!=`, `>`, `<=`, `>=` from `==` and `<`. One rule is written once.
- `<` must be a strict order for `std::sort` and `std::map`: `a < a` is false, and it is transitive.
- `+` must not change its operands.
- If the meaning is not obvious, use a method with a name.

## Examples
A fraction that is always in lowest terms, with a positive denominator. The constructor guarantees it, so no operator has to repeat it.
```cpp
#include <iostream>
#include <numeric>
#include <stdexcept>

class Fraction {
    int num, den;
public:
    Fraction(int n = 0, int d = 1) : num(n), den(d) {
        if (d == 0) throw std::invalid_argument("The denominator is zero");
        if (den < 0) { num = -num; den = -den; }
        int g = std::gcd(num, den);
        num /= g; den /= g;
    }
    friend Fraction operator+(const Fraction& a, const Fraction& b) {
        return Fraction(a.num * b.den + b.num * a.den, a.den * b.den);
    }
    friend Fraction operator-(const Fraction& a, const Fraction& b) { return a + b * Fraction(-1); }
    friend Fraction operator*(const Fraction& a, const Fraction& b) {
        return Fraction(a.num * b.num, a.den * b.den);
    }
    friend Fraction operator/(const Fraction& a, const Fraction& b) {
        return Fraction(a.num * b.den, a.den * b.num);
    }
    friend bool operator==(const Fraction& a, const Fraction& b) {
        return a.num == b.num && a.den == b.den;
    }
    friend bool operator<(const Fraction& a, const Fraction& b) {
        return a.num * b.den < b.num * a.den;
    }
    friend std::ostream& operator<<(std::ostream& os, const Fraction& f) {
        return os << f.num << "/" << f.den;
    }
};

int main() {
    Fraction a(1, 3), b(1, 2);
    std::cout << a + b << " " << a - b << " " << a * b << " " << a / b << "\n";
    std::cout << 2 * a << " " << (Fraction(2, -4) < a) << " " << (Fraction(2, 6) == a) << "\n";
    try { a / Fraction(0); }
    catch (const std::invalid_argument& e) { std::cout << e.what() << "\n"; }
}
```
Output:
```text
5/6 -1/6 1/6 2/3
2/3 1 1
The denominator is zero
```
- `==` compares numerators and denominators directly. It is correct *only because* every fraction is reduced; otherwise 2/6 and 1/3 would be different.
- `<` multiplies in cross without changing the direction, because the denominators are positive.
- <!-- ADDED: canonical, not in source notes --> The products can exceed an `int` long before the result does. A serious library uses larger integers.

## See also
[[C++ Functions]], [[Class and Object]], [[Encapsulation]], [[Exception Handling in C++]], [[C++ Streams and Text Files]]
