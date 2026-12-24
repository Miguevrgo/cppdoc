---
symbol: std::uint16_t
header: <cstdint>
since: C++11
---

Unsigned integer type with exactly 16 bits.

## Definition

```cpp
using uint16_t = /* unsigned 16-bit integer type */;
```

Available only when the implementation provides a matching type without padding bits.

## Examples

```cpp
#include <cassert>
#include <climits>
#include <cstdint>

std::uint16_t n = 42;
assert(n == 42);
static_assert(sizeof(n) * CHAR_BIT == 16);
```
