---
symbol: std::atomic::compare_exchange_strong
header: <atomic>
since: C++11
---

Atomically compares the value with `expected` and replaces it on success.

## Usage

```cpp
bool compare_exchange_strong(T& expected, T desired,
                           std::memory_order order = std::memory_order_seq_cst) noexcept;
bool compare_exchange_strong(T& expected, T desired,
                           std::memory_order success, std::memory_order failure) noexcept;
```

On success, stores `desired` and returns `true`. On failure, updates `expected` with the observed value and returns `false`. The strong form does not fail spuriously.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int expected = 0;
bool changed = n.compare_exchange_strong(expected, 42);
assert(!changed && expected == 3);
changed = n.compare_exchange_strong(expected, 42);
assert(changed && n.load() == 42);
```
