---
symbol: std::chrono::seconds
header: <chrono>
since: C++11
---

Duration measured in seconds.

## Definition

```cpp
using seconds = std::chrono::duration</* signed integer type */, std::ratio<1, 1>>;
```

The `count()` member returns the number of ticks in this unit.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto total = minutes{3} + seconds{20};
auto paused = seconds{15};

seconds active = total - paused;
assert(active.count() == 185);
```
