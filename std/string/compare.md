---
symbol: std::string::compare
header: <string>
since: C++98
---

Compares two character sequences lexicographically.

## Usage

```cpp
int compare(const basic_string& str) const noexcept;
int compare(size_type pos, size_type count, const basic_string& str) const;
int compare(const CharT* s) const;
int compare(size_type pos, size_type count, const CharT* s) const;
```

Returns a negative value if the string comes before `str`, zero if equal and a positive value if it comes after. With `pos` and `count`, only that substring is compared.

## Time complexity

Linear in the number of characters compared.

## Examples

```cpp
#include <cassert>
#include <string>

std::string s{"apple"};

assert(s.compare("banana") < 0);
assert(s.compare("apple") == 0);
assert(s.compare("app") > 0);
assert(s.compare(0, 3, "app") == 0);
```
