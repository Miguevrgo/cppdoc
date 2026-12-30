---
symbol: std::map::try_emplace
header: <map>
since: C++17
---

Inserts a key and constructs its value only if the key is missing.

## Usage

```cpp
template<class... Args>
std::pair<iterator, bool> try_emplace(const Key& key, Args&&... args);
template<class... Args>
std::pair<iterator, bool> try_emplace(Key&& key, Args&&... args);
```

If `key` already exists, the arguments are not moved from. Returns an iterator to the element and a flag indicating whether insertion took place.

## Time complexity

O(log N)

## Examples

```cpp
#include <cassert>
#include <map>
#include <string>
#include <utility>

std::map<int, std::string> names{{1, "Alice"}};
std::string name{"Bob"};

auto [it, inserted] = names.try_emplace(1, std::move(name));
assert(!inserted);
assert(it->second == "Alice");
assert(name == "Bob");
```
