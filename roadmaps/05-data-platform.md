# Track DP — Data Platform & Pipelines (~38 weeks: 16 core + 22 advanced/expert)

> Directory: `data-platform/` · Back to [master roadmap](../ROADMAP.md)

Goal: reliable, point-in-time-correct market data **and fundamentals/document data** (financial reports, filings, earnings materials, news) for research, backtesting and ML — historical and real-time, with quality checks you can trust.

**Prerequisites:** INF-1..INF-4. Python first; move hot parts to C++ (or Rust) when profiling says so. Advanced milestones need GW-1 (live feeds) and INF-7 (observability).

**Levels:** Core (DP-1..DP-6) → Advanced (DP-7..DP-12) → Expert (DP-13..DP-15). Core gives you trustworthy historical and live data; Advanced adds lakehouse, streaming semantics and point-in-time features; Expert covers bitemporal data, equity universes and high-throughput ingestion.

**Sub-track Fundamentals & documents:** Core (DP-16..DP-18: domain model, crawlers, processing pipeline) → Advanced (DP-19..DP-20: point-in-time fundamentals, quality) → Expert (DP-21: real-time filing stream). Needs DP-3 and DP-7; pairs with the LLM track.

## Target metrics

| Metric | Core target | Advanced/Expert target |
|---|---|---|
| Live ingestion lag (exchange time → queryable in tick DB, p99) | < 5 s | < 1 s |
| Data completeness per symbol/day (no unexplained gaps) | ≥ 99.9 % | ≥ 99.99 % |
| Duplicate rows after dedup | 0 | 0 |
| Backfill throughput (normalized L2 events) | ≥ 1 M events/s per core | ≥ 5 M events/s per core (C++/Rust) |
| Re-running a backfill for the same partition | identical output (byte- or checksum-equal) | identical, plus lineage recorded |
| Point-in-time feature leakage tests | pass | pass on every feature, in CI |
| Query: 1 day of L2 for one symbol → DataFrame | < 2 s | < 500 ms |
| Storage cost per symbol-day of L2 (compressed) | measured | reduced ≥ 3× vs naive Parquet |
| Data quality alert → on dashboard | < 5 min | < 1 min |

---

## DP-1 — Data domain & schema [Core] (~1 week)

**Concepts**
- Market data types: trades, L1 quotes, L2 diffs/snapshots, L3 (market-by-order) events, bars, funding rates, open interest
- Reference data: instruments, tick/lot size, contract specs, listing/delisting dates
- Timestamps: exchange event time vs transaction time vs local receive time; ns precision; UTC everywhere
- Schema evolution: backward/forward compatibility

**Build**
- [ ] Arrow schemas for every entity in `data-platform/schemas/`
- [ ] Protobuf/Avro schemas for streaming with compatibility rules
- [ ] Instrument master with venue symbol ↔ internal `SymbolId` mapping (shared with OB-1 / LL-2)
- [ ] Fixed-point representation for prices/quantities, consistent with the C++ side
- [ ] Schema versioning policy written as an ADR

**Verify**
- [ ] Round-trip tests: Python ↔ Arrow ↔ C++ produce identical values
- [ ] Compatibility check in CI fails on breaking schema changes

**Stretch**
- Generate C++ structs and Python models from one schema definition

**Read**
- Kleppmann, *Designing Data-Intensive Applications* — ch. 4 (encoding and evolution)
- Apache Arrow columnar format specification

**Exit criteria:** one versioned schema set used by every producer and consumer in the repo.

## DP-2 — Historical ingestion [Core] (~2 weeks)

**Concepts**
- Raw (immutable) vs normalized zones; idempotent, resumable jobs
- Vendor formats: Binance public data dumps, LOBSTER, NASDAQ TotalView-ITCH 5.0 sample files

**Build**
- [ ] Downloaders with checksum verification and resume
- [ ] Raw zone is write-once; files keyed by source/date/symbol
- [ ] Parsers raw → normalized schema (ITCH parser can reuse OB-7 / LL-6 C++ code via bindings)
- [ ] Manifest table: what was downloaded, when, checksum, parser version

**Verify**
- [ ] Re-running a job is a no-op; re-parsing produces identical output
- [ ] Spot-check normalized data against the source (counts, first/last events, VWAP)

**Stretch**
- Parallel downloads with bounded concurrency and polite rate limiting

