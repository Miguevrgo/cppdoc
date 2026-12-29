---
symbol: std::map::insert_or_assign
header: <map>
since: C++17
---

Inserts a new key or updates its value if it already exists.

## Usage

```cpp
template<class M>
std::pair<iterator, bool> insert_or_assign(const Key& key, M&& obj);
template<class M>
std::pair<iterator, bool> insert_or_assign(Key&& key, M&& obj);
```

Assigns `obj` to the existing value when `key` is found. Returns an iterator to the element and a flag indicating whether insertion took place.

## Time complexity

O(log N)

## Examples

```cpp
#include <cassert>
#include <map>
#include <string>

std::map<std::string, int> scores{{"Alice", 5}};

auto [it, inserted] = scores.insert_or_assign("Alice", 10);
assert(!inserted);
assert(it->second == 10);

auto result = scores.insert_or_assign("Bob", 7);
assert(result.second);
```
