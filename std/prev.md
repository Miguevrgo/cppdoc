---
symbol: std::prev
header: <iterator>
since: C++11
---

Returns an iterator `n` positions before `it`.

## Usage

```cpp
template<class BidirIt>
constexpr BidirIt prev(BidirIt it,
                       typename std::iterator_traits<BidirIt>::difference_type n = 1);
```

Leaves `it` unchanged. A negative `n` moves the iterator forward.

## Time complexity

O(1) for random access iterators, O(|n|) otherwise.

## Examples

```cpp
#include <cassert>
#include <iterator>
#include <list>

std::list<int> v{10, 20, 30};

assert(*std::prev(v.end()) == 30);
assert(*std::prev(v.end(), 2) == 20);
```
