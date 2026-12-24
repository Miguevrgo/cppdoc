---
symbol: std::copy_backward
header: <algorithm>
since: C++98
---

Copies a range starting with its last element.

## Usage

```cpp
template<class BidirIt1, class BidirIt2>
BidirIt2 copy_backward(BidirIt1 first, BidirIt1 last, BidirIt2 dest_last);
```

Useful when shifting an overlapping range to the right. Returns the beginning of the destination.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3, 4};
auto first = std::copy_backward(v.begin(), v.end() - 1, v.end());
assert(first == v.begin() + 1);
assert(v[1] == 1 && v[3] == 3);
```
