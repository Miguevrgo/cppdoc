---
symbol: std::atomic::compare_exchange_weak
header: <atomic>
since: C++11
---

Atomically compares the value with `expected` and replaces it on success.

## Usage

```cpp
bool compare_exchange_weak(T& expected, T desired,
                           std::memory_order order = std::memory_order_seq_cst) noexcept;
bool compare_exchange_weak(T& expected, T desired,
                           std::memory_order success, std::memory_order failure) noexcept;
```

On success, stores `desired` and returns `true`. On failure, updates `expected` with the observed value and returns `false`. The weak form can fail spuriously and is usually called in a loop.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int old = n.load();
while (!n.compare_exchange_weak(old, old + 1)) {
    // Retry with the updated value of old.
}
assert(n.load() == 4);
```
