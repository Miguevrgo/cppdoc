---
symbol: std::atomic::exchange
header: <atomic>
since: C++11
---

Atomically replaces the value and returns its previous value.

## Usage

```cpp
T exchange(T desired, std::memory_order order = std::memory_order_seq_cst) noexcept;
```

The read and write form a single read-modify-write operation.

## Examples

```cpp
#include <atomic>
#include <cassert>

std::atomic<int> n{3};
int old = n.exchange(42);
assert(old == 3);
assert(n.load() == 42);
```
