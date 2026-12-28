# Track BT — Backtesting Engine (~13 weeks core, ~30 weeks with advanced/expert)

> Directory: `backtesting/` · Back to [master roadmap](../ROADMAP.md)

Goal: two backtesters — a fast vectorized one for idea screening, and an event-driven C++ one realistic enough for market-making and HFT-style strategies — with the same strategy code running later in paper trading.

**Prerequisites:** DP-3, DP-5, OB-3..OB-5, GW-5 (later milestones).

**Levels:** Core → Advanced → Expert. Core (BT-1..BT-3, BT-5) gives a correct engine; Advanced (BT-4, BT-6..BT-12) makes it realistic; Expert (BT-13..BT-16) makes it a research platform you can trust against live results.

## Target metrics

| Metric | Core | Advanced | Expert |
|---|---|---|---|
| L2 replay throughput (single symbol, single thread, no strategy) | ≥ 2M events/s | ≥ 5M events/s | ≥ 10M events/s |
| L3 replay throughput through OB book | ≥ 1M events/s | ≥ 3M events/s | ≥ 5M events/s |
| Determinism | Identical PnL across 10 runs | Bit-identical fills/event log hash | Bit-identical across machines/compilers in CI |
| Steady-state heap allocations per event | — | 0 | 0 |
| Backtest vs paper divergence (same data, same strategy) | — | Decisions identical | Fill-price slippage error ≤ 1 tick median, ≤ 2 ticks p90 |
| Live vs backtest PnL attribution | — | — | ≥ 80% of PnL gap explained by named components |
| Parameter sweep | 100 configs on one machine | 10k configs on all cores | 100k+ configs distributed, resumable |

---

## BT-1 — Vectorized backtester (Python) [Core] (~1 week)

**Concepts**
- Signal → target position → executed position (shifted by ≥ 1 bar) → PnL
- Look-ahead, survivorship, data-snooping biases; bar timestamp conventions (open vs close labelling)

**Build**
- [ ] `vbt.run(prices, signals, fees_bps, slippage_bps)` with Polars/NumPy, no Python loops
- [ ] Explicit execution lag parameter; default = next bar open
- [ ] Fees, fixed slippage, position limits, long/short/flat
- [ ] Equity curve, drawdown series, trade list extraction

**Verify**
- [ ] Hand-computed PnL on a 10-bar toy series matches exactly
- [ ] "Future leak" test: a signal using `close[t+1]` must be detectably impossible (assertion on alignment)
- [ ] 10 years of 1-minute bars for 1 symbol in < 1 s

**Stretch:** multi-asset vectorized with weight matrices; numba/JAX acceleration.

**Read:** Chan "Algorithmic Trading"; López de Prado "Advances in Financial Machine Learning" ch. 11.

**Exit criteria:** screening any bar-level signal takes one function call and is provably lag-correct.

## BT-2 — Event-driven core (C++) [Core] (~2 weeks)

**Concepts**
- Discrete-event simulation; total ordering of events (timestamp, then source priority, then sequence)
- Strategy as a pure reaction to events; side effects only through an order API

**Build**
- [ ] Event types: `BookUpdate`, `Trade`, `Timer`, `OrderAck`, `Reject`, `Fill`, `CancelAck`
- [ ] Simulation clock owned by the engine; strategies cannot read wall-clock time
- [ ] Priority queue of pending events (your STL heap, week 9) with stable ordering
- [ ] Strategy interface: `on_book`, `on_trade`, `on_fill`, `on_timer`, `on_order_update`
- [ ] Portfolio: positions, average price, realized/unrealized PnL, cash, fees
- [ ] Seeded RNG passed explicitly; no global randomness

**Verify**
- [ ] Event log hash identical across 10 runs
- [ ] Property test: Σ fills = position change; cash + mark-to-market = equity at every step
- [ ] Engine overhead per event < 50 ns with a no-op strategy

**Stretch:** coroutine-based strategy API (`co_await next_fill()`).

**Read:** Banks et al. "Discrete-Event System Simulation"; Isichenko "Quantitative Portfolio Management" (backtest chapter).

**Exit criteria:** deterministic engine with a no-op strategy and full accounting invariants.

