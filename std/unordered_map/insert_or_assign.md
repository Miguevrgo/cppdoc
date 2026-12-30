---
symbol: std::unordered_map::insert_or_assign
header: <unordered_map>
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

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <string>
#include <unordered_map>

std::unordered_map<std::string, int> scores{{"Alice", 5}};

auto [it, inserted] = scores.insert_or_assign("Alice", 10);
assert(!inserted);
assert(it->second == 10);

auto result = scores.insert_or_assign("Bob", 7);
assert(result.second);
```
