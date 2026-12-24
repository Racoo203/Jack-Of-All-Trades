---
title: "C++ Streams and Text Files"
domain: "Computer Science & Data Engineering"
course: "C++ Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 support material, session 1; TC1033 course program that reads series and episodes from CSV; cppreference.com, Input/output library"
tags: [cpp-programming]
---
## Definition
A **stream** is a sequence of characters that flows from a source to a destination. C++ uses the same operators whatever is at the other end:

| Object | Header | Connected to |
|---|---|---|
| `cin` | `<iostream>` | keyboard |
| `cout`, `cerr` | `<iostream>` | screen, for results and for errors |
| `ifstream` | `<fstream>` | a file, for reading |
| `ofstream` | `<fstream>` | a file, for writing (it erases the previous content) |
| `stringstream` | `<sstream>` | a string in memory |

`<<` inserts into the stream and `>>` extracts from it.

## Properties
### `>>` and `getline`
- `cin >> x` skips blanks, reads until the next blank, and leaves the end of line in the stream.
- `getline(cin, s)` reads the rest of the line, blanks included, and removes the end of line.

> [!warning] A `getline` that seems to be skipped
> After `cin >> n`, the end of line is still waiting, and the next `getline` reads an empty string. Discard it first with `cin.ignore(numeric_limits<streamsize>::max(), '\n')`. Do not use `fflush(stdin)`: for an input stream the language does not define what it does.

### A stream can fail
If the text does not match the type, the stream enters the *fail* state and every later read does nothing. In a menu this becomes an infinite loop. The stream converts to `false` in that state, so the repair is:
```cpp
int option;
while (!(std::cin >> option)) {
    std::cin.clear();                                                    // leave the fail state
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');  // drop the bad line
    std::cout << "Enter a number: ";
}
```
<!-- ADDED: canonical, not in source notes -->
If the input has *ended*, this loop never finishes, because `clear` does not bring more data. A robust program also checks `std::cin.eof()`.

### Reading a file
Open, check that it opened, read *in the condition* of the loop, and close. The destructor of the stream closes the file anyway (see [[Dynamic Memory in C++]]).

> [!warning] Do not write `while (!file.eof())`
> `eof` is true only *after* a read has failed, so the last line is processed twice. `while (getline(file, line))` tests the read itself.

### Splitting a line of a CSV
Put the line in a `stringstream` and read it with `,` as the separator. The conversion of each field is explicit: `stoi`, `stod`.
<!-- ADDED: canonical, not in source notes -->
This has three limits. A quoted field that contains a comma, `"Me, Myself"`, is split in two. `stoi` throws an exception if the field is not a number, see [[Exception Handling in C++]]. And a file with Windows line endings leaves `\r` at the end of the last field. If an index is read from the file, check it before using it on an [[C++ Arrays|array]].

### Format
From `<iomanip>`: `fixed << setprecision(2)` gives two decimals, and `setw(2) << setfill('0')` writes 7 as `07`. `setw` affects only the next value; the others stay.

## Examples
```cpp
#include <fstream>
#include <iomanip>
#include <iostream>
#include <sstream>
#include <string>

int main() {
    std::ofstream out("episodes_demo.csv");
    out << "Pilot,1,90\nSecond Chance,2,100\n";
    out.close();

    std::ifstream in("episodes_demo.csv");
    if (!in) { std::cerr << "Cannot open the file\n"; return 1; }
    std::string line, title, season, rating;
    int n = 0, sum = 0;
    while (std::getline(in, line)) {
        std::stringstream fields(line);
        std::getline(fields, title, ',');
        std::getline(fields, season, ',');
        std::getline(fields, rating, ',');
        sum += std::stoi(rating);
        n++;
        std::cout << std::setw(2) << std::setfill('0') << season << " " << title << "\n";
    }
    std::cout << std::fixed << std::setprecision(2) << double(sum) / n << "\n";
}
```
Output:
```text
01 Pilot
02 Second Chance
95.00
```

## See also
[[C++ Types and Expressions]], [[C++ Arrays]], [[Exception Handling in C++]], [[Operator Overloading]], [[Pandas DataFrames]]
