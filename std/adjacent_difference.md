---
symbol: std::adjacent_difference
header: <numeric>
since: C++98
---

Computes differences between consecutive elements.

## Usage

```cpp
template<class InputIt, class OutputIt>
OutputIt adjacent_difference(InputIt first, InputIt last, OutputIt out);
```

Copies the first element and then writes each element minus its predecessor.

## Time complexity

Linear in the number of elements.

## Examples

```cpp
#include <cassert>
#include <numeric>
#include <vector>

std::vector<int> v{1, 2, 3, 4};
std::vector<int> out(v.size());
std::adjacent_difference(v.begin(), v.end(), out.begin());
assert((out == std::vector<int>{1, 1, 1, 1}));
```
