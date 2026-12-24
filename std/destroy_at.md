---
symbol: std::destroy_at
header: <memory>
since: C++17
---

Ends the lifetime of the pointed-to object.

## Usage

```cpp
template<class T>
constexpr void destroy_at(T* location);
```

The underlying storage remains allocated.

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
