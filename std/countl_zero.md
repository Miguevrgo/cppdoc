---
symbol: std::countl_zero
header: <bit>
since: C++20
---

Counts consecutive zero bits from the most significant end.

## Usage

```cpp
template<class T>
constexpr int countl_zero(T x) noexcept;
```

Participates in overload resolution for unsigned integer types.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>
#include <cstdint>

assert(std::countl_zero(std::uint8_t{0b00101000}) == 2);
```
