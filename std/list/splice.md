---
symbol: std::list::splice
header: <list>
since: C++98
---

Transfers nodes from another list before `pos`.

## Usage

```cpp
void splice(const_iterator pos, list& other);
void splice(const_iterator pos, list& other, const_iterator it);
void splice(const_iterator pos, list& other,
                  const_iterator first, const_iterator last);
```

Transfers the whole list, the element at `it` or the range `[first, last)`. The allocators must compare equal.

## Time complexity

O(1), except when transferring a range between different lists, which is linear in the range length.

## Examples

```cpp
#include <cassert>
#include <list>

std::list<int> v{1, 2, 3};
std::list<int> other{4, 5};
v.splice(v.begin(), other);

assert(other.empty());
assert((v == std::list<int>{4, 5, 1, 2, 3}));
```
