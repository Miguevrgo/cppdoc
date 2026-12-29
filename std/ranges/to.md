---
symbol: std::ranges::to
header: <ranges>
since: C++23
---

Builds a container from a range.

## Usage

```cpp
template<class C, std::ranges::input_range R, class... Args>
constexpr C to(R&& r, Args&&... args);

template<template<class...> class C, std::ranges::input_range R, class... Args>
constexpr auto to(R&& r, Args&&... args);
```

Specify the full container type or let the compiler deduce its element type. The pipe form `range | std::ranges::to<C>()` also works.

## Time complexity

Depends on the target container. Linear for a vector.

## Examples

```cpp
#include <cassert>
#include <ranges>
#include <vector>

auto even = std::views::iota(1, 7)
          | std::views::filter([](int n) { return n % 2 == 0; })
          | std::ranges::to<std::vector>();

assert((even == std::vector<int>{2, 4, 6}));
```
