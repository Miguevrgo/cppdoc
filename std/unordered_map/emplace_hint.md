---
symbol: std::unordered_map::emplace_hint
header: <unordered_map>
since: C++11
---

Constructs an element in place using a position hint.

## Usage

```cpp
template<class... Args>
iterator emplace_hint(const_iterator hint, Args&&... args);
```

The hint may be ignored. Returns an iterator to the inserted element or the existing element with the same key.

## Time complexity

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, int> v{{1, 10}, {3, 30}};
auto it = v.emplace_hint(v.find(3), 2, 20);
assert(it->second == 20);
```
