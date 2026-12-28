# QuantForge — Master Roadmap (6-month plan)

QuantForge is a learning-driven, end-to-end quant trading stack: from hand-built C++ containers up to an order book, gateway, backtester, a market-making strategy, an ML baseline and a paper-trading application.

**Time box: 26 weeks (6 months), full-time pace (~6–7 h/day, ~40–45 h/week), one person.** The track files in [`roadmaps/`](roadmaps/) stay as the detailed reference (they describe everything up to Expert level and their week estimates assume a part-time pace). This file decides **what is in the 6 months and in what order**; everything else is in the [backlog](#backlog--after-the-6-months).

## How the plan is compressed

1. **One end-to-end path, not twelve tracks.** The 6 months build one vertical slice: C++ containers → low-latency libs → L3 order book & matching → feed/gateway/OMS/risk → event-driven backtester → market-making strategy → paper trading. GPU, LLM, fundamentals/document crawling and most Advanced/Expert milestones are deferred.
2. **STL only where it is used later.** The Mini-STL is cut from 24 weeks to 7: only the containers the order book, low-latency libs and backtester actually depend on.
3. **"Lite" milestones.** For every in-scope milestone do **Build + Verify + Exit criteria**. Skip **Stretch**; treat **Read** as optional (one source max). Target-metric tables are aspirations, not gates — measure and record, don't chase them.
4. **Two lanes per week.** A **main lane** (C++, ~80% of the time) and a **side lane** (Python data/research, ~1–1.5 h/day) so data and research are ready when the engine needs them.
5. **One week = one Friday demo.** Each week ends with something that runs and a 5-line write-up. If a week is not done by Sunday, apply the [cut rules](#if-you-fall-behind) — don't let the calendar slide.

## Tracks — what is in scope

| ID  | Track | Roadmap | In the 6 months | Deferred |
|-----|-------|---------|-----------------|----------|
| STL | Mini-STL from scratch | [00-mini-stl.md](roadmaps/00-mini-stl.md) | Weeks 1–5, 10–14, 17, 20, 23 + mini capstone | 6–9, 15–16, 18–19, 21–22, 25–36 |
| INF | Infrastructure & tooling | [01-infra-tooling.md](roadmaps/01-infra-tooling.md) | INF-1 … INF-4, INF-7 (lite) | INF-5, INF-6, INF-8 … INF-17 |
| LL  | Low-latency core | [02-low-latency-core.md](roadmaps/02-low-latency-core.md) | LL-1 … LL-8 | LL-9 … LL-16 |
| OB  | Order book & matching | [03-orderbook-matching-engine.md](roadmaps/03-orderbook-matching-engine.md) | OB-1 … OB-8 | OB-9 … OB-16 |
| GW  | Gateway, OMS & risk | [04-gateway-oms-risk.md](roadmaps/04-gateway-oms-risk.md) | GW-1 … GW-5 | GW-6 … GW-13 |
| DP  | Data platform | [05-data-platform.md](roadmaps/05-data-platform.md) | DP-1 … DP-3 (side lane), DP-4 (lite) | DP-5 … DP-21 (incl. fundamentals/documents) |
| BT  | Backtesting | [06-backtesting.md](roadmaps/06-backtesting.md) | BT-1 … BT-5, BT-6 (walk-forward only) | BT-7 … BT-16 |
| QR  | Quant research | [07-quant-research.md](roadmaps/07-quant-research.md) | QR-1 … QR-4 | QR-5 … QR-17 |
| ML  | ML platform | [08-ml-platform.md](roadmaps/08-ml-platform.md) | ML-1, ML-3, ML-5 (lite) | ML-2 (full), ML-4, ML-6 … ML-16 |
| GPU | GPU compute | [09-gpu-compute.md](roadmaps/09-gpu-compute.md) | — | all |
| APP | Applications | [10-applications.md](roadmaps/10-applications.md) | APP-1, APP-2, APP-3 (lite) | APP-4 … APP-13 |
| LLM | Financial text & LLMs | [11-llm-financial-text.md](roadmaps/11-llm-financial-text.md) | — | all |

## Dependencies

```mermaid
flowchart LR
    STL[STL: Mini-STL] --> LL[LL: Low-latency core]
    STL --> GPU[GPU: compute & handler]
    INF[INF: Infra & tooling] --> DP[DP: Data platform]
    LL --> OB[OB: Order book & matching]
    LL --> GW[GW: Gateway, OMS, risk]
    OB --> GW
    OB --> BT[BT: Backtesting]
    DP --> BT
    DP --> QR[QR: Quant research]
    BT --> QR
    DP --> ML[ML: ML platform]
    BT --> ML
    QR --> ML
    GPU --> ML
    GW --> APP[APP: Applications]
    BT --> APP
    ML --> APP
    DP --> LLM[LLM: Financial text & LLMs]
    ML --> LLM
    GPU --> LLM
    LLM --> QR
    LLM --> APP
```

GPU and LLM are deferred, so in the 6-month plan the ML → APP edge is a plain CPU model (gradient boosting) and LLM → QR/APP does not exist yet.

### Execution order — 26-week plan (milestone level)

Solid arrows = "must be done before". Dotted arrows = "reuses code from" (see [ownership map](#ownership-map--one-owner-per-building-block)). Blue = main lane (C++), green = side lane (Python), orange = milestone gates.

```mermaid
flowchart TB
    subgraph P1["Phase 1 · weeks 1–7 · Foundations"]
        direction TB
        INF13["INF-1..3<br/>build · tests · CI<br/><i>w1</i>"]
        STLa["STL 1–5<br/>memory · vector · unique_ptr · list<br/><i>w1–3</i>"]
        STLb["STL 10–13<br/>RB-tree · map · hash map<br/><i>w4–5</i>"]
        STLc["STL 14 · 17 · 20 · 23<br/>expected · function · allocators · concurrency<br/><i>w6–7</i>"]
        QR12["QR-1, QR-2<br/>microstructure · statistics<br/><i>w1–6</i>"]
        DP13["DP-1..3<br/>schema · ingestion · Parquet<br/><i>w3–5</i>"]
        BT1["BT-1<br/>vectorized backtester<br/><i>w7–8</i>"]
        INF13 --> STLa --> STLb --> STLc
        INF13 --> DP13 --> BT1
        QR12 --> BT1
    end
    M1{{"M1 · w7"}}
    STLc --> M1
    DP13 --> M1

    subgraph P2["Phase 2 · weeks 8–13 · Market core"]
        direction TB
        LL12["LL-1, LL-2<br/>clock · histogram · primitives<br/><i>w8</i>"]
        LL34["LL-3, LL-4<br/>memory pool · lock-free queues<br/><i>w9</i>"]
        OB12["OB-1, OB-2<br/>invariants · reference book<br/><i>w10</i>"]
        OB34["OB-3, OB-4<br/>fast L3 book · differential tests<br/><i>w11–12</i>"]
        OB5["OB-5<br/>matching engine<br/><i>w13</i>"]
        QR3["QR-3<br/>alpha workflow<br/><i>w9–10</i>"]
        ML1["ML-1<br/>purged CV · leakage<br/><i>w13–14</i>"]
        LL12 --> LL34 --> OB12 --> OB34 --> OB5
    end
    M1 --> LL12
    BT1 --> QR3 --> ML1
    M2{{"M2 · w13"}}
    OB5 --> M2

    subgraph P3["Phase 3 · weeks 14–19 · Trading stack"]
        direction TB
        LL56["LL-5, LL-6<br/>logger · journal · binary protocol<br/><i>w14</i>"]
        LL78["LL-7, LL-8<br/>networking · threading<br/><i>w15</i>"]
        GW1["GW-1 + OB-7<br/>testnet feed · book building<br/><i>w16</i>"]
        GW23["GW-2, GW-3<br/>order gateway · OMS<br/><i>w17</i>"]
        GW45["GW-4, GW-5<br/>risk · kill switch · sim exchange<br/><i>w18</i>"]
        OB68["OB-6, OB-8<br/>publisher · perf pass<br/><i>w19</i>"]
        DP4["DP-4 lite<br/>record live data<br/><i>w16–17</i>"]
        QR4p["QR-4 prototype<br/>MM in vectorized BT<br/><i>w11–15</i>"]
        LL56 --> LL78 --> GW1 --> GW23 --> GW45 --> OB68
        GW1 --> DP4
    end
    M2 --> LL56
    OB5 -. reused as .-> GW45
    LL56 -. journal .-> GW23
    QR3 --> QR4p
    M3{{"M3 · w19"}}
    GW45 --> M3

    subgraph P4["Phase 4 · weeks 20–24 · Backtest, strategy & ML"]
        direction TB
        BT23["BT-2, BT-3<br/>event-driven core · replay<br/><i>w20</i>"]
        BT45["BT-4 lite, BT-5<br/>latency/queue fills · metrics<br/><i>w21</i>"]
        QR4["QR-4<br/>market-making strategy<br/><i>w22</i>"]
        ML35["ML-3, ML-5 lite<br/>gradient boosting · run tracking<br/><i>w23</i>"]
        BT6["BT-6 lite<br/>walk-forward · sensitivity<br/><i>w24</i>"]
        BT23 --> BT45 --> QR4 --> BT6
        ML35 --> BT6
    end
    M3 --> BT23
    OB5 -. matching .-> BT23
    DP4 --> BT23
    QR4p --> QR4
    ML1 --> ML35
    M4{{"M4 · w24"}}
    BT6 --> M4

    subgraph P5["Phase 5 · weeks 25–26 · Capstone"]
        direction TB
        APP12["APP-1, APP-2 + INF-4<br/>paper trading · runner · compose<br/><i>w25</i>"]
        APP3["INF-7 + APP-3 lite<br/>metrics · dashboard · 7-day run<br/><i>w26</i>"]
        APP12 --> APP3
    end
    M4 --> APP12
    QR4 -. same strategy .-> APP12
    M5{{"M5 · Capstone · w26"}}
    APP3 --> M5

    classDef main fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef side fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef gate fill:#ffedd5,stroke:#ea580c,color:#7c2d12,font-weight:bold
    class INF13,STLa,STLb,STLc,LL12,LL34,OB12,OB34,OB5,LL56,LL78,GW1,GW23,GW45,OB68,BT23,BT45,QR4,ML35,BT6,APP12,APP3 main
    class QR12,DP13,BT1,QR3,ML1,DP4,QR4p side
    class M1,M2,M3,M4,M5 gate
```

---

## Calendar — 26 weeks

Main lane = C++ / systems. Side lane = Python data & research (~1–1.5 h/day).

### Phase 1 — Foundations (weeks 1–7)

| Week | Main lane | Side lane |
|------|-----------|-----------|
| 1 | INF-1 … INF-3 (CMake presets, GoogleTest + Google Benchmark, sanitizers, CI) · STL week 1 (raw memory & lifetime) | QR-1 reading: microstructure basics |
| 2 | STL weeks 2–3: `vector<T>` complete | QR-1 continued |
| 3 | STL weeks 4–5: `unique_ptr`, `list` | DP-1: market & event schema |
| 4 | STL weeks 10–11: red-black tree, `set`/`map` | DP-2: historical ingestion (Binance L2/trades, one symbol) |
| 5 | STL weeks 12–13: Robin Hood hash map | DP-3: Parquet storage layout, query with DuckDB/Polars |
| 6 | STL weeks 14, 17, 20: `optional`/`expected`, `function`, arena/pool allocators | QR-2: statistics toolkit |
| 7 | STL week 23: concurrency (blocking queue, thread pool, TSan) · mini capstone: one library, ASan/UBSan/TSan clean, benchmarks vs `std` for `vector`, hash map, arena | BT-1: vectorized backtester |

**Milestone M1 (end of week 7):** Mini-STL subset sanitizer-clean with a benchmark table vs `std`; one symbol of historical L2/trade data in Parquet and queryable; CI green.

### Phase 2 — Market core (weeks 8–13)

| Week | Main lane | Side lane |
|------|-----------|-----------|
| 8 | LL-1 time & measurement, LL-2 domain primitives (set up WSL2/Linux now) | BT-1 continued: first toy signals |
| 9 | LL-3 hot-path memory, LL-4 SPSC/MPSC lock-free queues | QR-3: alpha research workflow |
| 10 | OB-1 domain model & invariants, OB-2 reference book | QR-3 continued |
| 11 | OB-3 fast L3 book | QR-4 reading: market making (Avellaneda–Stoikov) |
| 12 | OB-3 finish + OB-4 differential/property tests vs reference | Export replay files from Parquet for the C++ book |
| 13 | OB-5 matching engine (price-time priority) | ML-1: financial ML pitfalls, purged CV |

**Milestone M2 (end of week 13):** recorded market data replays through your fast L3 book (built on your own containers) and matches the reference book exactly; matching engine passes scenario tests.

### Phase 3 — Trading stack (weeks 14–19)

| Week | Main lane | Side lane |
|------|-----------|-----------|
| 14 | LL-5 async logger & journal, LL-6 binary protocols (one simple format) | ML-1 continued |
| 15 | LL-7 networking (TCP/WebSocket client), LL-8 threading model | QR-4: prototype MM in the vectorized backtester |
| 16 | GW-1 Binance testnet feed handler (snapshot + diff, gaps, resync) + OB-7 feed-driven book building | DP-4 (lite): record live testnet data to Parquet |
| 17 | GW-2 order entry gateway, GW-3 OMS (state machine, journaled) | DP-4 continued |
| 18 | GW-4 pre-trade risk + kill switch, GW-5 simulated exchange (reuses OB-5) | — |
| 19 | OB-6 market-data publisher (lite), OB-8 performance pass (perf, flame graph, latency histogram) | — |

**Milestone M3 (end of week 19):** live testnet data → own book; orders go through gateway → OMS → risk → simulated exchange or testnet; kill switch tested.

### Phase 4 — Backtest, strategy & ML (weeks 20–24)

| Week | Main lane | Side lane |
|------|-----------|-----------|
| 20 | BT-2 event-driven core (C++), BT-3 market replay | — |
| 21 | BT-4 (lite): latency model + simple queue-position fills · BT-5 metrics & reports | — |
| 22 | QR-4: market-making strategy in the event-driven backtester (same strategy interface as live) | — |
| 23 | ML-3 baselines: features from the book, gradient boosting with purged CV; ML-5 (lite): log runs + config hash | — |
| 24 | BT-6 (lite): walk-forward + parameter sensitivity for the MM strategy, with and without the ML signal | — |

**Milestone M4 (end of week 24):** the MM strategy runs in the event-driven backtester with latency/queue modelling; walk-forward results reported honestly (including if the ML signal does not help).

### Phase 5 — Capstone (weeks 25–26)

| Week | Main lane |
|------|-----------|
| 25 | APP-1 paper trading service + APP-2 strategy runner (same strategy binary as the backtest) · INF-4 docker-compose for the whole stack |
| 26 | INF-7 + APP-3 (lite): Prometheus metrics + one Grafana dashboard (PnL, position, latency, rejects) · start the 7-day unattended run · write-up |

**Milestone M5 — Capstone (end of week 26):** live testnet market data → own book → strategy (+ optional ML signal) → risk → testnet / simulated exchange, monitored, with a backtest-vs-paper comparison for the same days.

### If you fall behind

Cut in this order — never cut tests or sanitizers:

1. Side-lane reading (QR-1/QR-2 become "skim one chapter").
2. ML (week 23) → the strategy ships without the ML signal.
3. OB-6 publisher and the OB-8 performance pass → keep only the latency histogram.
4. STL weeks 14/17 → use `std::optional`/`std::function` instead.
5. APP-3 dashboard → logs + a CSV report.

Rule of thumb: if a milestone takes > 1.5× its slot, finish only its **Exit criteria**, write down what was skipped, and move on.

---

## Backlog — after the 6 months

Pick by goal; none of this is required for the capstone. Track files have the details.

- **Most valuable next (Advanced systems):** OB-9 … OB-11 (order types, auctions, journaling & recovery), GW-6 FIX engine, GW-8 reconciliation, LL-9 … LL-12 (microarchitecture, compile-time, SIMD, shared-memory IPC), INF-12 … INF-14 (static analysis, fuzzing, perf-regression CI).
- **Research & ML:** BT-7 … BT-12, QR-5 … QR-12, ML-2 (full), ML-4 deep LOB models, ML-6 … ML-11, DP-5 … DP-12 (transforms, quality, orchestration, feature store, lakehouse).
- **GPU:** whole GPU track (GPU-1 … GPU-4 handler first).
- **Financial text:** DP-16 … DP-21 and the whole LLM track.
- **Expert:** LL-14 … LL-16, OB-14 … OB-16, GW-11 … GW-13, BT-13 … BT-16, QR-13 … QR-17, ML-12 … ML-16, GPU-12 … GPU-16, LLM-12 … LLM-15, APP-7 … APP-13, INF-15 … INF-17.
- **Language depth:** remaining STL weeks (6–9, 15–16, 18–19, 21–22) and the Expert extension (25–36).

## Ownership map — one owner per building block

**Rule:** every building block has exactly one owning milestone. Other milestones *reuse* it and only add what is specific to them. If you catch yourself re-implementing something listed here, stop and extend the owner instead. (Many owners and reusers below are in the backlog; the rule still applies when you get to them.)

| Building block | Owner | Reused by (what they add) |
|---|---|---|
| Append-only binary journal (`libs/journal`) | LL-5 | GW-3 (OMS state), OB-11 (engine snapshots + recovery), LL-16 (record/replay), APP-7 (system audit) |
| Replication + failover with fencing | OB-14 | GW-11 (venue reconcile, cancel-on-disconnect) |
| Audit log storage + hash chaining | APP-7 | GW-12 (compliance fields & reports) |
| Lock-free queues, pools, clock, histogram | LL-1, LL-3, LL-4 | OB, GW, BT, GPU-4 |
| Intrusive containers | LL-3 (minimal) | STL week 28 (generalised), OB-3 |
| SIMD runtime CPU dispatch | LL-11 | STL week 31 |
| Market & event schema | DP-1 / OB-1 | GW-1, BT-3, ML-2 |
| Venue feed sync (snapshot + diff, gaps, resync) | GW-1 | OB-7 (book building), DP-4 (persistence) |
| Consolidated multi-venue book | OB-12 | GW-10 (smart order routing) |
| Margin / liquidation library (`libs/margin`) | GW-9 | BT-11 (simulation), QR-10 (research) |
| Cost / impact model | BT-9 | QR-15 (TCA), BT-12, APP-8 |
| Purged CV / CPCV splitters | ML-1 | BT-6 (strategy validation), LLM-8 |
| Run manifest + experiment tracking | ML-5 | BT-15 (distributed runs, ledger), QR-3/QR-17 (governance) |
| Feature definitions + offline/online store | DP-8 | ML-7 (C++ hot-path implementation, parity tests) |
| TensorRT INT8/FP8 engine | GPU-12 | ML-16 (distillation, accuracy/PnL trade-off) |
| Observability platform (Prometheus, Grafana, Loki, infra alerts) | INF-7 | APP-3 (trading dashboards), APP-10 (trading SLOs), DP-6/DP-20 (data alerts) |
| Fault-injection toolkit + infra scenarios | INF-16 | APP-11 (trading game days), GPU-11 (GPU faults) |
| Runbooks | INF-8 (infra) | APP-6 (trading) |
| Storage tiering hot/warm/cold | DP-15 | INF-17 (cost measurement) |
| Point-in-time `available_at` timestamps | DP-1 / DP-16 | DP-8, DP-19, LLM-7, LLM-8, BT, ML-2 |
| Document crawlers + registry + processing pipeline | DP-16 … DP-18 | LLM-1/2/5 (understanding, parsing, extraction), DP-21 |
| Point-in-time fundamentals table | DP-19 | QR-11 (factor models), ML-2, LLM-8, BT-12 |
| Eval harness pattern (golden sets, CI gate) | LLM-6 | ML-6, ML-11 |

**Deliberately separate (not duplicates):** pre-trade risk GW-4 vs at-trade GW-9 vs portfolio risk models QR-6 vs firm-level enforcement APP-8; market making via closed form QR-4 vs optimal control QR-13 vs RL ML-14; ML-8 MLOps vs LLM-11 LLMOps; GPU-7 model inference vs LLM-13 LLM serving.

---

## Capstone checklist (end of week 26)

- [ ] End-to-end paper-trading demo running unattended for 7 days (may finish just after week 26)
- [ ] Architecture README with diagram and 3–5 ADRs
- [ ] Benchmark report: containers vs `std`, order book latency, queue throughput, tick-to-trade
- [ ] Research report for the MM strategy: walk-forward results, backtest vs paper, what failed
- [ ] Sanitizer-clean, CI green, reproducible from a fresh clone
- [ ] Kill-switch drill documented
- [ ] 5–10 interview stories spanning C++, systems, data and quant (from each track's "Interview talking points")

## Conventions

- **Milestone IDs** (`OB-3`, `DP-6`, …) are used in branch names, commits and issues, e.g. `track/ob-03-fast-l3-book`. STL keeps `learning/week-XX-...` (XX = the STL week number in the track file, not the calendar week).
- **Levels:** in the 6 months only Core (and a few "lite" Advanced) milestones are in scope; don't start backlog items before M5.
- **Definition of done** for any milestone:
  - [ ] Invariants and design written down first (a short README section is enough)
  - [ ] Tests (unit + property/differential where it fits), sanitizers clean
  - [ ] Benchmarks for anything on a hot path, recorded against the track's Target metrics
  - [ ] Exit criteria in the track file met
  - [ ] Short write-up (≤ 10 lines): what I built, what I measured, what I learned
- The STL track's [reusable implementation checklist](roadmaps/00-mini-stl.md#reusable-checklist-for-every-implementation) applies to every data structure in every track.
- **Environment:** Windows is fine for STL and Python work; from week 8 (LL-1) onward use Linux/WSL2.
- **Safety:** trading code only touches exchange testnets or the internal simulated exchange. No live keys in the repo.
