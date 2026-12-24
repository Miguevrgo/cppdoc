---
symbol: std::adjacent_find
header: <algorithm>
since: C++98
---

Finds the first pair of consecutive equal elements.

## Usage

```cpp
template<class ForwardIt>
ForwardIt adjacent_find(ForwardIt first, ForwardIt last);
template<class ForwardIt, class Pred>
ForwardIt adjacent_find(ForwardIt first, ForwardIt last, Pred pred);
```

Returns the first iterator in the matching pair, or `last` if no pair matches.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 2, 3};
auto it = std::adjacent_find(v.begin(), v.end());
assert(it == v.begin() + 1);
```
