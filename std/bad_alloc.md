---
symbol: std::bad_alloc
header: <new>
since: C++98
---

Reports failure to allocate storage.

## Definition

```cpp
class bad_alloc : public std::exception;
```

Use `what()` to read the diagnostic message.

## Examples

```cpp
#include <cassert>
#include <new>

std::bad_alloc error;
assert(error.what() != nullptr);
```
