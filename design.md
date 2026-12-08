# Limit order book design

## Confirmed goals

- Build a fast, deterministic limit order book (LOB) in C++ for a trading system.
- Keep this document as the record of design decisions and the reasons behind them.
- Guiding rule: where a choice is open, follow real-world exchange practice.

## Reference architecture

The design keeps one order book per instrument, with resting buy orders on the bid side and resting sell orders on the ask side. Each side is a heap of **price levels**, and each price level holds a FIFO queue of resting orders. The bid side uses a max-heap to surface the highest bid. The ask side uses a min-heap to surface the lowest ask.

An indexed heap locates and removes an arbitrary price level when its last order is canceled. An order ID map locates a resting order directly, and an intrusive doubly linked list at each price level lets the book unlink that order without scanning the queue.

```
OrderBook<Listener>  (one per instrument, one thread)
├── bids: IndexedHeap<Level*, max by price>    + unordered_map<Price, Level*>
├── asks: IndexedHeap<Level*, min by price>    + unordered_map<Price, Level*>
├── orders: unordered_map<OrderId, Order*>
├── pool: preallocated Order nodes
└── listener: Listener (static dispatch) -> SPSC ring -> journaler thread

Level { Price price; Qty totalQty; Order* head; Order* tail; uint32_t heapIndex; }
Order { OrderId id; Side side; Price price; Qty qty; uint64_t seq; Order* prev; Order* next; Level* level; }
```

## Matching semantics (approved)

- **Price-time priority.** Match at the best eligible opposite-side price first. At the same price, match resting orders in FIFO arrival order.
- **Execution price.** Execute each fill at the resting order's price. An incoming buy can match asks at or below its limit. An incoming sell can match bids at or above its limit.
- **Partial fills.** Fill up to the smaller of the incoming and resting quantities. If a resting order is partially filled, keep its remaining quantity in its current queue position. The incoming order continues matching while it has quantity and eligible resting orders. Any remaining incoming quantity of a limit order rests at its limit price.
- **Place.** Accept an order, attempt to match it, and handle any remainder according to its order type.
- **Cancel.** Use the order ID to cancel the remaining quantity of a resting order and update the affected price level.
- **Volume.** Query the total remaining resting quantity for a given side and price.

## Decisions

### Development environment

CLion as the IDE, CMake as the build system.

### Price representation

Prices are fixed-point integers internally, through a `Price` type alias. The default is `int64_t`. `int32_t` is an opt-in only for instruments with a known small price range. Decimal strings or `double` appear only at the API boundary, where they are converted once with an explicit rounding rule and an off-tick check that rejects prices not on the instrument's tick grid.

Rationale:

- Integers compare exactly and behave identically on every run, which deterministic replay requires. Floating-point comparison and accumulation can drift.
- Real exchanges do this. Nasdaq ITCH carries prices as `uint32` with 4 implied decimal places. CME MDP 3.0 carries an `int64` mantissa with a 1e-9 exponent.
- Width matters. Nasdaq's 32-bit price field overflows near $429,496.7295, which Berkshire Hathaway Class A approached in 2021 and forced a system change. That is why `int64_t` is the default and `int32_t` is opt-in.

### Side representation

```cpp
enum class Side : uint8_t { Buy, Sell };
constexpr Side opposite(Side s) { return s == Side::Buy ? Side::Sell : Side::Buy; }
```

A scoped enum prevents accidental integer conversion, and the one-byte underlying type keeps `Order` compact.

### Arrival ordering

The book assigns a `uint64_t` monotonic sequence number to each order at acceptance.

- Matching priority comes from FIFO position in the level's queue, not from comparing sequence numbers.
- The sequence exists for deterministic replay and audit: replaying the same input stream yields the same sequence numbers and the same trades.
- No wall-clock timestamps decide priority. An optional gateway timestamp from the input message may be carried for reporting only.
- 64-bit because the counter only grows. A 32-bit counter wraps after about 4.3 billion orders, which a busy instrument can reach.

### Price-level index

A heap of price levels per side: max-heap for bids, min-heap for asks, each level a FIFO queue.

