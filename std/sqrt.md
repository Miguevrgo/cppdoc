---
symbol: std::sqrt
header: <cmath>
since: C++98
---

Returns the square root of `x`.

## Usage

```cpp
float sqrt(float x);
double sqrt(double x);
long double sqrt(long double x);
```

A negative argument causes a domain error.

## Examples

```cpp
#include <cassert>
#include <cmath>

double area = 49.0;
assert(std::sqrt(area) == 7.0);
assert(std::sqrt(0.25) == 0.5);
```
