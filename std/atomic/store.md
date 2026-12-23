---
symbol: std::atomic::store
header: <atomic>
since: C++11
---

Replaces the current value atomically.

## Usage

```cpp
void store(T desired, std::memory_order order = std::memory_order_seq_cst) noexcept;
```

The order must be relaxed, release or sequentially consistent.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
n.store(42);
assert(n.load() == 42);
```
