---
symbol: std::is_sorted
header: <algorithm>
since: C++11
---

Checks if the elements in `[first, last)` are sorted.

## Usage

```cpp
template<class ForwardIt>
bool is_sorted(ForwardIt first, ForwardIt last);

template<class ForwardIt, class Compare>
bool is_sorted(ForwardIt first, ForwardIt last, Compare comp);
```

Checks for ascending order by default. Equal adjacent elements are allowed.

## Time complexity

Linear in the distance between `first` and `last`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <functional>
#include <vector>

std::vector<int> v{3, 2, 2, 1};

assert(!std::is_sorted(v.begin(), v.end()));
assert(std::is_sorted(v.begin(), v.end(), std::greater<>{}));
```
