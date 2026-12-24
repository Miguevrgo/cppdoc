---
symbol: std::unordered_multimap::max_load_factor
header: <unordered_map>
since: C++11
---

Reads or sets the target maximum number of elements per bucket.

## Usage

```cpp
float max_load_factor() const noexcept;
void max_load_factor(float z);
```

The hint `z` must be positive. Set it before `reserve` to control how many buckets are requested.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
v.max_load_factor(0.5f);
v.reserve(50);
assert(v.load_factor() <= v.max_load_factor());
```
