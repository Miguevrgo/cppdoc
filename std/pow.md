---
symbol: std::pow
header: <cmath>
since: C++98
---

Raises `base` to the power of `exp`.

## Usage

```cpp
float pow(float base, float exp);
double pow(double base, double exp);
long double pow(long double base, long double exp);
```

For integer arguments, the result is a floating-point value.

## Examples

```cpp
#include <cassert>
#include <cmath>

assert(std::pow(2, 10) == 1024.0);
assert(std::pow(2.0, -3) == 0.125);
```
