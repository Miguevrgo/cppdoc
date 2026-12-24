---
symbol: std::countl_one
header: <bit>
since: C++20
---

Counts consecutive one bits from the most significant end.

## Usage

```cpp
template<class T>
constexpr int countl_one(T x) noexcept;
```

Participates in overload resolution for unsigned integer types.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>
#include <cstdint>

assert(std::countl_one(std::uint8_t{0b11101000}) == 3);
```
