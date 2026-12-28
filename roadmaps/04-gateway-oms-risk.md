# Track GW — Market Gateway, OMS & Risk (~23 weeks: 9 core + 14 advanced/expert)

> Directories: `engines/` (gateway, OMS, risk), `applications/` (wiring) · Back to [master roadmap](../ROADMAP.md)

Goal: talk to the outside world safely — receive market data, send orders, track their state, and block anything dangerous before it leaves the process. **Use exchange testnets / the internal simulated exchange only; no live money, no live keys in the repo.**

**Prerequisites:** LL-4..LL-7, OB-1, OB-5 (for the simulated exchange). Advanced milestones also need DP-4 (streaming) and INF-7 (observability).

**Levels:** Core (GW-1..GW-5) → Advanced (GW-6..GW-10) → Expert (GW-11..GW-13). Core gives you a working, safe paper-trading path; Advanced makes it multi-venue and auditable; Expert makes it highly available and protocol-complete.

## Target metrics

| Metric | Core target | Advanced/Expert target |
|---|---|---|
| Feed handler: wire → normalized event (p99, in-process) | < 50 µs | < 10 µs |
| Sequence-gap detection → book resynced | < 2 s | < 500 ms |
| Pre-trade risk check latency (p99) | < 5 µs | < 1 µs |
| Order send → internal ack recorded (sim exchange, p99) | < 200 µs | < 50 µs |
| OMS state transitions with invalid ordering accepted | 0 | 0 (fuzzed) |
| Rate-limit violations against venue limits (24h run) | 0 | 0 |
| Reconciliation mismatches left unexplained at end of day | 0 | 0 |
| Gateway failover: primary dies → standby accepting orders | — | < 5 s, no duplicate orders |
| Kill switch: trigger → all open orders canceled (sim) | < 1 s | < 100 ms |

---

## GW-1 — Market-data feed handlers [Core] (~2 weeks)

**Concepts**
- Snapshot + incremental (diff) model; sequence numbers (`U`/`u` update ids on Binance), first-update alignment rules
- Push vs pull feeds; WebSocket framing, ping/pong, server-initiated disconnects (24h connection limits)
- Exchange timestamp vs local receive timestamp; clock sync (NTP/chrony, PTP conceptually)

**Build**
- [ ] WebSocket feed handler for 1–2 crypto venues (e.g. Binance spot/USDⓈ-M testnet, Bybit testnet)
- [ ] Depth sync state machine: `Connecting → Buffering → SnapshotFetched → Synced → GapDetected → Resyncing`
- [ ] Normalize trades / L2 diffs / snapshots into internal events (DP-1 schema), stamped with exchange and receive time
- [ ] Gap detection, resync, reconnect with exponential backoff + jitter
- [ ] Heartbeats and stale-feed detection (no update for N ms on an active symbol → mark stale)
- [ ] Publish to in-process SPSC queue (LL-4) and to Redpanda/Kafka (DP-4)
- [ ] Per-symbol metrics: msgs/s, gaps, resyncs, staleness, receive latency (INF-7)

**Verify**
- [ ] Recorded-session replay test: feed handler output == reference book built offline
- [ ] Fault injection: drop/duplicate/reorder messages, kill the socket mid-stream → book always resyncs to a correct state
- [ ] Benchmark parse + normalize per message (target in *Target metrics*)

**Stretch**
- Multiple redundant connections per venue, take the first-arriving copy of each sequence number (A/B line arbitration, as in multicast feeds)
- simdjson-based parsing

**Read**
- Exchange API docs for "how to manage a local order book correctly" (Binance, Bybit)
- Harris, *Trading and Exchanges* — chapters on market data and market structure

**Exit criteria:** a 24h testnet session with forced disconnects produces a gap-free normalized stream with every resync logged and measured.

## GW-2 — Order entry gateway [Core] (~2 weeks)

**Concepts**
- REST vs WebSocket order APIs; request signing (HMAC-SHA256, Ed25519 keys), `recvWindow` and clock skew
- Idempotency: client order id as the dedup key; "unknown" outcome after timeout
- Venue rate limits: request weight, order count per 10s / per day, IP vs account limits

