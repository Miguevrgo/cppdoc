---
symbol: std::array::fill
header: <array>
since: C++11
---

Fills the array with the value provided.

## Usage

```cpp
void fill(const T& value);
```

Assigns `value` to all the elements in the array.

## Time complexity

Linear with the size of the array.

## Examples

```cpp
#include <array>
#include <cassert>

std::array<char, 3> char_vec;
char_vec.fill('a');

assert((char_vec == std::array{'a', 'a', 'a'}));
```