## BT-3 — Market replay [Core] (~2 weeks)

**Concepts**
- Exchange timestamp vs receive timestamp; which one drives the simulation
- k-way merge of multiple sorted streams; snapshot + diff reconstruction

**Build**
- [ ] Memory-mapped reader for DP-3 replay format (zero-copy, prefetch)
- [ ] Rebuild L2/L3 book via OB book on the fly
- [ ] Multi-symbol k-way merge by (timestamp, venue, seq)
- [ ] Replay modes: as-fast-as-possible, real-time, scaled (×N)
- [ ] Start-from-snapshot at arbitrary timestamp (index file of snapshots)

**Verify**
- [ ] Book state at checkpoints matches DP-5 snapshots exactly
- [ ] Throughput meets the Core target in the table above
- [ ] Gap in input data → engine emits a `DataGap` event, never silently continues

**Stretch:** replay directly from compressed blocks (zstd/LZ4) with decompression on a separate thread.

**Read:** Bouchaud, Bonart, Donier, Gould "Trades, Quotes and Prices" ch. 3–4 (LOB mechanics).

**Exit criteria:** a day of multi-symbol L2 data replays deterministically at target speed.

## BT-4 — Execution simulation [Advanced] (~3 weeks)

**Concepts**
- Passive vs aggressive fills; queue priority; trade-through; adverse selection of passive fills
- Latency: market-data latency, order-entry latency, exchange processing; jitter distributions

**Build**
- [ ] Fill model interface; implementations: `TouchFill`, `TradeThrough`, `QueuePosition` (simple: volume ahead decremented by trades + proportional cancels)
- [ ] Partial fills and min-qty
- [ ] Latency model: constant → empirical distribution sampled from GW recorded acks
- [ ] Order states delayed by latency (strategy sees ack only after round-trip)
- [ ] Fees per venue with maker/taker tiers and rebates
- [ ] Aggressive orders walk the book; optional impact on subsequent book state
- [ ] Route-to-simulated-exchange mode (GW-5) for full matching fidelity

**Verify**
- [ ] Market-making strategy PnL under `TouchFill` ≥ `QueuePosition` ≥ `TradeThrough`-pessimistic — ordering must hold
- [ ] Zero latency vs 1 ms latency: documented PnL sensitivity curve
- [ ] Unit tests for each fill model on hand-crafted micro-scenarios

**Stretch:** latency as a function of message burst rate (queueing model).

**Read:** Cartea, Jaimungal, Penalva "Algorithmic and High-Frequency Trading" ch. 10; Moallemi & Yuan "A model for queue position valuation in a limit order book".

**Exit criteria:** fill model and latency are pluggable and their impact on PnL is quantified.

## BT-5 — Metrics & reports [Core] (~1 week)

**Concepts**
- Return-based vs trade-based metrics; annualization pitfalls with intraday data
- Markouts as the primary market-making diagnostic

**Build**
- [ ] PnL decomposition: spread capture, inventory PnL, fees/rebates
- [ ] Sharpe, Sortino, max drawdown, Calmar, turnover, hit rate, profit factor
- [ ] Markouts at 100 ms / 1 s / 5 s / 30 s per fill, split by side and aggressor
- [ ] Inventory distribution, time-at-limit, quote uptime
- [ ] HTML tearsheet + machine-readable JSON summary

**Verify**
- [ ] Metrics library tested against hand-computed values and an external library (e.g. empyrical/quantstats)
- [ ] Report generation < 5 s for a full-day run

**Stretch:** interactive report with per-fill drill-down linked to the book state at fill time.

**Read:** Bacon "Practical Portfolio Performance Measurement and Attribution".

**Exit criteria:** every run produces a standard tearsheet + JSON that later stages compare automatically.

## BT-6 — Robustness [Advanced] (~2 weeks)

**Concepts**
- Multiple testing, selection bias, overfitting; non-IID samples and leakage across folds

