# limit_order_book

A fast, deterministic limit order book and matching engine in C++.

It keeps resting buy and sell orders for an instrument, matches incoming orders by price-time priority, and reports every acceptance, trade, cancel and resting order as structured events. The same input stream always produces the same trades, so any session can be replayed exactly from its journal.

- **[design.md](design.md)**: every design decision and the reasoning behind it.
- **[EPIC.md](EPIC.md)**: the phase-by-phase implementation plan, with prerequisites and learnings per phase.

## What it does

| Operation | Behavior |
| --- | --- |
| Limit (GTC) | Match what crosses, rest the remainder at its limit price. |
| Market | Match at the best available prices, never rest. |
| IOC | Match what crosses, cancel the rest. |
| FOK | Fill completely right away, or do nothing. |
| Cancel | Remove a resting order by ID. |
| Modify | Quantity decrease keeps priority; price change or quantity increase loses it. |
| Volume | Total resting quantity at a side and price. |

Matching rules: best price first, FIFO at the same price, each fill executes at the resting order's price, and partially filled resting orders keep their place in the queue.

## Data structures

| Structure | Purpose | Cost |
| --- | --- | --- |
| Indexed binary heap of `Level`s per side (max for bids, min for asks) | Best price on each side; remove an emptied level from anywhere | O(1) best, O(log L) insert/remove |
| `Level` with intrusive doubly linked FIFO and `totalQty` | Time priority at one price, aggregate volume | O(1) append, unlink, volume |
| `unordered_map<Price, Level*>` per side | Find the level for a price | O(1) average |
| `unordered_map<OrderId, Order*>` | Find any resting order for cancel or modify | O(1) average |
| Preallocated `Order` pool | No heap allocation on the hot path | O(1) |
| SPSC ring buffer | Hand events from the matching thread to the journaler | Lock-free, wait-free per side |

Core types:

- `Price`: fixed-point integer alias (`int64_t` by default). Decimals only at the API boundary.
- `Side`: `enum class Side : uint8_t { Buy, Sell }`.
- `seq`: `uint64_t` sequence assigned by the book at acceptance, for replay and audit.
- `Trade`: `{ buyId, sellId, price, qty, aggressorSide, seq }`.

## Architecture

```
            orders in                                   events out
 gateway ─────────────▶ OrderBook<Listener> ──onTrade/onAccept/...──▶ SPSC ring ──▶ journaler thread ──▶ mmap journal
 (decode,               one per instrument,                           (in-process)    (pinned)            (audit + replay)
  price conversion)     single thread, no locks                                                               │
                                                                                                         later: Aeron
```

- One `OrderBook` per instrument, matched on a single thread. Instruments are sharded across pinned threads.
- The listener is a template parameter, so event callbacks are statically dispatched and inlined. The core never prints.
- Events cross to a journaler thread through a hand-rolled SPSC ring buffer, benchmarked against rigtorp/SPSCQueue. If the ring fills, the book halts rather than drop events.
- The append-only journal is the source of truth for audit and deterministic replay. Out-of-process consumers (Aeron) come later.

## Build

C++20, CMake, developed in CLion.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build
```

## License

See [LICENSE](LICENSE).
