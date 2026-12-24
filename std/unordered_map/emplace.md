---
symbol: std::unordered_map::emplace
header: <unordered_map>
since: C++11
---

Constructs and inserts an element in place.

## Usage

```cpp
template<class... Args>
std::pair<iterator, bool> emplace(Args&&... args);
```

Returns an iterator to the new or existing element and a flag indicating whether insertion took place.

## Time complexity

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, int> v{{1, 10}, {3, 30}};
auto [it, inserted] = v.emplace(2, 20);
assert(inserted);
assert(it->second == 20);
```
