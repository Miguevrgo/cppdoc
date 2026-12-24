---
symbol: std::chrono::duration_cast
header: <chrono>
since: C++11
---

Converts a duration to a different unit or representation.

## Usage

```cpp
template<class ToDuration, class Rep, class Period>
constexpr ToDuration duration_cast(const std::chrono::duration<Rep, Period>& d);
```

Conversion to a coarser integral unit truncates towards zero.

## Examples

```cpp
#include <cassert>
#include <chrono>

using namespace std::chrono;

auto elapsed = milliseconds{2750};
auto whole = duration_cast<seconds>(elapsed);
auto remainder = elapsed - whole;

assert(whole.count() == 2);
assert(remainder.count() == 750);
```
