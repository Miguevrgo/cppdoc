---
symbol: std::chrono::system_clock
header: <chrono>
since: C++11
---

Clock representing system wall time.

## Definition

```cpp
class system_clock;
```

The clock may jump when the system time is adjusted.

## Examples

```cpp
#include <chrono>
#include <print>

using namespace std::chrono;

auto now = system_clock::now();
auto midnight = floor<days>(now);
auto elapsed = duration_cast<minutes>(now - midnight);

std::println("{} minutes since midnight UTC", elapsed.count());
```
