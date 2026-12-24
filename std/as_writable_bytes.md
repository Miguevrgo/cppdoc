---
symbol: std::as_writable_bytes
header: <span>
since: C++20
---

Views the object representation of a span as writable bytes.

## Usage

```cpp
template<class T, std::size_t N>
auto as_writable_bytes(std::span<T, N> s) noexcept;
```

The new span shares the original storage. Its length is the original size in bytes. The element type must be non-const.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <cstddef>
#include <span>

unsigned char data[]{1, 2, 3};
auto bytes = std::as_writable_bytes(std::span{data});
assert(bytes.size() == sizeof(data));
bytes[0] = std::byte{42};
assert(data[0] == 42);
```
