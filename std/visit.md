---
symbol: std::visit
header: <variant>
since: C++17
---

Calls a visitor with the active values of one or more variants.

## Usage

```cpp
template<class Visitor, class... Variants>
constexpr decltype(auto) visit(Visitor&& vis, Variants&&... vars);

template<class R, class Visitor, class... Variants>
constexpr R visit(Visitor&& vis, Variants&&... vars); [C++20]
```

The visitor must handle every combination of alternatives. Without an explicit `R`, all calls must have the same return type and value category.

## Exceptions

`std::bad_variant_access` if any variant is valueless by exception.

## Time complexity

O(1) for a single variant, excluding the visitor.

## Examples

```cpp
#include <cassert>
#include <variant>

std::variant<int, double> v = 3;
auto twice = [](auto x) -> double { return 2 * x; };

assert(std::visit(twice, v) == 6.0);
v = 1.25;
assert(std::visit(twice, v) == 2.5);
```
