---
symbol: std::string::data
header: <string>
since: C++98
---

Returns a pointer to the string's character buffer.

## Usage

```cpp
const CharT* data() const noexcept;
CharT* data() noexcept; [C++17]
```

The buffer is null-terminated since C++11. The non-const overload lets you modify characters in `[0, size())`.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"hello"};

char* p = s.data();
p[0] = 'H';
assert(s == "Hello");
assert(p[s.size()] == '\0');
```