**Build**
- [ ] Gateway interface (`send_new`, `send_cancel`, `send_replace`, `cancel_all`) shared with the simulated exchange (GW-5)
- [ ] Signing module with keys loaded from env / secret store only (INF-5); never logged
- [ ] Rate-limit accounting from venue response headers + local model
- [ ] Idempotent client order ids (`<session>-<strategy>-<seq>`), persisted before send
- [ ] Timeout handling: order in `Unknown` state → query by client id → resolve
- [ ] Map venue responses/errors → internal execution reports and reject codes
- [ ] User-data stream (WS) for fills/acks; listen-key keepalive

**Verify**
- [ ] Contract tests against the sim exchange and a recorded testnet session
- [ ] Inject timeouts after the venue accepted the order → no duplicate order created
- [ ] Error-code coverage table: every documented venue reject maps to an internal reason

**Stretch**
- Order entry over WebSocket API where the venue supports it; compare latency vs REST
- Connection pooling and keep-alive tuning

**Read**
- Venue REST/WS trading API docs (testnet sections)
- Kleppmann, *Designing Data-Intensive Applications* — idempotence and exactly-once discussion

**Exit criteria:** new/cancel/replace work on testnet; a forced timeout never produces a duplicate or an untracked order.

## GW-3 — Order Management System [Core] (~2 weeks)

**Concepts**
- Order state machine and the FIX `OrdStatus` / `ExecType` model as a vocabulary
- Event sourcing: OMS state = fold over an append-only journal of events
- Positions: average cost vs FIFO lots, realized vs unrealized PnL, fees in quote vs base asset

**Build**
- [ ] State machine: `PendingNew → New → PartiallyFilled → Filled / Canceled / Rejected / Expired`, plus `PendingCancel`, `PendingReplace`
- [ ] Explicit transition table; illegal transitions raise and are counted, never silently applied
- [ ] Handle out-of-order and duplicate reports (fill before ack, fill after cancel request)
- [ ] Journal every inbound/outbound event with the LL-5 journal library (fsync policy documented)
- [ ] Recovery: rebuild OMS state by replaying the journal on startup
- [ ] Position and cash tracking per instrument and per strategy; fee accounting
- [ ] Reconciliation against venue open orders / balances on startup and periodically

**Verify**
- [ ] Property-based tests: random permutations of valid event streams → same final state
- [ ] Fuzz the transition table; 0 accepted illegal transitions
- [ ] Crash test: kill -9 mid-session, restart, replay → state equals venue state

**Stretch**
- Snapshot + journal compaction for fast restart
- Parent/child orders (algo order owns child orders)

**Read**
- FIX Protocol specification — Order State Changes appendix
- Fowler, "Event Sourcing" (martinfowler.com article)

**Exit criteria:** OMS survives crash/restart with exact state recovery and reconciles cleanly against testnet.

## GW-4 — Pre-trade risk [Core] (~1 week)

**Concepts**
- Pre-trade vs at-trade vs post-trade risk
- SEC Rule 15c3-5 (Market Access Rule) as the reference model for mandatory pre-trade controls
- Fail-closed design: missing config, stale reference price, or unknown instrument → reject

**Build**
- [ ] Checks: max order qty/notional, max position, max open orders, order-rate throttle, price band vs reference price (fat finger), daily loss limit
- [ ] Per-strategy and global limits; limits loaded from config with validation
- [ ] Kill switch: cancel-all + block new orders, triggerable by API, CLI, and automatic breach
- [ ] Risk decisions journaled with the reason code
- [ ] Branch-light, allocation-free hot path

**Verify**
- [ ] Unit test per check, including boundaries (exactly at limit)
- [ ] "Risk config missing / stale price" → everything rejected
- [ ] Benchmark: p99 check latency (target table)

**Stretch**
- Hot-reload limits with versioning and audit
- Two-person rule (config change requires approval) — simulated

**Read**
- SEC Rule 15c3-5 adopting release (Risk Management Controls for Brokers or Dealers with Market Access)
- FIA, "Best Practices for Automated Trading Risk Controls and System Safeguards"

**Exit criteria:** every order passes through risk; fault-injection tests prove fail-closed behaviour.

## GW-5 — Simulated exchange [Core] (~2 weeks)

