# Extremum Search — Team Project (C++, CMake, Git)

Finds the extremum of a one-variable function on an interval using two numerical methods, developed by two people in one repository with a shared interface.

> Study project (university course): CMake, teamwork through Git, modern C++.

## Methods

| Author | Method |
|---|---|
| Anna Protsyk | golden-section search (`student_a.cpp`) |
| Uliana Sydorenko | bisection / dichotomy (`student_b.cpp`) |

**Input:** function f(x), interval [a, b], precision ε.
**Output:** the extremum point, the function value there, number of iterations.

## Build and run

```bash
cmake -S . -B build
cmake --build build
./build/Debug/Lab1App.exe
```
