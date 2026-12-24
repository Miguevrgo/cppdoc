---
symbol: std::bitset::to_ulong
header: <bitset>
since: C++98
---

Converts the bits to an `unsigned long`.

## Usage

```cpp
unsigned long to_ulong() const;
```

Bit zero contributes the least significant bit of the result.

## Exceptions

Throws `std::overflow_error` if the value cannot fit in an `unsigned long`.

## Examples

```cpp
#include <bitset>
#include <cassert>

std::bitset<8> bits{"00101010"};
assert(bits.to_ulong() == 42);
```
