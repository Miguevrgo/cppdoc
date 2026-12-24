---
symbol: std::endian
header: <bit>
since: C++20
---

Describes byte order for scalar types.

## Definition

```cpp
enum class endian { little = /* implementation-defined */, big = /* implementation-defined */, native = /* implementation-defined */ };
```

On mixed-endian systems `native` can differ from both `little` and `big`.

## Examples

```cpp
#include <array>
#include <bit>
#include <cassert>
#include <cstdint>

auto bytes = std::bit_cast<std::array<unsigned char, 4>>(std::uint32_t{0x12345678});
if constexpr (std::endian::native == std::endian::little) {
    assert(bytes[0] == 0x78);
}
```
