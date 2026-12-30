---
symbol: std::unordered_map::reserve
header: <unordered_map>
since: C++11
---

Reserves enough buckets for `count` elements.

## Usage

```cpp
void reserve(size_type count);
```

Uses the current `max_load_factor()` to determine the bucket count. Rehashing invalidates iterators but keeps references and pointers to elements valid.

## Time complexity

Linear in the size of the container on average, quadratic in the worst case.

## Examples

```cpp
#include <cassert>
#include <unordered_map>

std::unordered_map<int, int> squares;
squares.reserve(100);

for (int i = 0; i < 100; ++i)
    squares.emplace(i, i * i);

assert(squares.at(9) == 81);
```
