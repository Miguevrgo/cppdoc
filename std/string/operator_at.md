---
symbol: std::string::operator[]
header: <string>
since: C++98
---

Returns a reference to the character at `pos`.

## Usage

```cpp
reference operator[](size_type pos);
const_reference operator[](size_type pos) const;
```

No bounds checking is performed. Since C++11, reading `s[s.size()]` returns `'\0'`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"cat"};

s[0] = 'b';
assert(s == "bat");
assert(s[s.size()] == '\0');
```
