<p align="center">
  <img src="public/favicon.svg" alt="" width="72">
</p>

<h1 align="center">Limit Order Book</h1>

<p align="center">A limit order book and matching engine in C++20, with strict price-time priority.</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B-20-1F3D2B?style=flat-square" alt="C++20">
  <img src="https://img.shields.io/badge/CMake-1F3D2B?style=flat-square" alt="CMake">
  <img src="https://img.shields.io/badge/GoogleTest-10_passing-3A6B4A?style=flat-square" alt="10 GoogleTest tests passing">
  <img src="https://img.shields.io/badge/benchmark-~2.7M_orders%2Fs-CDEB3B?style=flat-square&labelColor=1F3D2B" alt="About 2.7 million orders per second">
</p>

<p align="center">
  <img src="docs/demo.gif" alt="A terminal builds the library, runs the ten GoogleTest tests, all passing, then runs the benchmark: five million orders in about 1.8 seconds, roughly 2.7 million orders a second" width="100%">
</p>

## Usage

`MatchingEngine` assigns order ids and collects trades; `OrderBook` underneath does the matching. Prices are integer ticks.

```cpp
#include "lob/MatchingEngine.hpp"
using namespace lob;

MatchingEngine engine;

// With a $0.01 tick, 10'050 is $100.50.
engine.submit_limit_order(Side::Sell, 10'050, 100);
engine.submit_limit_order(Side::Sell, 10'060, 200);
OrderId bid = engine.submit_limit_order(Side::Buy, 10'000, 50);   // rests: nothing to cross

// Crosses the 100.50 ask: fills 100 there, and the other 50 rest as a bid at 100.55.
engine.submit_limit_order(Side::Buy, 10'055, 150);

engine.book().best_bid();                         // 10'055
engine.book().best_ask();                         // 10'060
engine.book().quantity_at(Side::Buy, 10'055);     // 50

engine.submit_market_order(Side::Sell, 30);       // fills 30 against the best bid, never rests
engine.cancel_order(bid);                         // O(1) by id
engine.trades();                                  // 100 @ 10'050, then 30 @ 10'055
```

| Call | What it does |
| --- | --- |
| `submit_limit_order(side, price, qty)` | Matches while the price crosses, then rests the remainder. Returns the order id |
| `submit_market_order(side, qty)` | Matches against whatever is there; the unfilled part is dropped |
| `cancel_order(id)` | Removes a live order; `false` if it was already filled or cancelled |
| `book().modify_order_quantity(id, qty)` | Reduces a resting order in place, keeping its place in the queue |
| `book().best_bid()`, `best_ask()`, `quantity_at(side, price)`, `order_count()` | Read the book |

## Implementation

- **Price levels** (`bids_` / `asks_`) are `std::map<Price, PriceLevel>`, keyed so the best bid and ask are always `begin()`: highest price first for bids, lowest first for asks.
- **Each `PriceLevel`** holds a `std::list<Order>` in arrival order, giving O(1) append and O(1) cancel by iterator, with strict price-time priority within a level.
- **An `unordered_map<OrderId, OrderLocation>`** maps every live order to its list iterator and price, so lookup and cancel are O(1) on average instead of a scan across price levels.
- **Matching** walks price levels from the top of the book outward while the incoming order's price crosses the resting price, filling in FIFO order within each level and erasing exhausted orders and levels as it goes.

### Benchmark

`lob_benchmark [num_orders]` simulates a busy book: about 90% resting limit orders near a mid price, 5% cancels and 5% sweeping market orders, from a fixed seed.

```sh
./build/lob_benchmark 5000000
```

On a 4-core 2.3 GHz Xeon VM, a Release build processed the 5 million orders in 1.6 to 2.0 seconds across runs: 2.5 to 3.1 million orders a second, producing 3,921,028 trades and leaving 749,707 orders resting.

## Development

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
ctest --test-dir build
```

CMake 3.20 or later and a C++20 compiler are needed. GoogleTest is fetched at configure time; pass `-DLOB_BUILD_TESTS=OFF` to skip it.

| Path | What it does |
| --- | --- |
| `include/lob/Order.hpp` | Order, trade and id types |
| `include/lob/OrderBook.hpp`, `src/OrderBook.cpp` | The book and the matching |
| `include/lob/MatchingEngine.hpp` | Id assignment and trade collection over the book |
| `tests/` | GoogleTest unit tests |
| `benchmark/` | The throughput simulator |
| `public/favicon.svg`, `docs/demo.gif` | README header and demo |
