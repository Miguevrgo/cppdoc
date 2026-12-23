---
symbol: std::atomic::wait
header: <atomic>
since: C++20
---

Waits until the observed value differs from `old`.

## Usage

```cpp
void wait(T old, std::memory_order order = std::memory_order_seq_cst) const noexcept;
```

A temporary change back to `old` can go unnoticed.

## Examples

```cpp
#include <atomic>
#include <cassert>
#include <thread>

std::atomic<bool> ready{false};
std::jthread worker([&] {
    ready.store(true);
    ready.notify_one();
});

ready.wait(false);
assert(ready.load());
```