**Read**
- NASDAQ TotalView-ITCH 5.0 specification
- LOBSTER data documentation

**Exit criteria:** N days of data for several symbols ingested reproducibly from a manifest.

## DP-3 — Storage layout [Core] (~2 weeks)

**Concepts**
- Columnar vs row storage; Parquet row groups, page sizes, dictionary encoding, statistics and predicate pushdown
- Partitioning (venue/date/symbol) vs too-many-small-files
- Tick databases: ClickHouse, QuestDB, TimescaleDB, kdb+ (conceptually)

**Build**
- [ ] Lake on MinIO/S3: `raw/` → `normalized/` → `features/`
- [ ] Parquet layout tuned: sorted by timestamp, row group ~128 MB, ZSTD, dictionary on symbol
- [ ] DuckDB and Polars query layer with helper functions (`load_l2(symbol, date)`)
- [ ] Pick one tick DB; ADR with benchmark-backed reasoning
- [ ] Memory-mapped binary replay format for the C++ backtester (BT-3)

**Verify**
- [ ] Benchmark common queries across layouts (compression ratio, scan time)
- [ ] Replay file → C++ reader produces exactly the Parquet events

**Stretch**
- Delta encoding of timestamps/prices in the replay format

**Read**
- Apache Parquet format documentation
- ClickHouse / QuestDB documentation on MergeTree / time-series design

**Exit criteria:** documented layout with measured query times and compression ratios.

## DP-4 — Real-time ingestion [Core] (~2 weeks)

**Concepts**
- Log-based messaging: partitions, ordering per key, consumer groups, offsets
- Delivery semantics: at-most-once, at-least-once, effectively-once via idempotent sinks

**Build**
- [ ] Collector consumes GW-1 feed handlers → Redpanda/Kafka topics, keyed by symbol
- [ ] Topic design per data type; retention settings; compression
- [ ] Schema registry integration
- [ ] Sinks to Parquet (micro-batched) and to the tick DB
- [ ] Dedup by `(venue, symbol, sequence)` in the sink

**Verify**
- [ ] Kill the collector/sink mid-stream → restart → no gaps, no duplicates
- [ ] Measure end-to-end ingestion lag histogram

**Stretch**
- Run two collectors in parallel (redundant feeds) and merge by sequence

**Read**
- Kreps, "The Log: What every software engineer should know about real-time data's unifying abstraction"
- Narkhede, Shapira & Palino, *Kafka: The Definitive Guide*

**Exit criteria:** live data lands in storage with measured lag and verified no-gap/no-dup after restarts.

## DP-5 — Transformations [Core] (~2 weeks)

**Concepts**
- Bar types: time, tick, volume, dollar, imbalance bars
- As-of joins and why naive joins leak future data
- Rebuilding books from diffs; snapshot frequency trade-offs

**Build**
- [ ] Bar builders (time/tick/volume/dollar) as pure functions with tests
- [ ] L2 snapshots at fixed intervals rebuilt from diffs (reuse C++ book via bindings)
- [ ] Derived series: mid, microprice, spread, depth at N levels, returns
- [ ] As-of join utility across instruments and venues

**Verify**
- [ ] Bars match a hand-computed reference on fixture data
- [ ] Rebuilt snapshots match venue snapshots at the same sequence number

**Stretch**
- Information-driven bars (tick imbalance bars)

**Read**
- López de Prado, *Advances in Financial Machine Learning* — ch. 2 (financial data structures)

**Exit criteria:** a transformation library with fixtures that every downstream consumer uses.

## DP-6 — Data quality [Core] (~2 weeks)

**Concepts**
- Dimensions: completeness, validity, uniqueness, timeliness, consistency
- Market-data-specific failures: crossed books, sequence gaps, stale feeds, fat-finger prints, exchange outages

**Build**
- [ ] Checks: gaps, duplicates, out-of-order, crossed books, zero/negative prices, outliers (robust z-score), session coverage
- [ ] Coverage report per symbol/day stored as a table
- [ ] Quality metrics to Prometheus (INF-7) with alerts
- [ ] Quarantine bad partitions with a reason; never silently drop

**Verify**
- [ ] Seeded-corruption tests: each injected defect caught by exactly the expected check
- [ ] Known exchange incident days are flagged

**Stretch**
- Great Expectations / Soda / pandera-based suites

**Read**
- Great Expectations documentation (data validation concepts)

