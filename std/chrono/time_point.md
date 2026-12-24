---
symbol: std::chrono::time_point
header: <chrono>
since: C++11
---

Represents an instant relative to the epoch of a clock.

## Definition

```cpp
template<class Clock, class Duration = typename Clock::duration>
class time_point;
```

Subtract two time points from the same clock to obtain a duration.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

time_point<steady_clock> start = steady_clock::now();
auto deadline = start + seconds{2};
auto finished = start + milliseconds{750};

auto remaining = deadline - finished;
assert(remaining == milliseconds{1250});
```
