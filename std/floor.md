---
symbol: std::floor
header: <cmath>
since: C++98
---

Returns the largest integer less than or equal to `x`.

## Usage

```cpp
float floor(float x);
double floor(double x);
long double floor(long double x);
```

Rounds towards negative infinity and returns a floating-point value.

## Examples

```cpp
#include <cassert>
#include <cmath>

assert(std::floor(2.9) == 2.0);
assert(std::floor(-2.1) == -3.0);
```
