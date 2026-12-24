---
symbol: std::bitset::to_ullong
header: <bitset>
since: C++11
---

Converts the bits to an `unsigned long long`.

## Usage

```cpp
unsigned long long to_ullong() const;
```

Bit zero contributes the least significant bit of the result.

## Exceptions

Throws `std::overflow_error` if the value cannot fit in an `unsigned long long`.

## Examples

```cpp
#include <bitset>
#include <cassert>

std::bitset<8> bits{"00101010"};
assert(bits.to_ullong() == 42);
```