**Build**
- [ ] Walk-forward (anchored and rolling) with re-fit per window
- [ ] Apply ML-1's `PurgedKFold` / CPCV splitters to strategy-parameter selection (splitters are owned by ML-1, not reimplemented)
- [ ] Parallel sweeps on the thread pool (STL week 23); result store (Parquet)
- [ ] Deflated Sharpe ratio; Probability of Backtest Overfitting (PBO) via CSCV
- [ ] Stationary block bootstrap / Monte Carlo of trade sequences; White's Reality Check / Hansen SPA

**Verify**
- [ ] On pure-noise signals, ≥ 95% of runs flagged as non-significant by DSR
- [ ] PBO on a deliberately overfit grid > 0.5

**Stretch:** sensitivity surfaces (PnL vs two parameters) with stability score.

**Read:** López de Prado "Advances in Financial Machine Learning" ch. 7, 11–14; Bailey & López de Prado "The Deflated Sharpe Ratio"; Bailey, Borwein, López de Prado, Zhu "The Probability of Backtest Overfitting"; White "A Reality Check for Data Snooping".

**Exit criteria:** no strategy is reported without DSR, PBO and walk-forward results attached.

## BT-7 — Research-to-production parity [Advanced] (~2 weeks)

**Concepts**
- One strategy binary, many environments; the environment is injected

**Build**
- [ ] Python bindings (INF-6) for engine, strategies and results
- [ ] Single `Strategy` interface consumed by backtest, paper (APP-1) and live gateways
- [ ] Environment abstraction: clock, order router, market-data source
- [ ] Parity harness: record paper-trading inputs → replay through backtest → diff decisions

**Verify**
- [ ] Decision-level diff = 0 on a 24h paper recording
- [ ] Fill-price divergence within the Expert table target once BT-16 is done

**Stretch:** golden-run regression tests in CI (hash of event log for fixed data).

**Read:** Isichenko "Quantitative Portfolio Management" (production chapters).

**Exit criteria:** same strategy code, same decisions, across backtest and paper.

## BT-8 — Queue-position & L3 fill models [Advanced] (~2 weeks)

**Concepts**
- With L3 data, exact queue position is observable; with L2 it must be estimated
- Cancel position within the queue (front/back/uniform) materially changes fill probability

**Build**
- [ ] Exact queue tracking on L3 replay: insert a virtual order, advance on executions/cancels ahead of it
- [ ] L2 estimators: pessimistic (cancels from behind), proportional, probabilistic (configurable distribution)
- [ ] Calibrate L2 estimator against L3 ground truth on the same instrument/day
- [ ] Queue-reactive arrival/cancel intensities as a function of queue size

**Verify**
- [ ] L2 estimator fill-time error vs L3 truth reported (median, p90)
- [ ] Virtual order never changes the replayed book (non-intrusive check)

**Stretch:** virtual orders that *do* consume liquidity (shadow book with own orders inserted).

**Read:** Huang, Lehalle, Rosenbaum "Simulating and analyzing order book data: the queue-reactive model"; Moallemi & Yuan (queue position valuation).

**Exit criteria:** a calibrated queue model with measured error against L3 ground truth.

## BT-9 — Market impact calibration [Advanced] (~2 weeks)

**Concepts**
- Temporary vs permanent impact; square-root law; transient (propagator) impact
- Your own fills feed back into prices in any strategy that trades size

**Build**
- [ ] Impact models: linear, square-root, propagator with decay kernel
- [ ] Calibrate on public trades (metaorder proxies) and on your own paper/testnet fills
- [ ] Apply impact to subsequent simulated prices for aggressive and large passive flow
- [ ] Cost model API shared with QR-15 (TCA)

**Verify**
- [ ] Fitted impact exponent reported with confidence intervals
- [ ] Out-of-sample predicted vs realized cost on held-out fills

**Stretch:** cross-impact between correlated instruments.

**Read:** Almgren, Thum, Hauptmann, Li "Direct Estimation of Equity Market Impact"; Bouchaud et al. "Trades, Quotes and Prices" (impact chapters); Gatheral "No-Dynamic-Arbitrage and Market Impact"; Tóth et al. "Anomalous price impact and the critical nature of liquidity in financial markets".

**Exit criteria:** impact model calibrated, validated out-of-sample, and used by default for size.

## BT-10 — Multi-asset & multi-venue simulation [Advanced] (~2 weeks)

