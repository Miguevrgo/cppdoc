---
symbol: std::unordered_multimap::max_bucket_count
header: <unordered_map>
since: C++11
---

Returns the maximum number of buckets.

## Usage

```cpp
size_type max_bucket_count() const noexcept;
```

This upper bound depends on the implementation.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
assert(v.bucket_count() <= v.max_bucket_count());
```
