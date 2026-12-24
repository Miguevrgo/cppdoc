---
symbol: std::construct_at
header: <memory>
since: C++20
---

Constructs an object in previously allocated storage.

## Usage

```cpp
template<class T, class... Args>
constexpr T* construct_at(T* location, Args&&... args);
```

Returns the pointer to the constructed object.

## Examples

```cpp
#include <cassert>
#include <memory>

std::allocator<int> alloc;
int* p = alloc.allocate(1);
auto* value = std::construct_at(p, 42);
assert(*value == 42);
std::destroy_at(p);
alloc.deallocate(p, 1);
```
