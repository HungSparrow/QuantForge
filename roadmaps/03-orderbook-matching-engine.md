# Track OB — Order Book & Matching Engine (~32 weeks: 14 core + 18 advanced/expert)

> Directory: `engines/` · Back to [master roadmap](../ROADMAP.md)

Goal: a correct, fast limit order book (L2 and L3) plus a price-time-priority matching engine that later doubles as the simulated exchange for backtesting and paper trading — then grows into an exchange-grade engine with advanced order types, auctions, journaling, recovery and high availability.

**Prerequisites:** STL weeks 5 (`list`), 10–13 (tree, hash map), 20 (allocators); LL-1..LL-3. Advanced milestones also use LL-4, LL-6, LL-9, LL-11, LL-16.

**Levels:** Core (OB-1..OB-8, needed by BT/GW) → Advanced (OB-9..OB-13, exchange-realistic features) → Expert (OB-14..OB-16, production engineering and derivatives).

## Target metrics

Single symbol, one pinned core, release build, realistic replay (ITCH day or Binance depth), after warm-up.

| Operation | Reference book | Fast book (Core) | Fast book (Advanced) |
|---|---|---|---|
| Add order (passive) p99 | measure | < 150 ns | < 80 ns |
| Cancel order p99 | measure | < 100 ns | < 60 ns |
| Execute / reduce p99 | measure | < 100 ns | < 60 ns |
| Best bid/ask query | O(log n) | O(1), < 5 ns | < 2 ns |
| Depth(10) snapshot | measure | < 200 ns | < 100 ns |
| ITCH full-day replay (all symbols) | finishes | > 10M msgs/s | > 30M msgs/s |
| Matching engine: new aggressive order → exec reports p99 | — | < 1 µs | < 500 ns |
| Journal append per event (async durability) | — | < 200 ns | < 100 ns |
| Recovery: snapshot + journal replay of 10M events | — | < 10 s | < 3 s |
| Primary → backup failover | — | — | < 100 ms, zero lost acked orders |
| Steady-state heap allocations | any | 0 | 0 |

---

## OB-1 — Domain model & invariants [Core] (~1 week)

**Concepts**
- L1 (top of book), L2 (market-by-price), L3 (market-by-order)
- Order lifecycle: add, modify (qty down vs price change), cancel, execute, replace
- Price-time priority; what loses priority and what doesn't

**Build**
- [ ] Event types shared with `data-platform/` (DP-1): `AddOrder`, `ModifyOrder`, `CancelOrder`, `ExecuteOrder`, `Trade`, `Clear`
- [ ] Invariants documented in `engines/orderbook/README.md`:
  - [ ] best bid < best ask (except crossed feeds / auctions)
  - [ ] level qty = Σ order qty; no empty levels; FIFO within a level
  - [ ] every order id in exactly one level, every level order in the id map
- [ ] Book interface (`IBookListener` callbacks or template policy)

**Verify**
- [ ] Review the invariants against the ITCH spec and Binance depth semantics

**Stretch**
- State diagram of order lifecycle in `docs/`

**Read**
- Larry Harris, *Trading and Exchanges*, chapters on order types and market structure
- Gould, Porter, Williams, McDonald, Fenn, Howison, "Limit Order Books" (Quantitative Finance, 2013)

**Exit criteria:** invariants written before any book code.

## OB-2 — Reference (naive) book [Core] (~1 week)

**Concepts**
- Correctness oracle: simplest possible implementation

**Build**
- [ ] `std::map<Price, std::deque<Order>>` per side + `std::unordered_map<OrderId, ...>`
- [ ] Full API: add / cancel / modify / execute / best bid-ask / depth(n) / L2 snapshot
- [ ] `check_invariants()` that walks the whole book

**Verify**
- [ ] Hand-written scenario tests for every event type and edge case (empty book, last order at level, modify to same price)

**Stretch**
- Python binding of the reference book for notebooks (INF-6)

**Read**
- NASDAQ, *TotalView-ITCH 5.0* specification (message semantics)

**Exit criteria:** reference book passes all scenario tests; frozen as the oracle.