The heap is a custom **indexed binary heap**. Each `Level` stores its own `heapIndex`, updated on every swap, so an empty level can be removed from any position in O(log L), where L is the number of levels.

Lazy deletion (leave empty levels in the heap and skip them at the top) was rejected. Under the high cancel rates seen near the top of book, garbage levels pile up exactly where the matching engine looks, causing latency spikes.

The ordered tree (`std::map`) and the price-indexed array were the alternatives. The heap gives O(1) access to the best level, and arbitrary removal is covered by the index.

### Order lookup and removal

- `unordered_map<OrderId, Order*>` finds any resting order in O(1) average time.
- An intrusive doubly linked list per level (`head`/`tail` in `Level`, `prev`/`next` in `Order`) unlinks an order in O(1).
- Order nodes come from a preallocated pool, so the hot path does no heap allocation.
- Each side keeps a `Price -> Level*` map to find a level for placing at an existing price or for volume queries.

### Volume storage

Each `Level` keeps an aggregate `totalQty`, updated on every add, fill and cancel. A volume query looks up the level through the side's price map. There is no separate volume map, so there is no second copy of state to keep in sync.

### Cancellation strategy

Active cancellation: unlink the order from its level immediately, subtract its remaining quantity from `totalQty`, return the node to the pool, and remove the level from the heap and price map as soon as it becomes empty. Lazy cancellation was rejected for the same reason as lazy heap deletion.

### Trade output

The book never prints from the core. It reports events to a `BookListener`, passed as a template parameter (`OrderBook<Listener>`) so calls are statically dispatched and can be inlined.

```cpp
struct Trade { OrderId buyId; OrderId sellId; Price price; Qty qty; Side aggressorSide; uint64_t seq; };

// Listener concept
void onAccept(const Order&);
void onTrade(const Trade&);
void onCancel(const Order&);
void onRest(const Order&);
```

Production path:

1. The listener writes events into a hand-rolled in-process **SPSC ring buffer**: power-of-two capacity, preallocated, producer and consumer cursors each `alignas(64)` on their own cache line, acquire/release ordering.
2. A **journaler thread** consumes the ring and writes an mmap-backed append-only journal, which is both the audit log and the replay source.
3. The hand-rolled ring is benchmarked against [rigtorp/SPSCQueue](https://github.com/rigtorp/SPSCQueue).

Back-pressure: size the ring for bursts, pin and busy-spin the journaler, monitor fill level, and halt the book rather than drop events. Dropping events would break the journal as a source of truth.

Later tiers: Aeron (IPC or UDP) for out-of-process consumers. Kafka is skipped for now.

### Threading model

Single-threaded matching per instrument. Instruments are sharded across pinned threads, and the book itself takes no locks. This is how production matching engines get deterministic ordering and predictable latency.

### Order types (v1)

| Type | Behavior |
| --- | --- |
| Limit (GTC) | Match what crosses, rest the remainder until filled or canceled. |
| Market | Match against the best available prices until filled or the opposite side is empty. Never rests. |
| IOC (immediate or cancel) | Match what crosses at the limit, cancel the remainder. |
| FOK (fill or kill) | Fill the entire quantity immediately at the limit, or do nothing. Requires a pre-check of available volume. |
| Cancel | Remove a resting order by ID. |
| Modify | A quantity decrease keeps queue priority. A price change or quantity increase is a cancel plus a new order and loses priority. |

## Sources and limitations

- [Order book design video](https://youtu.be/nmYx6tQxtSs)
- [Gould et al., Limit order books](https://www.math.ucla.edu/~mason/papers/gould-qf-final.pdf)
- [Nasdaq TotalView-ITCH 5.0 specification](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHspecification.pdf)
- [CME MDP 3.0 market data](https://cmegroupclientsite.atlassian.net/wiki/spaces/EPICSANDBOX/pages/457218479/MDP+3.0+-+Market+Data)
- [rigtorp/SPSCQueue](https://github.com/rigtorp/SPSCQueue)
- [Aeron](https://github.com/real-logic/aeron)

The transcript available in the original conversation was truncated. The reference notes draw on that excerpt and the conversation's summary. The video and paper were not independently verified for this record.
