# limit_order_book: EPIC

Locked scope, the phase plan with prerequisites per phase, and a running log of learnings.
Update as you go. This is what you come back to in six weeks.

## Locked scope statement

> limit_order_book is a single-instrument, single-threaded, deterministic C++
> matching engine with price-time priority, supporting limit (GTC), market,
> IOC, FOK, cancel and modify, emitting structured events through a lock-free
> SPSC ring to an append-only journal that can replay any session exactly.

If it doesn't serve that sentence, it doesn't belong in this version.
Every decision behind it is in [design.md](design.md).

## Why this, not the alternatives

- Rejected: `double` prices. Inexact comparison breaks determinism. Fixed-point integers, like Nasdaq ITCH and CME MDP 3.0.
- Rejected: `std::map` per side. Pointer-chasing tree nodes; the indexed heap gives O(1) best price and O(log L) removal.
- Rejected: lazy cancellation and lazy heap deletion. Garbage piles up at the top of book, where matching looks, under real cancel rates.
- Rejected: locks or a multi-threaded book. Real engines match each instrument on one thread and shard instruments across cores.
- Rejected for now: Kafka, network gateway, out-of-process consumers. Aeron is the stretch tier.

---

## How to use this file

Each phase has four parts:

1. **Prerequisites**: concepts to understand *before* writing code for the phase. Each has a one-line reason and a pointer. Don't skip these: the phase's bugs live in them.
2. **Tasks**: checklist. Tick `[x]` as you go.
3. **Exit**: a concrete, demoable criterion. Don't move on until it works, not just compiles.
4. **Learnings**: fill in when the phase is done. What broke, the fix, what you'd do differently, numbers you measured. Raw material for interview stories.

---

## Phase plan

### Phase 0: Toolchain and project skeleton

**Goal:** a CMake project that builds, tests, benchmarks and runs sanitizers from CLion and the command line before any book code exists.

**Prerequisites**
- **Modern CMake (targets, not variables).** `add_library`, `target_link_libraries`, `target_compile_options`, PUBLIC/PRIVATE propagation. Read "Professional CMake" chapters on targets or [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/).
- **Build types and flags.** Debug vs Release vs RelWithDebInfo, `-O2/-O3`, `-march=native` and why benchmarks must be Release.
- **Sanitizers.** AddressSanitizer and UndefinedBehaviorSanitizer catch the use-after-free and overflow bugs an intrusive list will produce. ThreadSanitizer is for Phase 8.
- **A test framework.** GoogleTest (or Catch2): fixtures, parameterized tests. Pull it in with `FetchContent`.
- **Google Benchmark basics.** `benchmark::DoNotOptimize`, `ClobberMemory`, why the optimizer deletes naive benchmarks.

**Tasks**
- [ ] CMake layout: `include/lob/`, `src/`, `tests/`, `bench/`, `tools/`
- [ ] C++20, warnings as errors (`-Wall -Wextra -Wpedantic -Werror`)
- [ ] GoogleTest and Google Benchmark via `FetchContent`
- [ ] `ASAN`/`UBSAN` CMake presets, plus a `Release` preset for benchmarks
- [ ] One trivial test and one trivial benchmark, both run from CLion
- [ ] CI-style script that builds all presets and runs `ctest`

**Exit:** `ctest` passes under Debug+ASan/UBSan and Release; a benchmark prints a number.

**Learnings** _(fill in on completion)_
-

### Phase 1: Core types and price conversion

**Goal:** the vocabulary of the book, with the API boundary that turns decimals into ticks exactly once.

**Prerequisites**
- **Fixed-point arithmetic.** A price is an integer count of the smallest unit (e.g. 1e-4 dollars). Why `0.1 + 0.2 != 0.3` in `double`, and what that does to equality in a matcher.
- **Tick size and the off-tick check.** A price must be a multiple of the instrument's tick. Decide the rounding rule (reject vs round) for the boundary.
- **Integer widths and overflow.** `int32_t` vs `int64_t` ranges; the Nasdaq 32-bit price ceiling ($429,496.7295) and BRK.A in 2021. Signed overflow is UB in C++.
- **Scoped enums.** `enum class Side : uint8_t`, why scoped enums prevent implicit conversions, and `std::underlying_type_t`.
- **Strong typedefs (optional).** A thin wrapper struct so `Price` and `Qty` can't be swapped by mistake. Weigh against the plain alias the design chose.
- **Reading real wire formats.** Skim the price fields in the Nasdaq ITCH 5.0 spec and CME MDP 3.0 to see the convention in practice.

