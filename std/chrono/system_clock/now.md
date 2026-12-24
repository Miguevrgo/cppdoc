---
symbol: std::chrono::system_clock::now
header: <chrono>
since: C++11
---

Returns the current time point of `system_clock`.

## Usage

```cpp
static time_point now() noexcept;
```

The clock may jump when the system time is adjusted.

## Examples

```cpp
#include <chrono>
#include <print>

using namespace std::chrono;

auto now = system_clock::now();
auto elapsed = duration_cast<seconds>(now.time_since_epoch());

std::println("{} seconds since the Unix epoch", elapsed.count());
```