**Exit criteria:** every partition has a quality status, and consumers refuse quarantined data by default.

## DP-7 — Orchestration [Advanced] (~2 weeks)

**Concepts**
- Asset-based vs task-based orchestration; partitions; backfills; idempotency
- Sensors / event-driven runs vs schedules

**Build**
- [ ] Dagster (or Prefect/Airflow) assets for ingest → normalize → quality → bars → features
- [ ] Daily partitions; backfills over date ranges with concurrency limits
- [ ] Retries with backoff, failure alerts
- [ ] End-of-day jobs: reconciliation (GW-8), coverage report, compaction

**Verify**
- [ ] Backfill of 30 days runs unattended and is idempotent on rerun
- [ ] Downstream assets rematerialize when an upstream partition is fixed

**Stretch**
- Freshness policies / SLAs per asset

**Read**
- Dagster documentation (software-defined assets, partitions)
- Reis & Housley, *Fundamentals of Data Engineering*

**Exit criteria:** the whole pipeline is a declared asset graph you can backfill with one command.

## DP-8 — Feature store [Advanced] (~2 weeks)

**Concepts**
- Point-in-time correctness: features as known at decision time, not at event time
- Offline/online skew; feature versioning; training-serving parity

**Build**
- [ ] Feature definitions as versioned code (one implementation used offline and online)
- [ ] Offline store (Parquet/lakehouse) with point-in-time join for label timestamps
- [ ] Online store (in-memory / Redis) updated from the stream for Python services; the C++ hot-path implementation of the same definitions is ML-7, verified by parity tests
- [ ] Feature registry: owner, version, inputs, freshness
- [ ] Consumed by BT and ML (ML-2)

**Verify**
- [ ] Leakage tests: shifting inputs into the future changes nothing for past rows
- [ ] Parity test: online values == offline values for replayed data

**Stretch**
- Evaluate Feast against your own minimal store

**Read**
- Feast documentation (point-in-time joins)
- Huyen, *Designing Machine Learning Systems* — features and training-serving skew

**Exit criteria:** features are proven leakage-free and identical online vs offline.

## DP-9 — Performance [Advanced] (~1 week)

**Concepts**
- Vectorized execution, lazy evaluation, out-of-core processing
- Zero-copy interchange (Arrow C Data Interface)

**Build**
- [ ] Benchmark pandas vs Polars vs DuckDB on your real queries; document results
- [ ] Arrow zero-copy hand-off to C++ (INF-6)
- [ ] GPU dataframe option (GPU-6)

**Verify**
- [ ] Benchmark suite in `benchmarks/` with stable, reproducible numbers

**Stretch**
- DataFusion or Velox experiments

**Read**
- Polars and DuckDB documentation (query optimization)

**Exit criteria:** a benchmark-backed choice of engine per workload.

## DP-10 — Stream processing with event time [Advanced] (~2 weeks)

**Concepts**
- Event time vs processing time; watermarks; allowed lateness; windowing (tumbling/sliding/session)
- State management and checkpointing; exactly-once with transactional sinks

**Build**
- [ ] Streaming jobs (Apache Flink, Kafka Streams, or Bytewax) for live bars and live features
- [ ] Watermarks per partition; late events routed to a side output
- [ ] Checkpointing + exactly-once sink (Kafka transactions or idempotent upserts)
- [ ] Same transformation logic as batch (DP-5), proven by parity tests

**Verify**
- [ ] Replay a day through streaming vs batch → identical bars/features
- [ ] Kill the job, restore from checkpoint → no duplicates, no gaps

**Stretch**
- Out-of-order injection tests with varying lateness

**Read**
- Akidau, Chernyak & Lax, *Streaming Systems*
- Akidau et al., "The Dataflow Model" (VLDB 2015)
- Carbone et al., "Apache Flink: Stream and Batch Processing in a Single Engine"

**Exit criteria:** streaming and batch produce identical outputs on the same data, with exactly-once recovery.

## DP-11 — Lakehouse table formats [Advanced] (~2 weeks)

**Concepts**
- Table formats over Parquet: ACID commits, snapshots, time travel, schema/partition evolution
- Apache Iceberg vs Delta Lake vs Hudi; catalogs; compaction and small-file problems

**Build**
- [ ] Migrate normalized + feature zones to Apache Iceberg (or Delta Lake)
- [ ] Catalog (REST catalog / Nessie / Hive metastore) running in docker-compose
- [ ] Time-travel reads: "features as of snapshot X" for reproducible training
- [ ] Compaction and snapshot expiry jobs
- [ ] Query from DuckDB/Spark/Trino

