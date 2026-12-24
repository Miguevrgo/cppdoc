---
symbol: std::uint8_t
header: <cstdint>
since: C++11
---

Unsigned integer type with exactly 8 bits.

## Definition

```cpp
using uint8_t = /* unsigned 8-bit integer type */;
```

Available only when the implementation provides a matching type without padding bits.

## Examples

```cpp
#include <cassert>
#include <climits>
#include <cstdint>

std::uint8_t n = 42;
assert(n == 42);
static_assert(sizeof(n) * CHAR_BIT == 8);
```
