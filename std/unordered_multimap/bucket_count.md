---
symbol: std::unordered_multimap::bucket_count
header: <unordered_map>
since: C++11
---

Returns the number of buckets.

## Usage

```cpp
size_type bucket_count() const noexcept;
```

Empty buckets are included in the count.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
v.rehash(32);
assert(v.bucket_count() >= 32);
```
