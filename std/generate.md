---
symbol: std::generate
header: <algorithm>
since: C++98
---

Fills a range with values returned by a function.

## Usage

```cpp
template<class ForwardIt, class Generator>
void generate(ForwardIt first, ForwardIt last, Generator g);
```

Calls `g()` once for each element in `[first, last)` and assigns the result to that element.

## Time complexity

Linear in the distance between `first` and `last`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v(4);
int n = 0;

std::generate(v.begin(), v.end(), [&n] { return n += 2; });
assert((v == std::vector<int>{2, 4, 6, 8}));
```
