---
symbol: std::chrono::high_resolution_clock
header: <chrono>
since: C++11
---

Clock with the shortest available tick period.

## Definition

```cpp
class high_resolution_clock;
```

This can be an alias of another clock. Check `is_steady` before relying on monotonicity.

## Examples

```cpp
#include <chrono>
#include <print>
#include <thread>

using namespace std::chrono;

auto start = high_resolution_clock::now();
std::this_thread::sleep_for(milliseconds{1});
auto elapsed = high_resolution_clock::now() - start;

std::println("Slept for {} us", duration_cast<microseconds>(elapsed).count());
```
