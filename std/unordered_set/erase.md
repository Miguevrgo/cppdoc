---
symbol: std::unordered_set::erase
header: <unordered_set>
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
#include <unordered_set>

std::unordered_set<int> ids{1, 2, 3};

auto removed = ids.erase(2);
assert(removed == 1);
assert(ids.find(2) == ids.end());
```
