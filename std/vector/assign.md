---
symbol: std::vector::assign
header: <vector>
since: C++98
---

Replaces the contents of the vector.

## Usage

```cpp
void assign(size_type count, const T& value); (1)
template<class InputIt>
void assign(InputIt first, InputIt last); (2)
void assign(std::initializer_list<T> ilist); (3) [C++11]
```

1. Assigns `count` copies of `value`.
2. Copies the elements in `[first, last)`.
3. Copies the elements in `ilist`.

Invalidates all iterators and references to the elements.

## Time complexity

Linear in the number of elements assigned.

## Examples

```cpp
#include <cassert>
#include <vector>

std::vector<int> v{1, 2};

v.assign(3, 0);
assert((v == std::vector<int>{0, 0, 0}));

v.assign({4, 5});
assert((v == std::vector<int>{4, 5}));
```
