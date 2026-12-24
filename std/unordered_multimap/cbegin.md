---
symbol: std::unordered_multimap::cbegin
header: <unordered_map>
since: C++11
---

Returns a constant iterator to the first element.

## Usage

```cpp
const_iterator cbegin() const noexcept;
const_local_iterator cbegin(size_type n) const;
```

If the unordered_multimap is empty, returns `cend()`. The iteration order is unspecified.

The overloads taking `n` iterate over bucket `n` only.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {2, 20}, {3, 30}};
auto it = v.cbegin();
assert(v.contains(it->first));
```
