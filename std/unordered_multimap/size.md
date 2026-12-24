---
symbol: std::unordered_multimap::size
header: <unordered_map>
since: C++11
---

Returns the number of elements.

## Usage

```cpp
size_type size() const noexcept;
```

Each occurrence of a key counts separately.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
assert(v.size() == 3);
v.erase(1);
assert(v.size() == 1);
```
