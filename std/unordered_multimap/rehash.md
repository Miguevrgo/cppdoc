---
symbol: std::unordered_multimap::rehash
header: <unordered_map>
since: C++11
---

Requests at least `count` buckets.

## Usage

```cpp
void rehash(size_type count);
```

The new bucket count also accommodates the current size and maximum load factor. Rehashing invalidates iterators but preserves references and pointers to elements.

## Time complexity

Linear on average, quadratic in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
v.rehash(100);
assert(v.bucket_count() >= 100);
assert(v.contains(1));
```
