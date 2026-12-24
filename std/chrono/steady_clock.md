---
symbol: std::chrono::steady_clock
header: <chrono>
since: C++11
---

Monotonic clock for measuring elapsed time.

## Definition

```cpp
class steady_clock;
```

Time points never go backwards. The epoch is unspecified.

## Examples

```cpp
#include <cassert>
#include <chrono>
#include <thread>

using namespace std::chrono;

auto start = steady_clock::now();
std::this_thread::sleep_for(milliseconds{5});
auto elapsed = steady_clock::now() - start;

assert(elapsed >= milliseconds{5});
```
