---
symbol: std::replace
header: <algorithm>
since: C++98
---

Replaces every occurrence of `old_value` with `new_value`.

## Usage

```cpp
template<class ForwardIt, class T>
void replace(ForwardIt first, ForwardIt last,
             const T& old_value, const T& new_value);
```

Modifies the elements in `[first, last)` in place.

## Time complexity

Linear in the distance between `first` and `last`.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <string>

std::string date{"2026/12/28"};

std::replace(date.begin(), date.end(), '/', '-');
assert(date == "2026-12-28");
```
