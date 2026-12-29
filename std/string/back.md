---
symbol: std::string::back
header: <string>
since: C++11
---

Returns a reference to the last character in the string.

## Usage

```cpp
reference back();
const_reference back() const;
```

The string must not be empty.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"Hello?"};

assert(s.back() == '?');
s.back() = '!';
assert(s == "Hello!");
```
