---
symbol: std::fill_n
header: <algorithm>
since: C++98
---

Assigns `value` to `count` elements starting at `first`.

## Usage

```cpp
template<class OutputIt, class Size, class T>
OutputIt fill_n(OutputIt first, Size count, const T& value);
```

Returns an iterator past the last element written. If `count <= 0`, returns `first`.

## Time complexity

Linear in `count`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3, 4};

std::fill_n(v.begin(), 2, 0);
assert((v == std::vector<int>{0, 0, 3, 4}));
```
