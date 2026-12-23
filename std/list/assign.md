---
symbol: std::list::assign
header: <list>
since: C++98
---

Replaces the contents of the list.

## Usage

```cpp
void assign(size_type count, const T& value);
template<class InputIt>
void assign(InputIt first, InputIt last);
void assign(std::initializer_list<T> ilist); [C++11]
```

Assigns `count` copies of a value or copies the elements of a range.

## Time complexity

Linear in the old and new sizes.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
v.assign(3, 7);
assert((v == std::list<int>{7, 7, 7}));
v.assign({4, 5});
assert((v == std::list<int>{4, 5}));
```
