---
symbol: std::vector::rend
header: <vector>
since: C++98
---

Returns a reverse iterator past the first element.

## Usage

```cpp
reverse_iterator rend() noexcept;
const_reverse_iterator rend() const noexcept;
```

The returned iterator must not be dereferenced.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3};

std::vector<int> reversed(v.rbegin(), v.rend());
assert((reversed == std::vector<int>{3, 2, 1}));
```
