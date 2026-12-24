---
symbol: std::adopt_lock
header: <mutex>
since: C++11
---

Transfers responsibility for an already held lock to a guard.

## Usage

```cpp
inline constexpr std::adopt_lock_t adopt_lock{};
```

The calling thread must already own the mutex.

## Examples

```cpp
#include <cassert>
#include <mutex>

std::mutex m;
m.lock();
std::unique_lock lock(m, std::adopt_lock);
assert(lock.owns_lock());
```
