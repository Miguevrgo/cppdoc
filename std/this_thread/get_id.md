---
symbol: std::this_thread::get_id
header: <thread>
since: C++11
---

Returns the identifier of the calling thread.

## Usage

```cpp
std::thread::id get_id() noexcept;
```

The identifier is unique among running threads and may be reused after a thread finishes.

## Examples

```cpp
#include <cassert>
#include <thread>

auto main_id = std::this_thread::get_id();

std::thread worker([main_id] {
    assert(std::this_thread::get_id() != main_id);
});
worker.join();
```
