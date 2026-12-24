---
symbol: std::bit_or
header: <functional>
since: C++98
---

Function object that evaluates `a | b`.

## Definition

```cpp
template<class T = void>
struct bit_or;
```

Since C++14, the `void` specialization deduces the operand types from the call.

## Examples

```cpp
#include <cassert>
#include <functional>

std::bit_or<> op;
assert(op(6, 3) == 7);
```