**Concepts**
- Why a sim is the integration-test backbone; determinism and seeded randomness
- Modelling venue behaviour: latency, jitter, rejects, rate limits, partial fills, disconnects

**Build**
- [ ] Wrap the matching engine (OB-5) behind the same gateway interface as a real venue
- [ ] Configurable latency distributions, jitter, reject probabilities, rate limits
- [ ] Inject historical liquidity from replay data (DP-3) so strategies trade against a realistic book
- [ ] Chaos mode: random disconnects, delayed acks, duplicate fills
- [ ] Used by paper trading (APP-1) and CI integration tests

**Verify**
- [ ] Same seed → byte-identical session log
- [ ] Gateway + OMS + risk integration suite runs green in CI against the sim

**Stretch**
- Venue "personalities" (Binance-like vs Bybit-like error codes and limits)

**Read**
- Your own OB-5 design doc; exchange matching rules docs (e.g. CME Globex matching algorithms overview)

**Exit criteria:** full order lifecycle tests run deterministically in CI without network access.

## GW-6 — FIX protocol & FIX engine [Advanced] (~2 weeks)

**Concepts**
- FIX session layer: Logon, Heartbeat, TestRequest, ResendRequest, SequenceReset (GapFill), Logout
- Application layer: NewOrderSingle, OrderCancelRequest, OrderCancelReplaceRequest, ExecutionReport
- Tag=value encoding, checksum, body length; FIXT 1.1 and SBE/FIX binary encodings conceptually

**Build**
- [ ] First pass with QuickFIX (or QuickFIX/n / QuickFIX/J) acceptor + initiator
- [ ] Then your own minimal FIX engine: zero-copy tag parser (LL-6), session state machine, persistent sequence store
- [ ] FIX front-end for your sim exchange (acceptor) and OMS (initiator)
- [ ] Resend/gap-fill handling on reconnect

**Verify**
- [ ] Interop: your engine ↔ QuickFIX, both directions
- [ ] Fuzz the parser; benchmark parse throughput (msgs/s)
- [ ] Sequence-gap scenarios recover without lost or duplicated orders

**Stretch**
- FIX drop-copy session (feeds GW-8)
- Simple Binary Encoding (SBE) codec

**Read**
- FIX Trading Community, FIX 4.4 / FIX 5.0 SP2 specifications and FIX Session Protocol
- QuickFIX documentation

**Exit criteria:** your own FIX engine interoperates with QuickFIX and survives sequence-gap recovery.

## GW-7 — Venue throttling & connection management [Advanced] (~1 week)

**Concepts**
- Token bucket vs leaky bucket vs sliding window; weighted requests
- Priority classes: cancels must never be starved by new orders

**Build**
- [ ] Per-venue, per-account, per-endpoint token buckets mirroring venue limits
- [ ] Priority queues: cancel > replace > new
- [ ] Backpressure to strategies (reject-with-reason instead of silent queueing)
- [ ] Multiple sessions per venue with load balancing

**Verify**
- [ ] 24h soak test against sim with venue-like limits → 0 limit violations
- [ ] Burst test: cancel-all during a new-order storm completes within target

**Stretch**
- Adaptive limits learned from venue response headers

**Read**
- Venue rate-limit documentation; Tanenbaum, *Computer Networks* — traffic shaping (token bucket)

**Exit criteria:** cancels are never delayed by rate limits, and no venue limit is breached under stress.

## GW-8 — Drop-copy, post-trade & reconciliation [Advanced] (~2 weeks)

**Concepts**
- Drop-copy: an independent copy of executions used to verify your own view
- Trade breaks, busted trades, fee/rebate reconciliation, end-of-day statements

**Build**
- [ ] Independent drop-copy consumer (venue user-data stream on a separate connection, or FIX drop-copy)
- [ ] Three-way reconciliation: OMS fills ↔ drop-copy fills ↔ venue trade history (REST)
- [ ] Balance and position reconciliation with tolerance rules
- [ ] Break report: unmatched, quantity/price mismatch, fee mismatch; alert on any break
- [ ] Post-trade store (DP sink) for TCA and accounting

