---
symbol: std::unordered_set::reserve
header: <unordered_set>
since: C++11
---

Reserves enough buckets for `count` elements.

## Usage

```cpp
void reserve(size_type count);
```

Uses the current `max_load_factor()` to determine the bucket count. Rehashing invalidates iterators but keeps references and pointers to elements valid.

## Time complexity

Linear in the size of the container on average, quadratic in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_set>

std::unordered_set<int> ids;
ids.reserve(100);

for (int i = 0; i < 100; ++i)
    ids.insert(i);

assert(ids.size() == 100);
```
