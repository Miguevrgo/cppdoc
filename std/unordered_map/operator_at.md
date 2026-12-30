---
symbol: std::unordered_map::operator[]
header: <unordered_map>
since: C++11
---

Returns a reference to the value associated with `key`.

## Usage

```cpp
T& operator[](const Key& key);
T& operator[](Key&& key);
```

If the key is missing, inserts it with a value-initialized mapped value. For `int`, the initial value is `0`.

## Time complexity

O(1) on average, O(N) in the worst case.

## Examples

```cpp
#include <cassert>
#include <string>
#include <unordered_map>

std::unordered_map<std::string, int> counts;

++counts["apple"];
++counts["apple"];
++counts["pear"];

assert(counts.at("apple") == 2);
assert(counts.at("pear") == 1);
```
