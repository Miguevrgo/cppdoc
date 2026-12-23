---
symbol: std::atomic::notify_all
header: <atomic>
since: C++20
---

Unblocks all eligible threads waiting on this object.

## Usage

```cpp
void notify_all() noexcept;
```

Change the value before notifying. A waiter checks the value again before returning.

## Examples

```cpp
#include <atomic>
#include <cassert>
#include <thread>

std::atomic<bool> ready{false};
std::jthread worker([&] {
    ready.store(true);
    ready.notify_all();
});

ready.wait(false);
assert(ready.load());
```
