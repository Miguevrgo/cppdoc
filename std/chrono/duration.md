---
symbol: std::chrono::duration
header: <chrono>
since: C++11
---

Represents a time interval as a number of ticks.

## Definition

```cpp
template<class Rep, class Period = std::ratio<1>>
class duration;
```

`Rep` stores the count. `Period` gives the length of one tick in seconds.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto start = milliseconds{250};
auto finish = milliseconds{1750};
duration<double> elapsed = finish - start;

assert(elapsed.count() == 1.5); // seconds
```