**Tasks**
- [ ] `Price` (alias, default `int64_t`), `Qty`, `OrderId`, `Seq` (`uint64_t`)
- [ ] `enum class Side : uint8_t { Buy, Sell }` and `opposite()`
- [ ] `OrderType` enum: Limit, Market, IOC, FOK
- [ ] `Order` and `Trade` structs as in design.md; `static_assert` their sizes
- [ ] Boundary converter: decimal string to `Price` with tick check and explicit rounding rule; `Price` back to string for output
- [ ] Unit tests: on-tick, off-tick, negative, overflow, round-trip

**Exit:** converter rejects every off-tick and out-of-range input in the test table; round-trip is exact.

**Learnings** _(fill in on completion)_
-

### Phase 2: Price level, intrusive FIFO and order pool

**Goal:** one price level that appends, unlinks from anywhere, and tracks volume in O(1), with no allocation.

**Prerequisites**
- **Intrusive linked lists.** The `prev`/`next` live inside `Order`, so unlinking needs no search and no allocation. Compare with `std::list`. See Boost.Intrusive docs for the idea.
- **Object pools / free lists.** Preallocate N nodes, keep a singly linked free list, O(1) acquire/release. Why `new`/`delete` on the hot path causes latency spikes.
- **Pointer stability and ownership.** Who owns an `Order`, when a pointer becomes dangling, why the pool must not reallocate.
- **Cache lines and struct layout.** 64-byte lines, field ordering, padding, `sizeof`/`alignof`. Hot fields together.
- **Invariants.** Write down what must always be true for a level (`totalQty == sum of qty`, `head->prev == nullptr`, ...) and check it in debug builds.

**Tasks**
- [ ] `OrderPool` with fixed capacity and free list; behavior on exhaustion decided (reject order)
- [ ] `Level { price, totalQty, head, tail, heapIndex }`
- [ ] `append`, `unlink(Order*)`, `reduce(Order*, qty)`, `front()`, `empty()`
- [ ] Debug-only `checkInvariants()`
- [ ] Tests: unlink head / middle / tail / only element; volume after every op; pool exhaustion and reuse

**Exit:** randomized append/unlink sequences keep invariants true under ASan, with zero heap allocations after startup.

**Learnings** _(fill in on completion)_
-

### Phase 3: Indexed binary heap

**Goal:** a heap of `Level*` with O(1) top, O(log L) push/pop, and O(log L) removal of any level by its stored index.

**Prerequisites**
- **Binary heaps in an array.** Parent `(i-1)/2`, children `2i+1`, `2i+2`; sift-up and sift-down. Implement one from scratch once before reading on.
- **Indexed (addressable) heaps.** Each element stores its own position, updated on every swap, so you can delete or re-key from the middle. This is the index in "indexed priority queue" (Sedgewick, Algorithms 4th ed., 2.4).
- **Comparator design.** One template for both sides: max-heap for bids, min-heap for asks. Ties can't happen (one level per price), but know why.
- **Why not `std::priority_queue`.** No arbitrary removal, no index access. Why not lazy deletion: garbage at the top under cancel storms (see design.md).
- **Complexity vs constants.** L is usually small. Measure against `std::map` in Phase 7 rather than trusting big-O.

**Tasks**
- [ ] `IndexedHeap<Compare>` storing `Level*` in a preallocated vector
- [ ] `push`, `top`, `pop`, `remove(Level*)` using `level->heapIndex`
- [ ] Every swap updates both levels' `heapIndex`
- [ ] Debug-only heap-property and index-consistency check
- [ ] Tests: removal at root, leaf, middle; randomized against `std::multiset` as reference

**Exit:** 1M randomized push/pop/remove ops match the reference with heap and index invariants intact.

**Learnings** _(fill in on completion)_
-

### Phase 4: The book: limit orders, matching, cancel, volume

**Goal:** `OrderBook<Listener>` that places GTC limit orders, matches by price-time priority, cancels by ID, and answers volume queries.

