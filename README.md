# Problem Solving in C++

A collection of standalone competitive programming solutions from Codeforces, URI and UVA. Each problem lives in its own folder, so readers can focus on one solution and its input format at a time.

## Explore

- [Tell me the frequencies](10062%20-%20Tell%20me%20the%20frequencies/main.cpp)
- [Product](10106%20-%20Product/main.cpp)
- [Light, more light](10110%20-%20Light%2C%20more%20light/main.cpp)
- [Zeros and Ones](10324%20-%20Zeros%20and%20Ones/main.cpp)

## Run one solution

Install a C++ compiler with GNU standard-library headers; several solutions use `bits/stdc++.h`. From the repository root:

```bash
g++ -std=c++17 "10110 - Light, more light/main.cpp" -o light
./light
```

Supply the input expected by that problem. Compile each `main.cpp` separately; this repository is a solution archive rather than a single application.

## Example

This repository's **Light, more light** implementation reads a test count first, followed by that many integers (which differs from the original judge's sentinel-style format):

```text
3
1
2
4
```

The expected answers are `yes`, `no`, and `yes`. These examples are derived from the solution, not a recorded test run. Consult the corresponding judge statement for full constraints and input/output requirements.

## Repository notes

Historical Code::Blocks project files and build folders are included in some directories. Build from the source file rather than relying on an old checked-in executable. There is no application UI or screenshot gallery for these console solutions.
