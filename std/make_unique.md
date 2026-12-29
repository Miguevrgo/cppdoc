---
symbol: std::make_unique
header: <memory>
since: C++14
---

Creates an object owned by a `std::unique_ptr`.

## Usage

```cpp
template<class T, class... Args>
std::unique_ptr<T> make_unique(Args&&... args); (1)

template<class T>
std::unique_ptr<T> make_unique(std::size_t size); (2)
```

1. Forwards `args` to the constructor of `T`.
2. For an array of unknown bound, value-initializes `size` elements.

## Examples

```cpp
#include <cassert>
#include <memory>
#include <string>

auto name = std::make_unique<std::string>(3, 'a');
assert(*name == "aaa");

auto values = std::make_unique<int[]>(4);
assert(values[0] == 0);
```
