---
symbol: std::map::upper_bound
header: <map>
since: C++98
---

Returns an iterator to the first element whose key is greater than `key`.

## Usage

```cpp
iterator upper_bound(const Key& key);
const_iterator upper_bound(const Key& key) const;
template<class K>
iterator upper_bound(const K& x); [C++14]
template<class K>
const_iterator upper_bound(const K& x) const; [C++14]
```

Uses the map's comparator and returns `end()` if there is no match. The template overloads require a transparent comparator.

## Time complexity

O(log N)

## Examples

```cpp
#include <cassert>
#include <map>

std::map<int, char> m{{10, 'a'}, {20, 'b'}, {30, 'c'}};

auto it = m.upper_bound(20);
assert(it != m.end() && it->first == 30);
assert(m.upper_bound(40) == m.end());
```
