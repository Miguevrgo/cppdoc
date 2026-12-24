---
symbol: std::chrono::steady_clock::now
header: <chrono>
since: C++11
---

Returns the current time point of `steady_clock`.

## Usage

```cpp
static time_point now() noexcept;
```

Time points never go backwards. The epoch is unspecified.

## Examples

```cpp
#include <algorithm>
#include <chrono>
#include <print>
#include <vector>

using namespace std::chrono;

std::vector<int> values{4, 1, 3, 2};

auto start = steady_clock::now();
std::ranges::sort(values);
auto elapsed = steady_clock::now() - start;

std::println("Sort took {} ns", duration_cast<nanoseconds>(elapsed).count());
```
