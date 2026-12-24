---
symbol: std::chrono::minutes
header: <chrono>
since: C++11
---

Duration measured in minutes.

## Definition

```cpp
using minutes = std::chrono::duration</* signed integer type */, std::ratio<60>>;
```

The `count()` member returns the number of ticks in this unit.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto departure = hours{9} + minutes{45};
auto arrival = hours{11} + minutes{10};

minutes travel = arrival - departure;
assert(travel.count() == 85);
```
