---
symbol: std::atomic::load
header: <atomic>
since: C++11
---

Reads the current value atomically.

## Usage

```cpp
T load(std::memory_order order = std::memory_order_seq_cst) const noexcept;
```

The order must be relaxed, consume, acquire or sequentially consistent.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int value = n.load();
assert(value == 3);
```
