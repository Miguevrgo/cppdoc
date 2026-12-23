---
symbol: std::atomic::notify_one
header: <atomic>
since: C++20
---

Unblocks at least one eligible waiting thread if any exist.

## Usage

```cpp
void notify_one() noexcept;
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
    ready.notify_one();
});

ready.wait(false);
assert(ready.load());
```
