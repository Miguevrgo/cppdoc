---
symbol: std::unordered_map::insert
header: <unordered_map>
since: C++11
---

Inserts a key-value pair if the key is missing.

## Usage

```cpp
std::pair<iterator, bool> insert(const value_type& value);
std::pair<iterator, bool> insert(value_type&& value);
```

Returns an iterator to the new or existing element and a flag indicating whether insertion took place.

## Time complexity

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <string>
#include <unordered_map>

std::unordered_map<int, std::string> names{{1, "Alice"}};

auto [it, inserted] = names.insert({1, "Bob"});
assert(!inserted);
assert(it->second == "Alice");
```
