---
symbol: std::replace_if
header: <algorithm>
since: C++98
---

Replaces each element that satisfies `p` with `new_value`.

## Usage

```cpp
template<class ForwardIt, class UnaryPred, class T>
void replace_if(ForwardIt first, ForwardIt last,
                UnaryPred p, const T& new_value);
```

Modifies the elements in `[first, last)` in place.

## Time complexity

Linear in the distance between `first` and `last`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{2, -1, 4, -5};

std::replace_if(v.begin(), v.end(), [](int n) { return n < 0; }, 0);
assert((v == std::vector<int>{2, 0, 4, 0}));
```
