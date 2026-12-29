---
symbol: std::erase_if
header: <vector>
since: C++20
---

Erases all elements that satisfy `p`.

## Usage

```cpp
template<class T, class Alloc, class Pred>
constexpr typename std::vector<T, Alloc>::size_type
    erase_if(std::vector<T, Alloc>& v, Pred p);
```

Returns the number of elements erased. Overloads for other containers are declared in their respective headers.

## Time complexity

Linear in the size of the vector.

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, -2, 3, -4};

auto removed = std::erase_if(v, [](int n) { return n < 0; });
assert(removed == 2);
assert((v == std::vector<int>{1, 3}));
```
