---
symbol: std::byteswap
header: <bit>
since: C++23
---

Reverses the order of bytes in an integer.

## Usage

```cpp
template<class T>
constexpr T byteswap(T x) noexcept;
```

The integer type must have no padding bits.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>
#include <cstdint>

std::uint32_t x = 0x12345678;
assert(std::byteswap(x) == 0x78563412);
```
