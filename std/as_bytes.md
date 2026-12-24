---
symbol: std::as_bytes
header: <span>
since: C++20
---

Views the object representation of a span as read-only bytes.

## Usage

```cpp
template<class T, std::size_t N>
auto as_bytes(std::span<T, N> s) noexcept;
```

The new span shares the original storage. Its length is the original size in bytes.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <cstddef>
#include <span>

unsigned char data[]{1, 2, 3};
auto bytes = std::as_bytes(std::span{data});
assert(bytes.size() == sizeof(data));
```
