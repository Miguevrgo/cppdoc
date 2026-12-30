---
symbol: std::swap
header: <utility>
since: C++98
---

Exchanges the values of two objects.

## Usage

```cpp
template<class T>
void swap(T& a, T& b);

template<class T, std::size_t N>
void swap(T (&a)[N], T (&b)[N]); [C++11]
```

The generic overload uses moves since C++11. The array overload swaps corresponding elements.
Before C++11, `std::swap` was declared in `<algorithm>`.

## Time complexity

A constant number of moves for the generic overload, `N` swaps for arrays.

## Examples

```cpp
#include <cassert>
#include <utility>

int width = 640, height = 480;

std::swap(width, height);
assert(width == 480);
assert(height == 640);
```