## OB-3 — Fast L3 book [Core] (~3 weeks)

**Concepts**
- Price ladder vs tree vs sorted vector; locality of activity near the touch
- Intrusive structures and pooled nodes

**Build**
- [ ] Price ladder: array indexed by tick offset with recentering when the mid drifts
- [ ] Hybrid fallback (tree/sorted vector) for far-from-touch prices
- [ ] Intrusive doubly linked list of orders per level (STL week 5)
- [ ] Order-id → node map with your Robin Hood hash map (STL weeks 12–13)
- [ ] Node pool allocator (STL week 20 / LL-3)
- [ ] O(1) best bid/ask; hierarchical bitmap (64-bit words + summary word) for non-empty levels, `std::countr_zero` to find next level
- [ ] L2 aggregated view derived from L3; cache-friendly level struct (qty, count, head, tail in one line)
- [ ] Multi-symbol container: dense `SymbolId` → book array

**Verify**
- [ ] All OB-2 scenario tests pass
- [ ] Micro-benchmarks for each operation vs reference

**Stretch**
- Template the book on price/level storage policy to swap ladder/tree/vector

**Read**
- Agner Fog, *Optimizing software in C++* (data structures, cache)
- David Gross, CppCon 2024 "When Nanoseconds Matter: Ultrafast Trading Systems in C++"

**Exit criteria:** fast book passes the oracle suite and beats the reference by ≥ 5× on replay.

## OB-4 — Testing the book [Core] (~2 weeks)

**Concepts**
- Differential testing, property-based testing, fuzzing, shrinking

**Build**
- [ ] Differential harness: fast vs reference on the same stream, compare after every event
- [ ] Randomized generator: valid streams + adversarial (cancel unknown id, duplicate id, zero qty, extreme prices)
- [ ] libFuzzer target over raw event bytes
- [ ] Debug-build invariant checker after every event
- [ ] Golden-file tests from real data slices

**Verify**
- [ ] 1B random events with zero divergence
- [ ] Coverage report ≥ 95% lines on book code

**Stretch**
- Shrink failing random streams to minimal reproductions automatically

**Read**
- John Hughes, "QuickCheck Testing for Fun and Profit" (PADL 2007)
- LLVM libFuzzer documentation

**Exit criteria:** differential + fuzz suite runs in CI on every commit.

## OB-5 — Matching engine [Core] (~3 weeks)

**Concepts**
- Continuous double auction, price-time priority, trade price = resting order price
- Determinism; sequence numbers; execution reports

**Build**
- [ ] Price-time matching for limit and market orders
- [ ] Time-in-force: GTC, IOC, FOK, DAY
- [ ] Post-only (reject or reprice), reduce-only
- [ ] Cancel / cancel-replace with priority rules (qty down keeps priority, price change or qty up loses it)
- [ ] Self-trade prevention modes: cancel newest / cancel oldest / cancel both / decrement
- [ ] Execution reports and trade prints with per-symbol and global sequence numbers
- [ ] Input validation: tick/lot size, price bands, unknown symbol
- [ ] One single-threaded engine per symbol; symbol-sharded across cores via SPSC queues (LL-4)

**Verify**
- [ ] Scenario tests for every order type × TIF combination
- [ ] Determinism test: same input → byte-identical output stream
- [ ] Conservation checks: traded qty on buy side == sell side; no negative qty

**Stretch**
- Market-order protection (max slippage / collars)

**Read**
- CME Group, Globex matching algorithm documentation (FIFO section)
- Martin Fowler, "The LMAX Architecture"

**Exit criteria:** engine matches a randomized order stream deterministically with all conservation checks passing.

## OB-6 — Market-data publisher [Core] (~1 week)

**Concepts**
- Market-by-order vs market-by-price publication; incremental + snapshot recovery model

**Build**
- [ ] MBO and MBP incremental feeds from the engine
- [ ] Periodic snapshots with sequence numbers for late joiners
- [ ] Gap-recovery semantics (request snapshot, buffer incrementals, apply)
- [ ] Conflation for slow consumers (latest-value per level)

**Verify**
- [ ] Consumer rebuilding the book from the feed matches the engine book exactly

