---
symbol: std::unordered_multimap::bucket
header: <unordered_map>
since: C++11
---

Returns the index of the bucket for `key`.

## Usage

```cpp
size_type bucket(const key_type& key) const;
```

Equivalent keys always belong to the same bucket. Rehashing can change the index.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
auto i = v.bucket(1);
assert(i < v.bucket_count());
assert(v.bucket_size(i) >= 2);
```
