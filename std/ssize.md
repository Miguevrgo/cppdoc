---
symbol: std::ssize
header: <iterator>
since: C++20
---

Returns the size of a container or array as a signed integer.

## Usage

```cpp
template<class C>
constexpr auto ssize(const C& c);

template<class T, std::ptrdiff_t N>
constexpr std::ptrdiff_t ssize(const T (&array)[N]) noexcept;
```

Useful when subtracting sizes or counting backwards.

## Time complexity

O(1) for arrays.

## Examples

```cpp
#include <cassert>
#include <iterator>
#include <vector>

std::vector<int> a{1, 2};
std::vector<int> b{1, 2, 3};

assert(std::ssize(a) - std::ssize(b) == -1);
```