**Stretch**
- Publish over UDP multicast with A/B lines (LL-7)

**Read**
- CME Group, MDP 3.0 market data documentation (incremental refresh + snapshot)

**Exit criteria:** independent consumer reconstructs the book from incrementals + snapshots.

## OB-7 — Feed-driven book building [Core] (~2 weeks)

**Concepts**
- Exchange-specific semantics; snapshot + diff synchronisation; checksums

**Build**
- [ ] NASDAQ ITCH 5.0 → L3 book replay (all symbols, LL-6 decoder)
- [ ] Live crypto books built from GW-1's normalized, already-synced L2 stream (snapshot/diff sync, gaps and resync are owned by GW-1); historical books from DP replay files
- [ ] Checksum validation where the venue provides one (e.g. OKX/Kraken CRC32)
- [ ] Parse → book-update latency measurement

**Verify**
- [ ] ITCH replay: book state at end of day matches published closing information for sample symbols
- [ ] Binance: periodic REST snapshot equals locally built book

**Stretch**
- LOBSTER dataset replay and comparison against its provided book files

**Read**
- Binance Spot API documentation: "How to manage a local order book correctly"
- Huang & Polak, "LOBSTER: Limit Order Book Reconstruction System" (2011)

**Exit criteria:** a full ITCH day and a 24h Binance session replay without divergence.

## OB-8 — Performance engineering [Core] (~1 week, then ongoing)

**Concepts**
- Benchmarking on realistic data vs synthetic; tail latency

**Build**
- [ ] Benchmarks for add/cancel/execute/match with p50/p99/p99.9 on replay data
- [ ] `perf` cache-miss and branch-miss profiles per operation
- [ ] Design comparison: `std::map` vs ladder vs hybrid vs sorted vector

**Verify**
- [ ] Fill in the Core column of the target-metrics table
- [ ] Zero allocations in steady state (LL-3 counter)

**Stretch**
- Flame graph of a full replay

**Read**
- Denis Bakhvalov, *Performance Analysis and Tuning on Modern CPUs*

**Exit criteria:** design comparison write-up published in `engines/orderbook/BENCHMARKS.md`.

---

## OB-9 — Advanced order types [Advanced] (~2 weeks)

**Concepts**
- Iceberg (reserve) orders and replenishment priority
- Hidden / non-displayed orders and their priority vs displayed
- Stop / stop-limit triggering and trigger cascades
- Pegged orders (primary peg, midpoint peg, market peg) re-pricing on book changes
- GTD expiry, minimum quantity, all-or-none

