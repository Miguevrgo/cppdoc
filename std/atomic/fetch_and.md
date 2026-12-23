---
symbol: std::atomic::fetch_and
header: <atomic>
since: C++11
---

Atomically applies bitwise AND.

## Usage

```cpp
T fetch_and(T arg, std::memory_order order = std::memory_order_seq_cst) noexcept;
```

Stores `old & arg` and returns `old`. Available for integral specializations other than `bool`.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int old = n.fetch_and(2);
assert(old == 3);
assert(n.load() == 2);
```
