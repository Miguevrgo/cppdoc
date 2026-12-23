---
symbol: std::atomic::fetch_or
header: <atomic>
since: C++11
---

Atomically applies bitwise OR.

## Usage

```cpp
T fetch_or(T arg, std::memory_order order = std::memory_order_seq_cst) noexcept;
```

Stores `old | arg` and returns `old`. Available for integral specializations other than `bool`.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int old = n.fetch_or(4);
assert(old == 3);
assert(n.load() == 7);
```
