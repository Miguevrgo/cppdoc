---
symbol: std::list::insert
header: <list>
since: C++98
---

Inserts elements before `pos`.

## Usage

```cpp
iterator insert(const_iterator pos, const T& value);
iterator insert(const_iterator pos, T&& value);
iterator insert(const_iterator pos, size_type count, const T& value);
template<class InputIt>
iterator insert(const_iterator pos, InputIt first, InputIt last);
iterator insert(const_iterator pos, std::initializer_list<T> ilist);
```

Returns an iterator to the first inserted element. An empty insertion returns the position corresponding to `pos`.

## Time complexity

O(1) per inserted element.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
auto it = v.insert(v.begin(), {4, 5});
assert(*it == 4);
assert((v == std::list<int>{4, 5, 1, 2, 3}));
```