**Verify**
- [ ] Inject synthetic breaks into the sim → every break detected and classified
- [ ] End-of-day reconciliation job runs automatically (DP-7 orchestration)

**Stretch**
- Transaction cost analysis (TCA): implementation shortfall, markouts per order (links QR-7)

**Read**
- Harris, *Trading and Exchanges* — clearing and settlement chapters

**Exit criteria:** an end-of-day report proves OMS, drop-copy and venue agree, or explains every difference.

## GW-9 — At-trade risk & real-time margin for perpetuals [Advanced] (~2 weeks)

**Concepts**
- Perpetual futures: mark price vs last price, funding rate, isolated vs cross margin
- Initial/maintenance margin, leverage tiers, liquidation price formula per venue
- Greeks-free but path-dependent risk: funding accrual, auto-deleveraging (ADL)

**Build**
- [ ] Real-time margin engine as a shared library (`libs/margin`, also used by BT-11): equity, used margin, available margin, margin ratio per account; cross and isolated modes
- [ ] Liquidation price calculator matching the venue's documented formula
- [ ] Funding PnL accrual at funding timestamps
- [ ] At-trade checks: post-fill margin ratio, distance to liquidation, max leverage
- [ ] Automatic de-risking: reduce-only mode when margin ratio crosses thresholds

**Verify**
- [ ] Liquidation price matches testnet UI/API values within tick tolerance on N test positions
- [ ] Scenario tests: price shocks ±5/10/20% → correct margin calls and de-risk actions

**Stretch**
- Portfolio margin / cross-asset netting; VaR-based limits (links QR-6)

**Read**
- Venue documentation on margin, mark price, funding and liquidation (Binance USDⓈ-M, Bybit)
- Hull, *Options, Futures, and Other Derivatives* — futures margining chapters

**Exit criteria:** margin and liquidation figures match the venue, and de-risking triggers before any simulated liquidation.

## GW-10 — Multi-venue positions & smart order routing [Advanced] (~2 weeks)

**Concepts**
- Consolidated book across venues; fee-adjusted effective price
- SOR strategies: best price, liquidity sweep, split by displayed depth, fill-probability weighting
- Latency differences between venues; stale-quote risk and latency arbitrage awareness

**Build**
- [ ] Use the OB-12 consolidated book as the routing view (no separate consolidation here)
- [ ] Global position/exposure aggregated across venues and accounts
- [ ] SOR v1: route to best fee-adjusted price; v2: sweep across venues by depth
- [ ] Venue health scoring (latency, reject rate, staleness) feeding routing decisions
- [ ] Routing decisions journaled for later TCA

**Verify**
- [ ] Backtest SOR on recorded multi-venue data vs single-venue baseline: effective price improvement in bps
- [ ] Stale-venue test: a frozen feed is excluded from routing within the staleness threshold

**Stretch**
- Learned fill-probability model per venue (links ML track)

**Read**
- Cartea, Jaimungal & Penalva, *Algorithmic and High-Frequency Trading* — order routing / execution chapters
- Budish, Cramton & Shim, "The High-Frequency Trading Arms Race" (QJE, 2015)

**Exit criteria:** SOR shows measurable price improvement over single-venue execution on replayed data.

## GW-11 — High availability & state recovery [Expert] (~2 weeks)

**Concepts**
- Primary/standby, leader election, fencing tokens; split-brain is the worst outcome
- Deterministic state machines + replicated journal (Raft-style ideas, Aeron Cluster as a reference design)
- Cancel-on-disconnect features at venues as a safety net

**Build**
- [ ] Reuse the OB-14 replication & fencing mechanism (sequenced journal + hot standby) for OMS/gateway state — do not build a second one
- [ ] Standby replays journal continuously and stays hot
- [ ] Gateway-specific failover concerns: old primary must not send to the venue after demotion (OB-14 fencing token checked before every venue send)
- [ ] On takeover: reconcile with venue, cancel orders in unknown state, then resume
- [ ] Enable venue cancel-on-disconnect / dead-man's switch where available (testnet)

**Verify**
- [ ] Chaos tests: kill primary during order bursts, partition the network → no duplicate orders, failover within target
- [ ] Jepsen-style history check on the order log (every client order id sent at most once)

