---
symbol: std::unordered_multimap::max_size
header: <unordered_map>
since: C++11
---

Returns the maximum number of elements the container can hold.

## Usage

```cpp
size_type max_size() const noexcept;
```

The allocator and implementation determine this upper bound.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
assert(v.size() <= v.max_size());
```