**Prerequisites**
- **Price-time priority matching.** Walk the best opposite level, fill FIFO, fill at the resting price, continue while crossing. Read the Gould et al. paper's LOB definitions (sections 2 to 3).
- **Aggressor vs resting order.** Who pays the spread, which price prints, what `aggressorSide` means.
- **Hash map behavior.** `std::unordered_map` buckets, rehash cost, `reserve()`, and why rehash on the hot path is a latency spike. Know the alternatives (open addressing, e.g. `absl::flat_hash_map`) for Phase 7.
- **Static polymorphism.** Templates vs virtual functions, CRTP, C++20 concepts to constrain `Listener`. Why static dispatch lets the compiler inline `onTrade`.
- **Iterator/pointer invalidation while mutating.** You will remove levels and orders while walking them.

**Tasks**
- [ ] `OrderBook<Listener>` with bid/ask heaps, per-side `Price -> Level*` map, `OrderId -> Order*` map, pool, `seq` counter
- [ ] C++20 `concept BookListener` with `onAccept`, `onTrade`, `onCancel`, `onRest`
- [ ] `placeLimit`: assign `seq`, match while crossing, rest remainder, emit events
- [ ] `cancel(OrderId)`: unlink, update `totalQty`, remove empty level from heap and map
- [ ] `volume(Side, Price)`
- [ ] Reject duplicate IDs, unknown cancels, zero/negative qty
- [ ] Recording listener for tests; scenario tests from hand-worked examples (partial fills, sweeping several levels, exact fills, cancel of partially filled order)

**Exit:** every hand-worked scenario produces the exact expected trade and event sequence; invariants hold after every operation.

**Learnings** _(fill in on completion)_
-

### Phase 5: Order types: market, IOC, FOK, modify

**Goal:** the full v1 order set with exchange-accurate semantics.

**Prerequisites**
- **Time-in-force semantics.** GTC, IOC, FOK as defined by real venues. Read an exchange rulebook section (e.g. Nasdaq or CME order type definitions) rather than a blog.
- **Market order protection.** What happens when a market order sweeps an empty or thin book; why real venues add price collars. Decide the v1 behavior (cancel unfilled remainder).
- **FOK pre-check.** Fill-or-kill must know total crossing volume *before* touching the book, so no partial state is ever visible. Atomicity without locks.
- **Modify and queue priority.** Why a quantity decrease keeps priority and a price change or increase does not (it would let traders jump the queue).

**Tasks**
- [ ] Market: match at any price, cancel the remainder, never rest
- [ ] IOC: match up to the limit, cancel the remainder
- [ ] FOK: walk crossing levels summing `totalQty`; fill fully or reject with no side effects
- [ ] Modify: qty decrease in place (keep `seq` and position); price change or qty increase = cancel + new with a new `seq`
- [ ] Events for each outcome (including IOC/market remainder cancels)
- [ ] Tests per type, including FOK exactly at, just below and above available volume

**Exit:** all order types pass scenario tests; a failed FOK leaves the book byte-for-byte unchanged.

**Learnings** _(fill in on completion)_
-

### Phase 6: Correctness at scale and determinism

**Goal:** confidence that the book is right on inputs nobody wrote by hand, and that it replays identically.

**Prerequisites**
- **Differential testing.** A dumb, obviously correct reference book (e.g. `std::map` + `std::deque`, linear scans) fed the same random stream; compare every event.
- **Property-based testing and fuzzing.** Invariants as properties; libFuzzer or a seeded random generator; shrinking a failing case to a minimal input.
- **Determinism hazards in C++.** Unordered-map iteration order, uninitialized memory, pointer-value comparisons, wall-clock reads. None may influence output.
- **Seeded RNGs.** `std::mt19937_64` with logged seeds so every failure reproduces.

**Tasks**
- [ ] Reference book in `tests/reference/`
- [ ] Random order-stream generator (all types, realistic cancel ratio, clustered prices)
- [ ] Differential test: millions of ops, compare full event streams
- [ ] Replay test: same input twice, identical event streams and `seq` values
- [ ] libFuzzer target over a binary command encoding
- [ ] Input file format (text or binary) and a `replay` tool that reads it

**Exit:** 100M+ random ops with zero divergence from the reference; fuzzer runs an hour clean under ASan/UBSan.

**Learnings** _(fill in on completion)_
-

### Phase 7: Performance and latency

**Goal:** measured, explained latency numbers, and a hot path that never allocates.

