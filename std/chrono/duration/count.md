---
symbol: std::chrono::duration::count
header: <chrono>
since: C++11
---

Returns the stored number of ticks.

## Usage

```cpp
constexpr rep count() const;
```

The tick length is specified by the duration type.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto elapsed = seconds{2} + milliseconds{250};
assert(elapsed.count() == 2250); // milliseconds

duration<double> in_seconds = elapsed;
assert(in_seconds.count() == 2.25);
```
