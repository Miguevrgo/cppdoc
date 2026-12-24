---
symbol: std::chrono::hours
header: <chrono>
since: C++11
---

Duration measured in hours.

## Definition

```cpp
using hours = std::chrono::duration</* signed integer type */, std::ratio<3600>>;
```

The `count()` member returns the number of ticks in this unit.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto elapsed = minutes{155};
auto whole = duration_cast<hours>(elapsed);

assert(whole.count() == 2);
assert(elapsed - whole == minutes{35});
```
