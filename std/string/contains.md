---
symbol: std::string::contains
header: <string>
since: C++23
---

Checks if the string contains the given character or substring.

## Usage

```cpp
constexpr bool contains(basic_string_view<CharT, Traits> sv) const noexcept;
constexpr bool contains(CharT ch) const noexcept;
constexpr bool contains(const CharT* s) const;
```

Equivalent to `find(sv) != npos` for a string view.

## Time complexity

O(size() * sv.size()) in the worst case. Linear for a single character.

## Examples

```cpp
#include <cassert>
#include <string>

std::string email{"user@example.com"};

assert(email.contains('@'));
assert(email.contains("example"));
assert(!email.contains("Example"));
```
