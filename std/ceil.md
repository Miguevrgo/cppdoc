---
symbol: std::ceil
header: <cmath>
since: C++98
---

Returns the smallest integer greater than or equal to `x`.

## Usage

```cpp
float ceil(float x);
double ceil(double x);
long double ceil(long double x);
```

Rounds towards positive infinity and returns a floating-point value.

## Examples

```cpp
#include <cassert>
#include <cmath>

double pages = std::ceil(23.0 / 10.0);
assert(pages == 3.0);
assert(std::ceil(-2.9) == -2.0);
```
