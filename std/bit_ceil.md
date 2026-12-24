---
symbol: std::bit_ceil
header: <bit>
since: C++20
---

Returns the smallest power of two no smaller than the argument.

## Usage

```cpp
template<class T>
constexpr T bit_ceil(T x) noexcept;
```

Participates in overload resolution for unsigned integer types. The result must be representable in `T`.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>

assert(std::bit_ceil(10u) == 16u);
assert(std::bit_ceil(0u) == 1u);
```