**Build**
- [ ] Iceberg: displayed slice, hidden reserve, new timestamp on replenish
- [ ] Hidden orders matched after displayed at same price
- [ ] Stop-order book keyed by trigger price; trigger on last trade; cascade handling in one deterministic step
- [ ] Midpoint peg book re-priced on BBO change
- [ ] Timer wheel for GTD expiry
- [ ] Market-data publication rules for each type (what is visible, what isn't)

**Verify**
- [ ] Scenario tests for each type; stop cascade tests; iceberg replenishment priority tests
- [ ] Latency impact on plain limit orders < 10%

**Stretch**
- Trailing stops

**Read**
- Larry Harris, *Trading and Exchanges* (order types)
- Exchange rulebooks/order-type guides (e.g. NASDAQ order types, CME order types)

**Exit criteria:** all order types work with documented, tested priority semantics.

## OB-10 — Alternative matching algorithms & auctions [Advanced] (~3 weeks)

**Concepts**
- Pro-rata, FIFO with LMM allocation, split FIFO/pro-rata
- Call auctions: opening/closing cross, equilibrium price (max volume, min imbalance, reference price tie-breaks)
- Volatility interruptions / circuit breakers

**Build**
- [ ] Matching policy as a pluggable strategy: FIFO, pro-rata (with min allocation and rounding), FIFO + top-order priority
- [ ] Auction phase state machine: pre-open → auction → continuous → closing auction → closed
- [ ] Uncrossing algorithm computing equilibrium price and allocating fills
- [ ] Indicative auction price/imbalance publication
- [ ] Price bands triggering a volatility auction

**Verify**
- [ ] Auction tests against hand-computed examples; property: uncross never leaves a crossed book
- [ ] Pro-rata allocation sums exactly to traded qty (rounding residual rules)

**Stretch**
- Replay NASDAQ ITCH NOII (net order imbalance) messages and compare against your auction calculation

**Read**
- CME Group, Globex matching algorithms (pro-rata, allocation variants)
- NASDAQ, Opening/Closing Cross documentation
- Jarnecic & Snape or similar academic work on call auctions (optional)

**Exit criteria:** engine runs a full trading day schedule including opening and closing auctions.

## OB-11 — Journaling, snapshots & recovery [Advanced] (~2 weeks)

**Concepts**
- Event sourcing: the input log is the source of truth
- Snapshot + replay recovery; durability vs latency (fsync policies, batching)

**Build**
- [ ] Sequenced input journal for inbound commands using the LL-5 journal library
- [ ] Output journal (exec reports, market data) for audit
- [ ] Periodic snapshots of book + engine state, taken without stalling matching (copy-on-write or snapshot thread consuming the journal)
- [ ] Recovery: load latest snapshot + replay journal tail
- [ ] Journal file rotation and compaction

**Verify**
- [ ] Kill -9 at random points (crash-injection test) → recovered state equals uninterrupted run
- [ ] Recovery time vs journal size benchmark

**Stretch**
- Memory-mapped journal with async `msync`

**Read**
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters on logs and event sourcing
- Martin Fowler, "Event Sourcing"

**Exit criteria:** crash-injection suite passes 1000 random kills.

## OB-12 — Multi-venue consolidated book [Advanced] (~2 weeks)

**Concepts**
- NBBO-style consolidated view, venue fees, latency differences, stale venues
- Cross-venue arbitrage signals; locked/crossed markets across venues

**Build**
- [ ] Per-venue books (OB-7) merged into a consolidated L2 with venue attribution per level
- [ ] Fee-adjusted effective prices
- [ ] Staleness tracking per venue; exclusion when stale
- [ ] Smart-order-router helper: walk consolidated book to split a parent order

**Verify**
- [ ] Consolidated best bid/ask equals max/min of venue bests at every event
- [ ] Merge latency per update

**Stretch**
- Spot vs perpetual book on the same underlying with basis display

**Read**
- SEC Regulation NMS overview (order protection rule, NBBO)

**Exit criteria:** consolidated book of two crypto venues runs live in paper mode.

## OB-13 — Latency under load & micro-optimised level search [Advanced] (~2 weeks)

**Concepts**
- Tail latency under bursts (market open, news); queueing theory basics
- Branchless and SIMD level search (LL-11), prefetching order nodes

**Build**
- [ ] Burst replay mode: compress real timestamps 10×/100×
- [ ] Load generator with open-loop arrivals (avoid coordinated omission)
- [ ] SIMD search over packed level prices for the hybrid region
- [ ] Prefetch of order node on cancel by id
- [ ] Hot/cold split of order struct (matching fields vs metadata)

**Verify**
- [ ] Latency-vs-throughput curve; find the knee
- [ ] Fill in the Advanced column of the target-metrics table

**Stretch**
- Compare Intel vs AMD hosts

**Read**
- Gil Tene, "How NOT to Measure Latency"
- Neil Gunther, *Guerrilla Capacity Planning* (queueing intuition)

**Exit criteria:** p99.9 stays within 3× p50 at 2× peak historical message rate.

## OB-14 — High availability: sequencer & replication [Expert] (~3 weeks)

**Concepts**
- Sequencer architecture: total order of inputs, deterministic replicas
- Primary/backup with log shipping; split-brain; fencing
- Consensus (Raft) for leader election vs simple heartbeat failover

**Build**
- [ ] Sequencer process assigning global sequence numbers to inbound commands
- [ ] Primary and hot backup engines consuming the same sequenced stream (deterministic state machine replication)
- [ ] Acknowledge to clients only after backup has the input (configurable)
- [ ] Failover: heartbeat detection, fencing token, backup promotion, client reconnection
- [ ] State-hash comparison between primary and backup every N events

**Verify**
- [ ] Chaos tests: kill primary, partition network, delay backup — no lost acked orders, no duplicate fills
- [ ] Failover time histogram

**Stretch**
- Raft-based sequencer group; Aeron Cluster comparison

**Read**
- Diego Ongaro & John Ousterhout, "In Search of an Understandable Consensus Algorithm" (Raft, USENIX ATC 2014)
- Fred Schneider, "Implementing Fault-Tolerant Services Using the State Machine Approach: A Tutorial" (1990)
- Real Logic, Aeron Cluster documentation

**Exit criteria:** primary failure mid-session recovers within target with zero acked-order loss.

## OB-15 — Formal invariants & model checking [Expert] (~2 weeks)

**Concepts**
- Specifying safety properties; model checking small state spaces
- Where formal methods pay off: matching rules, recovery, failover protocol

**Build**
- [ ] TLA+ spec of the matching rules (small price/qty domains) with invariants: no crossed book after match, conservation, priority
- [ ] TLA+ spec of the primary/backup failover protocol (OB-14)
- [ ] Map spec invariants to runtime assertions in C++

**Verify**
- [ ] TLC model checker runs clean; introduce a known bug and see it found

**Stretch**
- Trace validation: check real engine traces against the spec

**Read**
- Leslie Lamport, *Specifying Systems*
- Hillel Wayne, *Practical TLA+*
- Newcombe et al., "How Amazon Web Services Uses Formal Methods" (CACM 2015)

**Exit criteria:** both specs model-checked with invariants mirrored in code.

## OB-16 — Derivatives books: options & implied orders [Expert, conceptual + prototype] (~2 weeks)

**Concepts**
- Option chains: thousands of instruments per underlying; quote-driven markets and mass quotes
- Spread / combination instruments; implied-in and implied-out orders
- Market-maker protections (quote throttles, mass cancel on fills)

**Build**
- [ ] Mass-quote handling: replace many quotes in one command efficiently
- [ ] Calendar-spread instrument with implied-out prices into the legs (prototype, two legs)
- [ ] Market-maker protection: cancel all quotes after N fills within T

**Verify**
- [ ] Implied price consistency tests (leg books vs spread book)
- [ ] Mass-quote throughput benchmark

**Stretch**
- Implied-in matching across three instruments

**Read**
- CME Group, implied pricing documentation
- John C. Hull, *Options, Futures, and Other Derivatives* (instrument background)

**Exit criteria:** prototype engine trades a spread against its legs with correct implied prices.

---

## Common pitfalls

- Using `double` for prices and comparing with `==`
- Forgetting that modify-down keeps priority but modify-up or price change loses it
- Leaving empty levels in the book or stale best-price pointers after the last order leaves
- Benchmarking on synthetic uniform prices — real flow concentrates near the touch
- Trusting the fast book without a differential oracle
- Non-determinism from hash-map iteration order, wall-clock time or uninitialised memory
- Snapshot taken while matching mutates state (torn snapshot)
- Applying Binance diffs without the snapshot/sequence handshake
- Acknowledging orders before they are durable/replicated, then losing them on failover

## Deliverables & portfolio artifacts

- `engines/orderbook/`: reference book, fast L3 book, L2 view, consolidated book
- `engines/matching/`: matching engine with order types, auctions, pluggable allocation, journal, recovery, HA
- `BENCHMARKS.md` with design comparison and the target-metrics table filled in
- Differential/fuzz test suite running in CI
- TLA+ specs in `docs/specs/`
- Write-ups: "Building an order book that does 50 ns adds", "Event-sourced matching engine", "Failover without losing an order"

## Interview talking points

- Why a price ladder plus a hierarchical bitmap beats `std::map` near the touch, with numbers
- How differential testing against a naive oracle caught real bugs
- Priority rules for modify/replace and why exchanges choose them
- How the auction uncross picks the equilibrium price
- Event sourcing + snapshots: recovery design and crash-injection results
- Deterministic state-machine replication and what makes it break
- What you learned from model-checking the matching rules
- Trade-offs between FIFO and pro-rata for market makers
