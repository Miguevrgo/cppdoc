---
symbol: std::string::erase
header: <string>
since: C++98
---

Removes characters from the string.

## Usage

```cpp
basic_string& erase(size_type pos = 0, size_type count = npos); (1)
iterator erase(const_iterator pos); (2)
iterator erase(const_iterator first, const_iterator last); (3)
```

1. Removes up to `count` characters starting at `pos` and returns `*this`.
2. Removes the character at `pos`.
3. Removes the characters in `[first, last)`.

(2, 3) return an iterator to the next character, or `end()`.

## Exceptions

(1) Throws `std::out_of_range` if `pos > size()`.

## Time complexity

Typically linear in the number of characters after the erased range.

## Examples

```cpp
#include <cassert>
#include <string>

std::string url{"https://example.com?id=42"};

auto pos = url.find('?');
if (pos != std::string::npos)
    url.erase(pos);

assert(url == "https://example.com");
```
