---
symbol: std::bit_width
header: <bit>
since: C++20
---

Counts the bits needed to represent an unsigned integer.

## Usage

```cpp
template<class T>
constexpr int bit_width(T x) noexcept;
```

Participates in overload resolution for unsigned integer types.

## Time complexity

O(1) for a fixed integer type.

## Examples

```cpp
#include <bit>
#include <cassert>

assert(std::bit_width(10u) == 4);
assert(std::bit_width(0u) == 0);
```
