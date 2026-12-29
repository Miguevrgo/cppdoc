---
symbol: std::unordered_set::insert
header: <unordered_set>
since: C++11
---

Inserts a value if it is not already in the set.

## Usage

```cpp
std::pair<iterator, bool> insert(const value_type& value);
std::pair<iterator, bool> insert(value_type&& value);
```

Returns an iterator to the new or existing element and a flag indicating whether insertion took place.

## Time complexity

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_set>

std::unordered_set<int> ids{1, 2};

auto [it, inserted] = ids.insert(3);
assert(inserted && *it == 3);

auto duplicate = ids.insert(3);
assert(!duplicate.second);
```
