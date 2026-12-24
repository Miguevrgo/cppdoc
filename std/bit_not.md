---
symbol: std::bit_not
header: <functional>
since: C++11
---

Function object that evaluates `~x`.

## Definition

```cpp
template<class T = void>
struct bit_not;
```

The `void` specialization deduces the operand type.

## Examples

```cpp
#include <cassert>
#include <functional>

std::bit_not<> op;
assert(op(3) == ~3);
```