**Concepts**
- Each venue has its own clock, latency, fees, and book; arbitrage depends on relative latency

**Build**
- [ ] Per-venue latency matrix (strategy location → venue), per-venue fee schedules
- [ ] Consolidated view + venue-specific books
- [ ] Smart order routing hook (strategy can choose venue)
- [ ] Cross-venue events arrive at the strategy in latency-adjusted order, not exchange order
- [ ] Spot + perpetual on the same underlying for basis strategies (QR-10)

**Verify**
- [ ] Toy cross-venue arbitrage: profit vanishes as relative latency increases (monotone curve)
- [ ] Event ordering tests with crafted cross-venue timestamps

**Stretch:** co-location scenarios (strategy in venue A's datacenter).

**Read:** Budish, Cramton, Shim "The High-Frequency Trading Arms Race: Frequent Batch Auctions as a Market Design Response".

**Exit criteria:** cross-venue strategy results reported as a function of latency.

## BT-11 — Funding, borrow, margin & liquidation [Advanced] (~1 week)

**Concepts**
- Perpetual funding payments; spot borrow costs; initial/maintenance margin; liquidation cascades

**Build**
- [ ] Funding events from DP data at venue-specific intervals
- [ ] Reuse the GW-9 margin/liquidation library (`libs/margin`) inside the simulator — one formula implementation for sim and live
- [ ] Forced liquidation simulation with penalty fees and slippage
- [ ] Borrow cost accrual for shorts

**Verify**
- [ ] Funding PnL reconciles with venue-published history for a sample position
- [ ] Liquidation triggers at the exact computed price in unit tests

**Stretch:** auto-deleveraging (ADL) and insurance fund mechanics.

**Read:** Exchange contract specifications (Binance/Bybit perpetual docs) — record which version you modelled.

**Exit criteria:** leveraged strategies cannot ignore funding or liquidation.

## BT-12 — Portfolio-level backtests with risk constraints [Advanced] (~2 weeks)

**Concepts**
- Strategy signals → portfolio construction → risk overlay → execution
- Constraints are part of the strategy; backtesting without them overstates Sharpe

**Build**
- [ ] Multi-strategy allocator with capital budgets
- [ ] Risk overlay: gross/net exposure, per-asset limits, factor exposure limits (QR-11), vol targeting
- [ ] Optimizer in the loop (QR-6) with turnover penalty and transaction costs (BT-9)
- [ ] Risk-limit breaches logged as events; kill-switch simulation (GW-4 parity)

**Verify**
- [ ] No constraint is ever violated at any timestamp (invariant checker)
- [ ] Constrained vs unconstrained comparison report

**Stretch:** intraday rebalancing with partial execution of target portfolios.

**Read:** Grinold & Kahn "Active Portfolio Management"; Isichenko "Quantitative Portfolio Management".

**Exit criteria:** portfolio of ≥ 3 strategies backtested under the same risk rules as production.

## BT-13 — Agent-based reactive market simulation [Expert] (~3 weeks)

**Concepts**
- Historical replay cannot react to your orders; agent-based simulators can
- Calibration via stylized facts (spread distribution, volatility clustering, order-size distribution)

**Build**
- [ ] Agents: noise traders, market makers, momentum, value, your strategy
- [ ] Exchange = your matching engine (OB-5); agents communicate through GW-5 interface
- [ ] Kernel with message latency per agent
- [ ] Calibration loop matching stylized facts of real data (DP)
- [ ] Hybrid mode: historical background flow + reactive agents

**Verify**
- [ ] Simulated stylized facts within tolerance of real data (spread, return kurtosis, autocorrelation of |returns|)
- [ ] Strategy PnL under reactive sim vs replay: gap reported and explained

**Stretch:** reinforcement-learning agent trained in the simulator (with ML track).

**Read:** Byrd, Hybinette, Balch "ABIDES: Towards High-Fidelity Multi-Agent Market Simulation"; Bouchaud et al. "Trades, Quotes and Prices" (stylized facts); Cont "Empirical properties of asset returns: stylized facts and statistical issues".

**Exit criteria:** a calibrated reactive simulator that reproduces key stylized facts.

## BT-14 — Synthetic data & scenario generation [Expert] (~2 weeks)

**Concepts**
- Historical data is one path; stress needs alternatives
- Block bootstrap, regime-conditioned resampling, parametric (Hawkes/GARCH) generators

**Build**
- [ ] Generators: stationary block bootstrap of returns, GARCH, Hawkes order flow (QR-14)
- [ ] Scenario library: flash crash, liquidity drought, funding spike, exchange outage, feed gap
- [ ] Scenario injection into replay (modify book depth, widen spreads, drop messages)

**Verify**
- [ ] Synthetic series pass the same stylized-fact checks as BT-13
- [ ] Every production strategy has a stress report across the scenario library

**Stretch:** generative model (e.g. GAN/diffusion) for LOB snapshots, compared against simple baselines.

**Read:** Politis & Romano "The Stationary Bootstrap"; Bacry, Mastromatteo, Muzy "Hawkes processes in finance".

**Exit criteria:** strategy reports include tail scenarios, not just the historical path.

## BT-15 — Distributed backtesting & reproducibility [Expert] (~2 weeks)

**Concepts**
- A result is reproducible only if data, code, config and environment are all pinned

**Build**
- [ ] Extend the ML-5 run manifest (data hash + git SHA + config hash + seed) with container digest; use it for every backtest
- [ ] Result cache keyed by manifest; rerun = cache hit
- [ ] Distributed sweep runner (Ray, Dask, or a simple Kafka work queue) with retries and resume
- [ ] Results ledger table shared with QR-17

**Verify**
- [ ] Re-running any ledger entry from its manifest reproduces the JSON summary bit-for-bit
- [ ] 10k-config sweep survives killing workers mid-run

**Stretch:** GPU-batched sweeps via GPU-5 for vectorizable strategies.

**Read:** Kleppmann "Designing Data-Intensive Applications" (batch processing chapters).

**Exit criteria:** every reported number links to a manifest that reproduces it.

## BT-16 — Live-vs-backtest attribution [Expert] (~2 weeks)

**Concepts**
- Implementation shortfall decomposed: latency, fill-model error, impact, fees, data differences, bugs

**Build**
- [ ] Join live/paper fills with backtest-simulated fills by decision id
- [ ] Attribution waterfall: signal → decision → order → fill → PnL
- [ ] Per-component error stats; automatic recalibration of latency and queue models from live data
- [ ] Daily drift report in the dashboard (APP-3)

**Verify**
- [ ] ≥ 80% of PnL gap explained (Expert target)
- [ ] Recalibrated models reduce next-week slippage error

**Stretch:** alerts when divergence exceeds tolerance for N consecutive days.

**Read:** Kissell "The Science of Algorithmic Trading and Portfolio Management" (TCA chapters); Perold "The Implementation Shortfall: Paper versus Reality".

**Exit criteria:** you can explain, in numbers, why live differs from backtest.

---

## Common pitfalls

- Using exchange timestamps for decisions the strategy could only make at receive time
- Filling passive orders on touch (massively overstates market-making PnL)
- Ignoring that your own orders change the book and the queue
- Fees/rebates as an afterthought; funding ignored for perps
- Selecting the best of N configs and reporting its Sharpe without deflation
- Non-deterministic runs (unordered maps iterated, wall-clock reads, unseeded RNG)
- Reusing the same data for model selection and final evaluation
- Survivorship: delisted symbols missing from the universe

## Deliverables & portfolio artifacts

- C++ event-driven engine with Python bindings, published replay throughput benchmarks
- Fill-model comparison report (touch vs queue vs L3 truth) with PnL sensitivity
- Impact calibration notebook with out-of-sample validation
- Agent-based simulator reproducing stylized facts
- Reproducible results ledger + manifest tooling
- Live-vs-backtest attribution dashboard

## Interview talking points

- How you guaranteed determinism and what broke it the first time
- Why queue-position modelling changed a market-making strategy from profitable to not (or vice versa)
- How you measured and calibrated latency and impact
- How you protect against overfitting: DSR, PBO, CPCV, walk-forward
- Where the backtest diverged from paper trading and how you attributed it
