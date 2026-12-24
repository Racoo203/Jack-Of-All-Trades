---
title: "Encapsulation"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Construction of object-oriented software"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 material repository, slides 1 and 2 (access, getters and setters, information hiding); C++ Core Guidelines, C.2 and C.131"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
**Encapsulation** keeps the attributes of a class out of reach of the rest of the program, and lets them change only through methods. The access modifiers say who can use each member:

| Modifier | UML | The class and its friends | Derived classes | Everybody else |
|---|---|---|---|---|
| `private` | `-` | yes | no | no |
| `protected` | `#` | yes | yes | no |
| `public` | `+` | yes | yes | yes |

In a `class`, what has no modifier is private.

## Properties
### It protects the invariant
A **class invariant** is a condition that every valid object satisfies, such as $0\le\text{hour}\le 23$. If every constructor establishes it and every public method preserves it, it holds always, by induction on the calls. With a public attribute that proof is impossible: any line of the program could break it.

Therefore, if there is a rule, the attribute is private.

### Getters and setters
- A **getter** (accessor) returns an attribute: `int getHour() const`.
- A **setter** (modifier) changes it after checking: `void setHour(int h)`.

For an invalid value a setter can ignore it, replace it with a default or throw an exception. Replacing it *silently* is the most dangerous, because the program continues with a number that nobody gave.

> [!warning] A setter that corrects can spoil a calculation
> A `Fraction` whose setter turns negative numerators into 0 seems safe. Then $\frac13-\frac12$ is computed as $0$, and not as $-\frac16$. The rule of the class was wrong, not the subtraction: a fraction can be negative.

### Information hiding
The client depends only on the public part, the **interface**. The **implementation** can change without touching the client. A clock may store hour and minutes, or only the minutes since midnight; `str()` returns the same.

### Do not give a setter to everything
<!-- ADDED: canonical, not in source notes -->
A class with a getter and a setter for each attribute is a public `struct` with more steps. It is better to offer the operations of the problem: `deposit(100)` and not `setBalance(getBalance() + 100)`. This is the principle *tell, don't ask*.

A getter that returns a non-`const` reference or pointer to an attribute also opens the class.

### Access is by class, not by object
<!-- ADDED: canonical, not in source notes -->
A method may read the private attributes of *another* object of the same class. That is why `operator+` can use `other.num`, see [[Operator Overloading]].

## Examples
```cpp
#include <iostream>
#include <stdexcept>
#include <string>

class BankAccount {
private:
    std::string holder;
    long cents = 0;                                  // invariant: cents >= 0
public:
    explicit BankAccount(const std::string& h) : holder(h) {}
    void deposit(long c) {
        if (c <= 0) throw std::invalid_argument("Deposit must be positive");
        cents += c;
    }
    bool withdraw(long c) {
        if (c <= 0 || c > cents) return false;
        cents -= c;
        return true;
    }
    long balance() const { return cents; }
};

int main() {
    BankAccount a("Ana");
    a.deposit(10000);
    std::cout << a.withdraw(12000) << " " << a.balance() << "\n";
    std::cout << a.withdraw(2500) << " " << a.balance() << "\n";
    // a.cents = -1;      does not compile: 'cents' is private
}
```
Output:
```text
0 10000
1 7500
```

## See also
[[Class and Object]], [[Constructor and Destructor]], [[Inheritance]], [[C++ Compilation Process]], [[Exception Handling in C++]]
