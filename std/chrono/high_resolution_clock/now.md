---
symbol: std::chrono::high_resolution_clock::now
header: <chrono>
since: C++11
---

Returns the current time point of `high_resolution_clock`.

## Usage

```cpp
static time_point now() noexcept;
```

This can be an alias of another clock. Check `is_steady` before relying on monotonicity.

## Examples

```cpp
#include <chrono>
#include <numeric>
#include <print>
#include <vector>

using namespace std::chrono;

std::vector<int> values(10'000, 1);

auto start = high_resolution_clock::now();
int sum = std::accumulate(values.begin(), values.end(), 0);
duration<double, std::micro> elapsed = high_resolution_clock::now() - start;

std::println("Sum = {}, elapsed = {:.2f} us", sum, elapsed.count());
```
