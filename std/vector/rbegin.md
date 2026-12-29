---
symbol: std::vector::rbegin
header: <vector>
since: C++98
---

Returns a reverse iterator to the last element.

## Usage

```cpp
reverse_iterator rbegin() noexcept;
const_reverse_iterator rbegin() const noexcept;
```

Incrementing a reverse iterator moves towards the beginning of the vector.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 2, 3};

auto it = v.rbegin();
assert(*it == 3);
++it;
assert(*it == 2);
```
