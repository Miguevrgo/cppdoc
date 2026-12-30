---
symbol: std::unordered_map::erase
header: <unordered_map>
since: C++11
---

Removes an element by key or iterator, or a range of elements.

## Usage

```cpp
size_type erase(const Key& key); (1)
iterator erase(const_iterator pos); (2)
iterator erase(const_iterator first, const_iterator last); (3)
```

1. Returns the number of elements removed, either `0` or `1`.
2. Removes the element at `pos`.
3. Removes the elements in `[first, last)`.

(2, 3) return an iterator to the next element, or `end()`.

## Time complexity

O(1) on average for a single element, linear in the range length for (3). O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, char> m{{1, 'a'}, {2, 'b'}};

auto removed = m.erase(1);
assert(removed == 1);
assert(m.size() == 1);
assert(m.find(1) == m.end());
```
