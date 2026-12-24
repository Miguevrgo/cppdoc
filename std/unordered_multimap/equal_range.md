---
symbol: std::unordered_multimap::equal_range
header: <unordered_map>
since: C++11
---

Returns the range of elements with a key equivalent to `key`.

## Usage

```cpp
std::pair<iterator, iterator> equal_range(const key_type& key);
std::pair<const_iterator, const_iterator> equal_range(const key_type& key) const;
```

The range `[first, last)` is empty if the key is absent. Equivalent keys are adjacent even in an unordered container.

## Time complexity

O(count(key)) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <iterator>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
auto [first, last] = v.equal_range(1);
assert(std::distance(first, last) == 2);
```
