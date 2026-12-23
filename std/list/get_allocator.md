---
symbol: std::list::get_allocator
header: <list>
since: C++98
---

Returns a copy of the allocator.

## Usage

```cpp
allocator_type get_allocator() const noexcept;
```

The list uses this allocator to obtain storage for its elements.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto alloc = v.get_allocator();
std::list<int> other(alloc);
assert(other.get_allocator() == alloc);
```
