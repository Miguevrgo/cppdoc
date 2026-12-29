---
symbol: std::get
header: <tuple>
since: C++11
---

Accesses an element by index or type.

## Usage

```cpp
template<std::size_t I, class... Types>
constexpr auto& get(std::tuple<Types...>& t) noexcept;

template<class T, class... Types>
constexpr T& get(std::tuple<Types...>& t) noexcept; [C++14]
```

`I` is a zero-based compile-time index. For access by type, `T` must occur exactly once.
Also available for `std::pair`, `std::variant` (C++17) and `std::array` (index only).

## Exceptions

For `std::variant`, throws `std::bad_variant_access` if the requested alternative is inactive.

## Time complexity

O(1)

## Examples

```cpp
#include <cassert>
#include <string>
#include <tuple>

auto user = std::make_tuple(42, std::string{"Alice"});

assert(std::get<0>(user) == 42);
std::get<std::string>(user) = "Bob";
assert(std::get<1>(user) == "Bob");
```
