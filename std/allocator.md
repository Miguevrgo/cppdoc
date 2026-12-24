---
symbol: std::allocator
header: <memory>
since: C++98
---

Default allocator for standard containers.

## Definition

```cpp
template<class T>
class allocator;
```

Allocation provides storage. Construction and destruction manage the lifetime of objects in it.

## Examples

```cpp
#include <cassert>
#include <memory>

std::allocator<int> alloc;
int* p = alloc.allocate(1);
std::construct_at(p, 42);
assert(*p == 42);
std::destroy_at(p);
alloc.deallocate(p, 1);
```
