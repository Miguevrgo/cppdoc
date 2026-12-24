---
symbol: std::int64_t
header: <cstdint>
since: C++11
---

Signed integer type with exactly 64 bits.

## Definition

```cpp
using int64_t = /* signed 64-bit integer type */;
```

Available only when the implementation provides a matching type without padding bits.

## Examples

```cpp
#include <cassert>
#include <climits>
#include <cstdint>

std::int64_t n = -42;
assert(n == -42);
static_assert(sizeof(n) * CHAR_BIT == 64);
```
