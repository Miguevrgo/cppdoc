---
symbol: std::bit_floor
header: <bit>
since: C++20
---

Returns the largest power of two no greater than the argument.

## Usage

```cpp
template<class T>
constexpr T bit_floor(T x) noexcept;
```

Participates in overload resolution for unsigned integer types.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>

assert(std::bit_floor(10u) == 8u);
assert(std::bit_floor(0u) == 0u);
```
