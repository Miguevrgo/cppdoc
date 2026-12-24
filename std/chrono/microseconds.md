---
symbol: std::chrono::microseconds
header: <chrono>
since: C++11
---

Duration measured in microseconds.

## Definition

```cpp
using microseconds = std::chrono::duration</* signed integer type */, std::ratio<1, 1000000>>;
```

The `count()` member returns the number of ticks in this unit.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto batch = milliseconds{15};
auto per_request = duration_cast<microseconds>(batch) / 100;

assert(per_request.count() == 150);
```
