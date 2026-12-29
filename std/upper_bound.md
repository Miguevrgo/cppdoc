---
symbol: std::upper_bound
header: <algorithm>
since: C++98
---

Returns an iterator to the first element greater than `value`.

## Usage

```cpp
template<class ForwardIt, class T>
ForwardIt upper_bound(ForwardIt first, ForwardIt last,
                      const T& value);

template<class ForwardIt, class T, class Compare>
ForwardIt upper_bound(ForwardIt first, ForwardIt last,
                      const T& value, Compare comp);
```

In a sorted range, returns the first iterator `it` for which `value < *it` or `comp(value, *it)` is true. Returns `last` if there is no such element.

## Time complexity

O(log N) comparisons. Without random access iterators, the number of iterator increments can be linear.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{10, 20, 20, 30};

auto it = std::upper_bound(v.begin(), v.end(), 20);
assert(it != v.end() && *it == 30);
assert(std::upper_bound(v.begin(), v.end(), 30) == v.end());
```
