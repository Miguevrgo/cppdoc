---
symbol: std::chrono::milliseconds
header: <chrono>
since: C++11
---

Duration measured in milliseconds.

## Definition

```cpp
using milliseconds = std::chrono::duration</* signed integer type */, std::ratio<1, 1000>>;
```

The `count()` member returns the number of ticks in this unit.

## Examples

```cpp
#include <chrono>
#include <print>
#include <thread>

using namespace std::chrono;

auto start = steady_clock::now();
std::this_thread::sleep_for(milliseconds{10});
auto elapsed = duration_cast<milliseconds>(steady_clock::now() - start);

std::println("Elapsed: {} ms", elapsed.count());
```