**Verify**
- [ ] Concurrent writers do not corrupt tables
- [ ] Training run records snapshot ids; re-running reproduces the same dataset

**Stretch**
- Branch/tag data versions (Nessie / Iceberg branches) for experiments

**Read**
- Apache Iceberg table spec
- Armbrust et al., "Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores" (VLDB 2020)
- Armbrust et al., "Lakehouse: A New Generation of Open Platforms…" (CIDR 2021)

**Exit criteria:** every dataset used for research is addressable by an immutable snapshot id.

## DP-12 — Lineage, contracts & catalog [Advanced] (~1 week)

**Concepts**
- Data contracts between producers and consumers (schema + semantics + SLAs)
- Column-level lineage; impact analysis

**Build**
- [ ] Data contracts for core datasets (schema, units, timezone, freshness SLA, owner)
- [ ] Contract checks in CI and at write time
- [ ] OpenLineage events emitted from orchestration; view in Marquez (or DataHub)
- [ ] Data catalog entries with descriptions and quality status

**Verify**
- [ ] A breaking producer change is blocked before merge
- [ ] For any feature, list all raw sources that feed it

**Stretch**
- Automated deprecation workflow for old dataset versions

**Read**
- OpenLineage specification
- Dehghani, *Data Mesh* — data as a product

**Exit criteria:** every core dataset has a contract, an owner and traceable lineage.

## DP-13 — Bitemporal data & corrections [Expert] (~2 weeks)

**Concepts**
- Valid time vs transaction (knowledge) time; as-of queries "what did we know at T"
- Vendor corrections, late prints, busted trades, restated reference data

**Build**
- [ ] Bitemporal tables for reference data and corrections (`valid_from/to`, `recorded_at`)
- [ ] As-of query API used by backtests ("as known at decision time")
- [ ] Correction pipeline: apply busted-trade / correction messages without rewriting history

**Verify**
- [ ] Backtest run with as-of data vs "latest corrected" data — document the difference
- [ ] Property tests on as-of query semantics

**Stretch**
- XTDB or kdb+-style as-of joins benchmarked vs your implementation

**Read**
- Snodgrass, *Developing Time-Oriented Database Applications in SQL*
- Fowler, "Bitemporal History" (martinfowler.com article)

**Exit criteria:** any historical query can be answered "as known at time T".

## DP-14 — Equities universe & alternative data [Expert] (~3 weeks)

**Concepts**
- Corporate actions: splits, dividends, symbol changes, mergers; adjustment factors
- Survivorship bias and point-in-time index membership
- Alternative data: on-chain data, funding/open interest; licensing and timestamp quality (news and filings are DP-16..DP-21)

**Build**
- [ ] Security master with permanent ids independent of tickers
- [ ] Corporate-action adjustment (back-adjusted and unadjusted series both available)
- [ ] Survivorship-free universe including delisted names (from whatever free/sample source is available)
- [ ] One alternative dataset: on-chain metrics (e.g. exchange flows) or funding/open interest, ingested with publication timestamps
- [ ] Alignment of alt data to market data with publication-lag modelling

**Verify**
- [ ] Split days: adjusted series continuous, unadjusted series matches raw prints
- [ ] Backtest on survivorship-free vs current-constituents universe — quantify the bias

**Stretch**
- Second alt dataset; text/news signals are covered by DP-21 + LLM-8

**Read**
- López de Prado, *Advances in Financial Machine Learning* — data pitfalls
- Kolanovic & Krishnamachari, "Big Data and AI Strategies" (J.P. Morgan, 2017)

**Exit criteria:** a point-in-time, survivorship-free universe plus one alt dataset usable in backtests.

## DP-15 — High-throughput ingestion & cost [Expert] (~2 weeks)

**Concepts**
- Where Python ingestion stops scaling; batch vs per-message overhead
- Storage tiering (hot/warm/cold), retention policies, cost per symbol-day

**Build**
- [ ] C++ (or Rust) ingestion path: feed decode → Arrow record batches → Parquet/Kafka, no per-message allocation
- [ ] Columnar compression experiments (delta, Gorilla-style XOR for floats, ZSTD levels)
- [ ] Tiering: hot (tick DB, N days) → warm (Iceberg on MinIO) → cold (compressed archive)
- [ ] Retention and compaction policies automated in orchestration
- [ ] Cost dashboard: bytes per symbol-day, query cost, storage growth

