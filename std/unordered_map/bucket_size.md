---
symbol: std::unordered_map::bucket_size
header: <unordered_map>
since: C++11
---

Counts the elements in bucket `n`.

## Usage

```cpp
size_type bucket_size(size_type n) const;
```

The index must be smaller than `bucket_count()`. Different keys can share a bucket.

## Time complexity

Linear in the number of elements in the bucket.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, int> v{{1, 10}, {3, 30}};
auto i = v.bucket(1);
assert(v.bucket_size(i) >= 1);
```
