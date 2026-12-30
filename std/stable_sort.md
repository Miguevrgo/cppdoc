---
symbol: std::stable_sort
header: <algorithm>
since: C++98
---

Sorts a range while preserving the relative order of equivalent elements.

## Usage

```cpp
template<class RandomIt>
void stable_sort(RandomIt first, RandomIt last);

template<class RandomIt, class Compare>
void stable_sort(RandomIt first, RandomIt last, Compare comp);
```

Sorts `[first, last)` in ascending order or according to `comp`.

## Time complexity

O(N log N) comparisons with enough extra memory, O(N log² N) otherwise.

## Examples

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

struct Player {
    char name;
    int score;
};

std::vector<Player> players{{'A', 5}, {'B', 8}, {'C', 5}};
std::stable_sort(players.begin(), players.end(), [](const Player& a, const Player& b) {
    return a.score > b.score;
});

assert(players[0].name == 'B');
assert(players[1].name == 'A'); // A stays before C
assert(players[2].name == 'C');
```
