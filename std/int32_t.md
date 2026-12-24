---
symbol: std::int32_t
header: <cstdint>
since: C++11
---

Signed integer type with exactly 32 bits.

## Definition

```cpp
using int32_t = /* signed 32-bit integer type */;
```

Available only when the implementation provides a matching type without padding bits.

## Examples

```cpp
#include <cassert>
#include <climits>
#include <cstdint>

std::int32_t n = -42;
assert(n == -42);
static_assert(sizeof(n) * CHAR_BIT == 32);
```
