---
symbol: std::equal_range
header: <algorithm>
since: C++98
---

Returns the range of elements equivalent to `value`.

## Usage

```cpp
template<class ForwardIt, class T>
std::pair<ForwardIt, ForwardIt> equal_range(ForwardIt first, ForwardIt last,
                                            const T& value);

template<class ForwardIt, class T, class Compare>
std::pair<ForwardIt, ForwardIt> equal_range(ForwardIt first, ForwardIt last,
                                            const T& value, Compare comp);
```

For a sorted range, returns the pair of iterators given by `std::lower_bound` and `std::upper_bound`. If there is no match, the two iterators are equal.

## Time complexity

O(log N) comparisons. Without random access iterators, the number of iterator increments can be linear.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 2, 2, 3};

auto [first, last] = std::equal_range(v.begin(), v.end(), 2);
assert(first == v.begin() + 1);
assert(last - first == 3);
```
