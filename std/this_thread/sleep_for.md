---
symbol: std::this_thread::sleep_for
header: <thread>
since: C++11
---

Pauses the current thread for the given duration.

## Usage

```cpp
template<class Rep, class Period>
void sleep_for(const std::chrono::duration<Rep, Period>& duration);
```

The thread may resume later than requested due to scheduling.

## Examples

```cpp
#include <cassert>
#include <chrono>
#include <thread>

using namespace std::chrono_literals;
auto start = std::chrono::steady_clock::now();

std::this_thread::sleep_for(10ms);
assert(std::chrono::steady_clock::now() - start >= 10ms);
```
