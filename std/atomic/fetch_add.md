---
symbol: std::atomic::fetch_add
header: <atomic>
since: C++11
---

Atomically adds a value.

## Usage

```cpp
T fetch_add(T arg, std::memory_order order = std::memory_order_seq_cst) noexcept;
```

Stores `old + arg` and returns `old`. Pointer specializations take a `std::ptrdiff_t` offset.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int old = n.fetch_add(2);
assert(old == 3);
assert(n.load() == 5);
```
