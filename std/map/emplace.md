---
symbol: std::map::emplace
header: <map>
since: C++11
---

Constructs and inserts a key-value pair in place.

## Usage

```cpp
template<class... Args>
std::pair<iterator, bool> emplace(Args&&... args);
```

Returns an iterator to the new or existing element and a flag indicating whether insertion took place. The pair may be constructed even if the key already exists.

## Time complexity

O(log N)

## Examples

```cpp
#include <cassert>
#include <map>
#include <string>

std::map<std::string, int> ports;

auto [it, inserted] = ports.emplace("https", 443);
assert(inserted);
assert(it->second == 443);
```
