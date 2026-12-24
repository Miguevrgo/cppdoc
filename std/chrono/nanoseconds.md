---
symbol: std::chrono::nanoseconds
header: <chrono>
since: C++11
---

Duration measured in nanoseconds.

## Definition

```cpp
using nanoseconds = std::chrono::duration</* signed integer type */, std::ratio<1, 1000000000>>;
```

The `count()` member returns the number of ticks in this unit.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto frame_time = duration_cast<nanoseconds>(seconds{1}) / 60;

assert(frame_time.count() == 16'666'666); // 60 frames per second
```
