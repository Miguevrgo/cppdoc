---
symbol: std::countr_one
header: <bit>
since: C++20
---

Counts consecutive one bits from the least significant end.

## Usage

```cpp
template<class T>
constexpr int countr_one(T x) noexcept;
```

Participates in overload resolution for unsigned integer types.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>

assert(std::countr_one(0b10111u) == 3);
```
