---
symbol: std::partial_sort
header: <algorithm>
since: C++98
---

Sorts the smallest elements into `[first, middle)`.

## Usage

```cpp
template<class RandomIt>
void partial_sort(RandomIt first, RandomIt middle, RandomIt last);

template<class RandomIt, class Compare>
void partial_sort(RandomIt first, RandomIt middle, RandomIt last, Compare comp);
```

The remaining elements in `[middle, last)` are left in unspecified order. Use `std::greater<>{}` to get the largest elements first.

## Time complexity

Approximately `N log M` comparisons, where `N = last - first` and `M = middle - first`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <functional>
#include <vector>

std::vector<int> scores{7, 1, 5, 9, 3};

std::partial_sort(scores.begin(), scores.begin() + 2, scores.end(), std::greater<>{});
assert(scores[0] == 9);
assert(scores[1] == 7);
```
