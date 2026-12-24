---
symbol: std::unordered_multimap
header: <unordered_map>
since: C++11
---

Hash table that stores key-value pairs and allows duplicate keys.

## Definition

```cpp
template<class Key, class T, class Hash = std::hash<Key>,
         class KeyEqual = std::equal_to<Key>,
         class Allocator = std::allocator<std::pair<const Key, T>>>
class unordered_multimap;
```

Entries with equivalent keys form a contiguous group during iteration. Use `equal_range` to visit all values for a key.

## Examples

```cpp
#include <cassert>
#include <string>
#include <unordered_map>

std::unordered_multimap<std::string, int> scores;
scores.emplace("Alice", 10);
scores.emplace("Alice", 20);

assert(scores.count("Alice") == 2);
```
