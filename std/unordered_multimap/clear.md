---
symbol: std::unordered_multimap::clear
header: <unordered_map>
since: C++11
---

Erases all elements.

## Usage

```cpp
void clear() noexcept;
```

Invalidates all references and iterators to erased elements.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_multimap<int, int> v{{1, 10}, {1, 11}, {3, 30}};
v.clear();
assert(v.empty());
```
