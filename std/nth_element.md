---
symbol: std::nth_element
header: <algorithm>
since: C++98
---

Places the element at `nth` where it would be in a sorted range.

## Usage

```cpp
template<class RandomIt>
void nth_element(RandomIt first, RandomIt nth, RandomIt last);

template<class RandomIt, class Compare>
void nth_element(RandomIt first, RandomIt nth, RandomIt last, Compare comp);
```

No element before `nth` compares greater than an element at or after `nth`. Neither side needs to be sorted.

## Time complexity

Linear on average.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{7, 1, 5, 9, 3};

auto mid = v.begin() + v.size() / 2;
std::nth_element(v.begin(), mid, v.end());
assert(*mid == 5); // median
```
