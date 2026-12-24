---
symbol: std::unordered_multimap::count
header: <unordered_map>
since: C++11
---

Counts the elements with a key equivalent to `key`.

## Usage

```cpp
size_type count(const key_type& key) const;
```

Counts every matching entry, including duplicates.

## Time complexity

O(count(key)) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
assert(v.count(1) == 2);
assert(v.count(2) == 0);
```