**Stretch**
- Active/active across two hosts with per-symbol ownership

**Read**
- Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (Raft)
- Kleppmann, *Designing Data-Intensive Applications* — replication, fencing tokens
- Aeron / Aeron Cluster documentation

**Exit criteria:** repeated chaos failovers produce zero duplicate or orphaned orders.

## GW-12 — Audit trail & compliance concepts [Expert] (~1 week)

**Concepts**
- Why regulators require complete, time-ordered, tamper-evident order records
- MiFID II RTS 25 (clock synchronisation) and RTS 6 (algorithmic trading controls); SEC Rule 613 (Consolidated Audit Trail) — concepts only
- Order-to-trade ratios, message-rate controls

**Build**
- [ ] Define the order-lifecycle audit fields and compliance reports on top of the APP-7 audit log (APP-7 owns storage and hash chaining)
- [ ] Every order event carries: strategy id, decision timestamp, risk decision, gateway send time, venue ack time
- [ ] Clock-sync monitoring with max-drift alert
- [ ] Reports: order-to-trade ratio, rejects by reason, kill-switch events

**Verify**
- [ ] Modify one journal byte → verification fails at that entry
- [ ] Reconstruct the full lifecycle of any order from the audit log alone

**Stretch**
- Export audit records to the lakehouse (DP-11) for long-term retention

**Read**
- ESMA, MiFID II RTS 6 and RTS 25 texts
- SEC Rule 613 overview (Consolidated Audit Trail)

**Exit criteria:** any order's lifecycle can be reconstructed and integrity-verified from the audit trail.

## GW-13 — Gateway latency engineering [Expert] (~2 weeks)

**Concepts**
- Tick-to-trade: market data in → decision → order out
- Where latency hides: TLS, JSON, syscalls, allocations, cross-core hops, GC in other services
- Kernel bypass (DPDK, OpenOnload, ef_vi) and colocation — concepts and trade-offs

**Build**
- [ ] Tick-to-trade instrumentation with timestamps at every hop (LL-1)
- [ ] Single-threaded pinned pipeline variant: feed → book → strategy → risk → encoder
- [ ] Pre-allocated, pre-serialized order templates (patch price/qty only)
- [ ] Persistent TLS sessions, connection warm-up

**Verify**
- [ ] Tick-to-trade histogram against the sim exchange on loopback; publish p50/p99/p99.9
- [ ] Before/after report for each optimization with `perf` evidence

**Stretch**
- Experiment with `io_uring` or a userspace TCP stack on Linux

**Read**
- Ghosh, *Building Low Latency Applications with C++*
- Mechanical Sympathy blog / LMAX Disruptor paper (Thompson et al., "Disruptor: High performance alternative to bounded queues")

**Exit criteria:** a documented tick-to-trade budget with measured numbers for each hop.

---

## Common pitfalls

- Treating a timeout as "order not placed" → duplicate orders. Timeouts mean *unknown*; resolve before retrying.
- Cancels queued behind new orders in the rate limiter.
- Fill arriving before ack (or after cancel) crashing the state machine.
- Risk checks that fail open when config or reference price is missing.
- Using `double` for price/qty in the OMS; rounding drift breaks reconciliation.
- Logging API secrets or signatures.
- Book resync logic that works on a happy path but not after a reconnect mid-snapshot.
- Testing only against live testnet (flaky) instead of a deterministic sim.

## Deliverables & portfolio artifacts

- Gateway + OMS + risk library with a single venue-agnostic interface
- Deterministic simulated exchange used by CI
- Your own FIX engine interoperating with QuickFIX
- Crash/failover chaos-test report (zero duplicate orders)
- End-of-day reconciliation and TCA report samples
- Tick-to-trade latency budget with histograms

## Interview talking points

- How you guarantee at-most-once order submission across timeouts, crashes and failovers
- OMS as an event-sourced state machine; how out-of-order reports are handled
- Pre-trade risk design: fail-closed, latency budget, kill switch, Rule 15c3-5 alignment
- Order book sync from snapshot + diffs and gap recovery
- Rate limiting with cancel priority; why it matters during market stress
- Perp margin and liquidation math and how you validated it against the venue
- Where tick-to-trade latency went and what each optimization bought
