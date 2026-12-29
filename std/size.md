---
symbol: std::size
header: <iterator>
since: C++17
---

Returns the number of elements in a container or a built-in array.

## Usage

```cpp
template<class C>
constexpr auto size(const C& c) -> decltype(c.size());

template<class T, std::size_t N>
constexpr std::size_t size(const T (&array)[N]) noexcept;
```

Returns `c.size()` for a container or `N` for an array.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>
#include <vector>

int values[]{10, 20, 30};
std::vector<int> v{1, 2};

assert(std::size(values) == 3);
assert(std::size(v) == 2);
assert(std::size("abc") == 4); // includes the null terminator
```
