---
symbol: std::round
header: <cmath>
since: C++11
---

Rounds `x` to the nearest integer.

## Usage

```cpp
float round(float x);
double round(double x);
long double round(long double x);
```

Halfway cases are rounded away from zero. The result is a floating-point value.

## Examples

```cpp
#include <cassert>
#include <cmath>

assert(std::round(2.4) == 2.0);
assert(std::round(2.5) == 3.0);
assert(std::round(-2.5) == -3.0);
```
