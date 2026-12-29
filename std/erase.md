---
symbol: std::erase
header: <vector>
since: C++20
---

Erases all elements equal to `value`.

## Usage

```cpp
template<class T, class Alloc, class U>
constexpr typename std::vector<T, Alloc>::size_type
    erase(std::vector<T, Alloc>& v, const U& value);
```

Returns the number of elements erased. Also available for `std::string`, `std::deque`, `std::list` and `std::forward_list`.

## Time complexity

Linear in the size of the vector.

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 0, 2, 0, 3};

auto removed = std::erase(v, 0);
assert(removed == 2);
assert((v == std::vector<int>{1, 2, 3}));
```