**Verify**
- [ ] Throughput benchmark vs the Python path (target table)
- [ ] Full-day ITCH ingestion end-to-end time measured

**Stretch**
- io_uring file writes; SIMD decoding

**Read**
- Pelkonen et al., "Gorilla: A Fast, Scalable, In-Memory Time Series Database" (VLDB 2015)
- Lemire & Boytsov, "Decoding billions of integers per second through vectorization"

**Exit criteria:** ingestion meets the Expert throughput target with a documented storage-cost model.

---

# Sub-track: Fundamentals & documents (DP-16..DP-21)

Market data is only half of the data platform. This sub-track crawls, stores, validates and schedules **financial reports, filings, earnings materials and news**, and produces a **point-in-time fundamentals dataset**. Parsing and LLM extraction logic live in the [LLM track](11-llm-financial-text.md) (LLM-2, LLM-5); this sub-track owns the plumbing around them: crawlers, raw storage, registry, orchestration, versioning and quality.

**Sources (start small):**
- **US:** SEC EDGAR — submissions JSON, daily/full indexes, filing documents (10-K, 10-Q, 8-K, 20-F, amendments), XBRL company facts / frames, EDGAR RSS for new filings.
- **Vietnam:** information-disclosure pages of HOSE / HNX / UPCoM and the State Securities Commission, company investor-relations pages (BCTC PDFs: quarterly, semi-annual reviewed, annual audited; consolidated vs parent), press releases.
- **Earnings-call transcripts & news:** licensed or free-tier sources only.

| Metric (sub-track) | Core target | Advanced/Expert target |
|---|---|---|
| Expected reports found (universe × periods) | ≥ 99 % | 100 % or explained |
| Crawler success rate per source per day | ≥ 98 % | ≥ 99.5 %, layout breaks alerted < 1 h |
| `first_seen_at` recorded for every document | 100 % | 100 % |
| New-filing detection latency vs official timestamp (EDGAR) | < 1 h (batch) | < 60 s (stream, within fair-access limits) |
| Fundamentals facts passing accounting-identity checks | ≥ 98 % | ≥ 99.5 % |
| Reprocessing after parser/prompt version change | manual | automatic, versioned outputs side by side |

## DP-16 — Fundamentals & document domain model [Core] (~1 week)

**Concepts**
- Document vs fact: a filing is a container; facts are `(issuer, concept, period, value, unit, scale)` tuples
- Timestamps: `period_end`, `filed_at`/`accepted_at` (official), `first_seen_at` (when *your* crawler saw it), `available_at` (what backtests use = max of official and first-seen, plus processing lag if you want to be strict)
- Amendments (10-K/A), restatements, re-audited figures — new versions, never overwrites
- Taxonomies: US-GAAP / IFRS XBRL concepts vs Vietnamese VAS statement line codes (mã số)
- Vietnamese disclosure calendar (quarterly, semi-annual reviewed, annual audited deadlines under the current disclosure circular, e.g. Circular 96/2020/TT-BTC — verify the current rules)

**Build**
- [ ] Schemas: `issuer` (linked to the security master in DP-14), `document`, `document_file`, `fact`, `fact_version`, `concept_map`
- [ ] Document registry fields: `doc_id, issuer_id, source, form_type, period_end, fiscal_period, filed_at, accepted_at, first_seen_at, available_at, language, url, sha256, amends_doc_id`
- [ ] Concept mapping table: XBRL concept / VAS code → standard field (revenue, gross profit, total assets, CFO, …)
- [ ] Reporting calendar table: expected reports per issuer per period with legal deadline

**Verify**
- [ ] Schema review against 5 real 10-Ks and 5 real BCTC (including one restatement and one amendment)

**Stretch**
- Model segment data and non-GAAP KPIs as separate fact namespaces

**Read**
- SEC, *Financial Statement Data Sets* documentation and XBRL *Frames* API docs
- Kleppmann, *Designing Data-Intensive Applications* — ch. 11 (immutable event logs) for versioning ideas

**Exit criteria:** one schema can hold US XBRL facts and Vietnamese BCTC line items, with versions and four timestamps.

## DP-17 — Report & filing crawlers [Core] (~2 weeks)