**Prerequisites**
- **Benchmarking methodology.** Warmup, CPU frequency scaling, turbo, isolating cores, why mean latency lies and tail percentiles (p50/p99/p99.9/max) matter. Read Gil Tene's "How NOT to Measure Latency".
- **Latency histograms.** HdrHistogram or a simple log-bucketed histogram; coordinated omission.
- **Profiling.** `perf stat` (cycles, instructions, cache-misses, branch-misses), `perf record` + flame graphs. CLion's profiler wraps perf.
- **Memory layout effects.** Cache misses, false sharing, TLB, huge pages, prefetching. Why `Order` size and field order show up in p99.
- **Hash map alternatives.** Open addressing (`absl::flat_hash_map`, `ankerl::unordered_dense`), or a direct-index array when IDs are dense.

**Tasks**
- [ ] Google Benchmark suite: place-no-match, place-match, cancel, modify, mixed realistic stream
- [ ] Per-op latency histogram tool with p50/p99/p99.9/max
- [ ] Allocation counter (override `operator new` in benchmark build) proving zero allocs in steady state
- [ ] `reserve()` all maps up front; try an open-addressing map and compare
- [ ] Compare indexed heap vs `std::map` per side under the same stream
- [ ] `perf` profile, top three hotspots explained and addressed

**Exit:** documented latency table for each op on your machine, zero steady-state allocations, and a before/after for each optimization kept.

**Learnings** _(fill in on completion)_
-

### Phase 8: SPSC ring buffer

**Goal:** a hand-rolled lock-free single-producer single-consumer ring that carries book events off the matching thread, benchmarked against rigtorp/SPSCQueue.

**Prerequisites**
- **The C++ memory model.** `std::atomic`, `memory_order_relaxed/acquire/release/seq_cst`, happens-before. Read "C++ Concurrency in Action" chapter 5, or Preshing's blog posts on acquire/release.
- **SPSC ring design.** Power-of-two capacity and masking, head/tail cursors, full vs empty disambiguation, cached copies of the other side's cursor.
- **False sharing.** Why producer and consumer cursors must sit on separate cache lines (`alignas(64)`, `std::hardware_destructive_interference_size`).
- **Busy-spin vs blocking.** `_mm_pause`, thread pinning (`pthread_setaffinity_np`), why low-latency consumers spin.
- **Testing concurrent code.** ThreadSanitizer, stress tests, why "it passed once" proves nothing.
- **Read rigtorp/SPSCQueue *after* writing yours.** Compare, don't copy.

**Tasks**
- [ ] `SpscRing<T, N>`: preallocated, power-of-two, `alignas(64)` cursors, acquire/release only
- [ ] `tryPush` / `tryPop`; cached remote cursor optimization
- [ ] TSan stress test: billions of items, checksum verified on consumer side
- [ ] Benchmark throughput and round-trip latency vs rigtorp/SPSCQueue, pinned threads
- [ ] `RingListener` implementing `BookListener` that serializes events into the ring
- [ ] Back-pressure: fill-level metric; halt the book when full (never drop)

**Exit:** TSan-clean stress run; benchmark table vs rigtorp with an explanation of any gap.

**Learnings** _(fill in on completion)_
-

### Phase 9: Journaler and replay

**Goal:** a pinned journaler thread that drains the ring into an mmap append-only journal, and a tool that rebuilds the book from it exactly.

**Prerequisites**
- **mmap and the page cache.** `mmap`, `MAP_SHARED`, `msync`, page faults, pre-faulting (`MAP_POPULATE`) and file growth (`ftruncate`/`fallocate`).
- **Durability semantics.** What survives a process crash vs a power loss; `msync` vs `fsync`; what real venues guarantee.
- **Binary record formats.** Fixed-size headers, length prefixes, versioning, checksums (CRC32C), endianness. Look at how ITCH and SBE (Simple Binary Encoding) lay out messages.
- **Event sourcing.** The journal as source of truth; state = replay(events). Snapshots to bound replay time.

**Tasks**
- [ ] Journal record format with version, length, type, checksum
- [ ] Journaler thread: pinned, busy-spin on the ring, writes to mmap'd segments, rolls segments
- [ ] Journal reader and `replay` tool: rebuild the book, verify identical event stream
- [ ] Crash test: kill mid-write, reader detects and truncates the torn tail
- [ ] Measure end-to-end: book event to journal write latency and sustained throughput
- [ ] Optional: periodic book snapshot + replay from snapshot

**Exit:** replaying a journal of 100M events reproduces the exact book state and event stream; torn tails are detected.

**Learnings** _(fill in on completion)_
-

### Phase 10: Multi-instrument sharding

