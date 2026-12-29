---
symbol: std::vector::end
header: <vector>
since: C++98
---

Returns an iterator past the last element.

## Usage

```cpp
iterator end() noexcept;
const_iterator end() const noexcept;
```

The returned iterator must not be dereferenced.

## Time complexity

O(1)

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3};

auto it = std::find(v.begin(), v.end(), 4);
assert(it == v.end());
```