**Concepts**
- Polite crawling: robots.txt, terms of service, rate limits, identifying `User-Agent`, backoff
- Incremental crawling: index pages, RSS, sitemaps, `ETag` / `Last-Modified`, content hashes
- Static HTTP first; headless browser (Playwright) only for pages that require JavaScript
- Crawlers break when sites change layout — design for detection, not perfection

**Build**
- [ ] Crawler framework in `data-platform/crawlers/`: per-source plugin (`discover()` → `fetch()` → `store()`), shared HTTP client with rate limiter, retries, caching, proxy-free by default
- [ ] **EDGAR crawler:** submissions JSON per CIK, daily index backfill, document download, XBRL company facts; ≤ 10 req/s with declared `User-Agent`
- [ ] **Vietnam crawler:** exchange / SSC disclosure listings → BCTC PDF links → download; company IR fallback for missing reports
- [ ] Raw files stored immutably: `raw/docs/{source}/{issuer}/{yyyy}/{doc_id}/…` with `sha256`; registry row written with `first_seen_at`
- [ ] Dedup by hash; amendments linked via `amends_doc_id`
- [ ] Selector/contract tests per source using saved HTML fixtures; alert when a page no longer parses
- [ ] Crawl metrics: pages fetched, new docs, errors by type, bytes (INF-7)

**Verify**
- [ ] Backfill 5 years for the chosen universe; coverage vs reporting calendar ≥ target
- [ ] Re-run produces zero new rows; killing the crawler mid-run and restarting loses nothing
- [ ] Rate-limit test: crawler never exceeds configured req/s (measured)

**Stretch**
- Earnings-call transcript and press-release crawler from a licensed source
- Detect silent changes: same URL, different content hash → new version

**Read**
- SEC, *EDGAR Fair Access* / developer guidance (rate limits, `User-Agent`)
- Playwright documentation (only for JS-rendered sources)
- Mitchell, *Web Scraping with Python* (3rd ed.)

**Exit criteria:** US filings and Vietnamese BCTC for the universe are crawled incrementally, politely and idempotently, with a registry row per document.

## DP-18 — Document processing pipeline [Core] (~2 weeks)

**Concepts**
- Raw → parsed → extracted → validated as separate, versioned layers
- Reprocessing: parser and prompt versions change; outputs must be keyed by version
- Event-driven orchestration: new document → downstream jobs

**Build**
- [ ] Dagster (DP-7) assets partitioned by `issuer × filing_date`: `raw_doc` → `parsed_doc` (LLM-2) → `extracted_facts` (LLM-5) → `validated_facts`
- [ ] Sensor on the registry: new or amended document triggers its partition
- [ ] Output tables keyed by `(doc_id, parser_version, extractor_version)`; "current" view chooses the latest approved version
- [ ] XBRL fast path: US facts loaded directly from company facts, no LLM needed
- [ ] Review queue for documents failing validation (shared with LLM-5)
- [ ] Cost and duration per document recorded (LLM calls are not free)

**Verify**
- [ ] Bumping the parser version reprocesses only affected partitions and keeps old outputs queryable
- [ ] End-to-end: drop a new BCTC PDF into raw → validated facts appear without manual steps

**Stretch**
- Priority lanes: newly published reports processed before backfill work

**Read**
- Dagster documentation — partitions, sensors, asset versioning

**Exit criteria:** every crawled document flows automatically to validated facts, and any version of the output can be reproduced.

## DP-19 — Point-in-time fundamentals dataset [Advanced] (~2 weeks)

**Concepts**
- "As known at T": the fundamentals table must return what was public at T, including later restatements only after they were published
- Source precedence: XBRL > validated LLM extraction > vendor data; conflicts flagged, not silently resolved
- Derived metrics: TTM, YoY, QoQ, margins, ROE/ROA, accruals, leverage; fiscal-calendar alignment across issuers

**Build**
- [ ] Bitemporal fundamentals table (DP-13): `valid_period` × `known_from` / `known_to`
- [ ] Merge logic across sources with precedence rules and conflict log
- [ ] Derived-ratio library with unit/scale/currency checks
- [ ] As-of join with prices using `available_at` (+ optional processing lag) → feature store (DP-8)
- [ ] Exports for QR-11 factor models and ML-2 datasets

**Verify**
- [ ] Leakage test: for random (issuer, T), no returned fact has `available_at > T`
- [ ] Restatement case study: query before and after the restatement date returns the right values
- [ ] Ratios match a hand-computed sample of 20 issuer-quarters

