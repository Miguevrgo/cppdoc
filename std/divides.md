---
symbol: std::divides
header: <functional>
since: C++98
---

Function object that evaluates `a / b`.

## Definition

```cpp
template<class T = void>
struct divides;
```

Since C++14, the `void` specialization deduces the operand types from the call.

## Examples

```cpp
#include <cassert>
#include <functional>

std::divides<> op;
assert(op(6, 2) == 3);
```
