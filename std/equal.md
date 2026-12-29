---
symbol: std::equal
header: <algorithm>
since: C++98
---

Checks if two ranges contain equal elements in the same order.

## Usage

```cpp
template<class InputIt1, class InputIt2>
bool equal(InputIt1 first1, InputIt1 last1, InputIt2 first2); (1)

template<class InputIt1, class InputIt2>
bool equal(InputIt1 first1, InputIt1 last1,
           InputIt2 first2, InputIt2 last2); (2) [C++14]
```

1. The second range must have at least as many elements as the first.
2. Returns `false` if the ranges have different lengths.

Both overloads accept a binary predicate as the last argument.

## Time complexity

Linear in the number of elements compared.

## Examples

```cpp
#include <algorithm>
#include <array>
#include <cassert>
#include <vector>

std::vector<int> a{1, 2, 3};
std::array<int, 3> b{1, 2, 3};

assert(std::equal(a.begin(), a.end(), b.begin(), b.end()));
a.push_back(4);
assert(!std::equal(a.begin(), a.end(), b.begin(), b.end()));
```
