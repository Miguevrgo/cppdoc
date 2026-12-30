---
symbol: std::get_if
header: <variant>
since: C++17
---

Returns a pointer to the requested alternative of a variant.

## Usage

```cpp
template<std::size_t I, class... Types>
constexpr auto* get_if(std::variant<Types...>* v) noexcept;

template<class T, class... Types>
constexpr T* get_if(std::variant<Types...>* v) noexcept;
```

Returns `nullptr` if `v` is null or holds a different alternative. When accessing by type, `T` must occur exactly once.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>
#include <variant>

std::variant<int, std::string> v = "hello";

auto* s = std::get_if<std::string>(&v);
assert(s && *s == "hello");
assert(std::get_if<int>(&v) == nullptr);
```
