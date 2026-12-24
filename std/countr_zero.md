---
symbol: std::countr_zero
header: <bit>
since: C++20
---

Counts consecutive zero bits from the least significant end.

## Usage

```cpp
template<class T>
constexpr int countr_zero(T x) noexcept;
```

Participates in overload resolution for unsigned integer types.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>

assert(std::countr_zero(0b10100u) == 2);
```
