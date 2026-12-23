---
symbol: std::atomic::is_lock_free
header: <atomic>
since: C++11
---

Checks whether operations on this atomic object are lock-free.

## Usage

```cpp
bool is_lock_free() const noexcept;
```

The result depends on the type and implementation. `is_always_lock_free` provides a compile-time guarantee when true.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
if constexpr (std::atomic<int>::is_always_lock_free) {
    assert(n.is_lock_free());
}
```