**Goal:** many instruments, each on its own single-threaded book, sharded across pinned threads, fed by a simple gateway.

**Prerequisites**
- **Thread-per-core design.** Sharding by instrument, CPU affinity, `isolcpus`, NUMA basics. Look at how LMAX Disruptor and Seastar think about it.
- **Routing.** Instrument ID to shard mapping; per-shard input SPSC rings.
- **Market data replay.** Parse a real Nasdaq ITCH 5.0 sample file (public samples exist) to drive the engine with realistic order flow.

**Tasks**
- [ ] Instrument registry with tick size and `Price` width per instrument
- [ ] Gateway thread: decode input, convert prices, route to shard input ring
- [ ] N shard threads, each pinned, each owning its books and its output ring + journaler
- [ ] ITCH 5.0 file replayer as an input source
- [ ] Throughput and latency under multi-instrument load

**Exit:** replaying a full ITCH sample day across shards runs to completion with per-shard journals that each replay deterministically.

**Learnings** _(fill in on completion)_
-

### Phase 11: Stretch goals (not required for v1)

- [ ] Aeron IPC/UDP publisher for out-of-process consumers
- [ ] Market data output: L2 (price-level) and L3 (order-level) feeds
- [ ] Self-trade prevention
- [ ] Stop and stop-limit orders, day orders and session close
- [ ] Price collars / market order protection
- [ ] Kafka or a faster alternative for downstream analytics

---

## Testing strategy

- **Unit tests** per component (converter, level, pool, heap) in Phases 1 to 3, always under ASan/UBSan.
- **Scenario tests** with hand-worked expected event sequences for every order type (Phases 4 and 5).
- **Differential and fuzz testing** against a reference book (Phase 6). Every bug found becomes a regression scenario.
- **Concurrency tests** under ThreadSanitizer for the ring, journaler and shards (Phases 8 to 10).
- **Replay tests**: same input, same output, every time.

## Success criteria (v1)

- Correct price-time matching for limit, market, IOC, FOK, cancel and modify, verified against a reference model on 100M+ random operations.
- Deterministic: any journal replays to the identical event stream and book state.
- Zero heap allocations on the matching hot path, with a measured latency table (p50/p99/p99.9) per operation.
- Hand-rolled SPSC ring that is TSan-clean and benchmarked against rigtorp/SPSCQueue.
- Every phase's Learnings section filled in, detailed enough to defend in an interview.

---

## Progress tracking

| Phase | Status | Notes |
|---|---|---|
| 0: Toolchain and skeleton | Not started | |
| 1: Core types and price conversion | Not started | |
| 2: Level, intrusive FIFO, pool | Not started | |
| 3: Indexed heap | Not started | |
| 4: Book: limit, match, cancel, volume | Not started | |
| 5: Market, IOC, FOK, modify | Not started | |
| 6: Correctness at scale, determinism | Not started | |
| 7: Performance and latency | Not started | |
| 8: SPSC ring buffer | Not started | |
| 9: Journaler and replay | Not started | |
| 10: Multi-instrument sharding | Not started | |
| 11: Stretch | Deferred | |

## Notes & learnings log

Dated entries for anything that doesn't fit one phase's Learnings: cross-cutting bugs, design changes, measurements. When a learning changes a decision, update [design.md](design.md) too.

## Resources

- [design.md](design.md): every decision and its rationale
- [Gould et al., Limit order books](https://www.math.ucla.edu/~mason/papers/gould-qf-final.pdf)
- [Order book design video](https://youtu.be/nmYx6tQxtSs)
- [Nasdaq TotalView-ITCH 5.0 specification](https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/NQTVITCHspecification.pdf)
- [An Introduction to Modern CMake](https://cliutils.gitlab.io/modern-cmake/)
- Sedgewick and Wayne, *Algorithms* 4th ed., section 2.4 (indexed priority queues)
- Anthony Williams, *C++ Concurrency in Action*, chapter 5 (memory model)
- [Preshing on Programming: acquire and release semantics](https://preshing.com/20120913/acquire-and-release-semantics/)
- [rigtorp/SPSCQueue](https://github.com/rigtorp/SPSCQueue): compare against, after writing yours
- [LMAX Disruptor technical paper](https://lmax-exchange.github.io/disruptor/disruptor.html)
- Gil Tene, "How NOT to Measure Latency" (talk)
- [Aeron](https://github.com/real-logic/aeron)
