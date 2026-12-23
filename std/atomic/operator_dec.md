---
symbol: std::atomic::operator--
header: <atomic>
since: C++11
---

Atomically decrements the value.

## Usage

```cpp
T operator--() noexcept;
T operator--(int) noexcept;
```

The prefix form returns the new value. The postfix form returns the old value.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int old = n--;
int current = --n;
assert(old == 3);
assert(current == 1);
```
