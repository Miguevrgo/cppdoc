---
symbol: std::remove_if
header: <algorithm>
since: C++98
---

Moves the elements that do not satisfy `p` to the front of the range.

## Usage

```cpp
template<class ForwardIt, class UnaryPred>
ForwardIt remove_if(ForwardIt first, ForwardIt last, UnaryPred p);
```

Preserves their relative order and returns the new end. The container keeps its size until you call `erase`.

## Time complexity

Exactly `std::distance(first, last)` applications of `p`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{1, -2, 3, -4};

auto end = std::remove_if(v.begin(), v.end(), [](int n) { return n < 0; });
v.erase(end, v.end());

assert((v == std::vector<int>{1, 3}));
```
