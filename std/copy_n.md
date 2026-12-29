---
symbol: std::copy_n
header: <algorithm>
since: C++11
---

Copies `count` elements from `first` to `d_first`.

## Usage

```cpp
template<class InputIt, class Size, class OutputIt>
OutputIt copy_n(InputIt first, Size count, OutputIt d_first);
```

Returns an iterator past the last element written. The destination must have room for the copied elements.

## Time complexity

Linear in `count`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> src{1, 2, 3, 4};
std::vector<int> dst(2);

std::copy_n(src.begin(), dst.size(), dst.begin());
assert((dst == std::vector<int>{1, 2}));
```