**Stretch**
- Analyst-estimate / consensus data (if licensed) to compute earnings surprise

**Read**
- Snodgrass, *Developing Time-Oriented Database Applications in SQL* (bitemporal modelling)
- Fama & French, "Common Risk Factors in the Returns on Stocks and Bonds" (1993) — for the fundamentals they rely on

**Exit criteria:** a point-in-time fundamentals table used by at least one backtest and one ML dataset with passing leakage tests.

## DP-20 — Document & fundamentals data quality [Advanced] (~1 week)

**Concepts**
- Missing-report detection needs an expectation (reporting calendar), not just "no errors"
- Distinguish: issuer late, crawler missed it, source changed layout, extraction failed

**Build**
- [ ] Expected-vs-received report per issuer/period, with legal deadline; late-filer flag
- [ ] Crawler health: success rate, layout-break detector, stale-source alert
- [ ] Fundamentals checks: accounting identities, sign conventions, QoQ outliers (robust z-score), unit/scale jumps (×1000 errors)
- [ ] Quality dashboard and alerts (INF-7), quarantine for failing facts (same policy as DP-6)

**Verify**
- [ ] Injected faults (deleted file, ×1000 scale error, broken HTML fixture) are each caught by a specific alert

**Stretch**
- Cross-source reconciliation report (XBRL vs extraction vs vendor) with disagreement rates

**Read**
- Great Expectations (or Soda) documentation — data-contract style checks

**Exit criteria:** every missing or suspicious report has an alert with a classified cause.

## DP-21 — Real-time filing & news stream [Expert] (~2 weeks)

**Concepts**
- Event-driven research: 8-Ks, earnings releases, Vietnamese disclosures are market-moving the moment they appear
- Detection latency vs politeness limits; polling vs feeds
- Fast path (headline/key-number extraction in seconds) vs slow path (full extraction)

**Build**
- [ ] Pollers for EDGAR new-filing feeds and Vietnamese disclosure listings at the highest allowed frequency
- [ ] Publish `docs.new` events to Redpanda/Kafka (DP-4) with `first_seen_at`
- [ ] Fast-path consumer: download → minimal parse → LLM headline/key-figure extraction (LLM-4) → `docs.events` topic
- [ ] Detection-latency histogram vs official acceptance/publication time
- [ ] News headline stream (licensed source) into the same topic family

**Verify**
- [ ] Detection latency meets the sub-track target over one earnings season
- [ ] Replaying a day of `docs.new` events reproduces the same `docs.events` output

**Stretch**
- Event study of returns in the minutes after detected 8-Ks / disclosures (with QR-3)

**Read**
- SEC, EDGAR RSS / new-filing feed documentation
- Kleppmann, *Designing Data-Intensive Applications* — ch. 11 (stream processing)

**Exit criteria:** new filings become structured events within the latency target, usable by research and paper-trading strategies.

---

## Common pitfalls

- Mixing exchange time and receive time; local timezones anywhere in the pipeline.
- Using `float64` for prices and silently losing tick precision.
- As-of joins done as normal joins → look-ahead leakage in features and backtests.
- Dropping bad data instead of quarantining it → silent gaps.
- Thousands of tiny Parquet files from streaming sinks.
- Batch and streaming implementations of the same feature drifting apart.
- Backfills that are not idempotent; reruns that append duplicates.
- Survivorship bias from building universes from today's constituents.
- No record of which data snapshot a model or backtest used.

## Deliverables & portfolio artifacts

- Versioned schemas shared by C++ and Python
- Asset graph (Dagster) that backfills, validates and builds features end to end
- Quality dashboard with coverage and alert history
- Lakehouse with time travel; training runs pinned to snapshot ids
- Streaming vs batch parity report
- Storage/throughput benchmark write-up (pandas vs Polars vs DuckDB vs C++ path)

## Interview talking points

- How you guarantee no gaps and no duplicates from live feed to storage
- Event time, watermarks and late data — concrete examples from crypto feeds
- Point-in-time correctness and how you test for leakage
- Why a lakehouse table format, and how time travel makes research reproducible
- Bitemporal modelling for corrections and reference data
- Survivorship bias and corporate actions in equity backtests
- Trade-offs between tick DBs, Parquet and in-memory formats, backed by your benchmarks
