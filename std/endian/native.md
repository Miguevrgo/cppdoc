---
symbol: std::endian::native
header: <bit>
since: C++20
---

Byte order used by the target platform.

## Definition

```cpp
std::endian::native
```

Compare with `std::endian::native` to check byte order at compile time.

## Examples

```cpp
#include <array>
#include <bit>
#include <cassert>
#include <cstdint>

auto bytes = std::bit_cast<std::array<unsigned char, 4>>(std::uint32_t{0x12345678});
if constexpr (std::endian::native == std::endian::little) {
    assert(bytes[0] == 0x78);
} else if constexpr (std::endian::native == std::endian::big) {
    assert(bytes[0] == 0x12);
}
```
