---
symbol: std::make_tuple
header: <tuple>
since: C++11
---

Creates a tuple, deducing the element types from the arguments.

## Usage

```cpp
template<class... Types>
constexpr auto make_tuple(Types&&... args);
```

Stores the arguments by value. Use `std::ref` to store a reference instead.

## Examples

```cpp
#include <cassert>
#include <functional>
#include <tuple>

int score = 10;
auto player = std::make_tuple("Alice", std::ref(score));

std::get<1>(player) += 5;
assert(score == 15);
```
