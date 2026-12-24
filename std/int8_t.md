---
symbol: std::int8_t
header: <cstdint>
since: C++11
---

Signed integer type with exactly 8 bits.

## Definition

```cpp
using int8_t = /* signed 8-bit integer type */;
```

Available only when the implementation provides a matching type without padding bits.

## Examples

```cpp
#include <cassert>
#include <climits>
#include <cstdint>

std::int8_t n = -42;
assert(n == -42);
static_assert(sizeof(n) * CHAR_BIT == 8);
```
