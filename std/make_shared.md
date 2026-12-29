---
symbol: std::make_shared
header: <memory>
since: C++11
---

Creates an object owned by a `std::shared_ptr`.

## Usage

```cpp
template<class T, class... Args>
std::shared_ptr<T> make_shared(Args&&... args);
```

Forwards `args` to the constructor of `T`. The object and its control block typically share a single allocation.

## Examples

```cpp
#include <cassert>
#include <memory>

auto a = std::make_shared<int>(42);
auto b = a;

*a = 7;
a.reset();
assert(*b == 7);
```
