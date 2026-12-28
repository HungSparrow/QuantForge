# Track APP — Applications & Integration (~24 weeks: 10 core + 14 advanced/expert)

> Directory: `applications/` · Back to [master roadmap](../ROADMAP.md)

Goal: assemble the libraries and engines into things you can run, watch and demo.

**Prerequisites:** most of GW, BT-7, INF-7. ML/GPU milestones plug in as they become ready.

**Levels:** Core (APP-1..APP-4) → Advanced (APP-5..APP-10) → Expert (APP-11..APP-13). Core + APP-6 are required for the capstone.

## Target metrics

| Area | Target |
|------|--------|
| Paper-trading uptime | ≥ 99.5% over a 7-day unattended run; 0 crashes, RSS growth < 5% |
| Restart recovery | Cold restart → reconciled and quoting again in < 30 s |
| Tick-to-order latency (internal, simulated exchange) | p99 < 50 µs (C++ path, excl. network) |
| Kill switch | Cancel-all acknowledged for all open orders in < 1 s |
| Dashboards | Data freshness < 2 s; every SLO has a panel and an alert |
| Audit log | 100% of orders/fills/config changes reconstructable by event replay |
| Alerting | Mean time to detect injected incident < 1 min |
| Control plane | All mutating actions authenticated, authorised (RBAC) and audited |

---

## APP-1 — Paper trading service [Core] (~3 weeks)

**Concepts**
- Process topology: single-process pipeline vs. multi-process with IPC; deterministic core + I/O shell
- Startup/shutdown sequencing; reconciliation as a first-class step

**Build**
- [ ] Wire: feed handler (GW-1) → book (OB) → strategy → risk (GW-4) → gateway (GW-2 testnet or GW-5 sim)
- [ ] Startup: load config → reconcile positions/open orders → warm caches → enable trading
- [ ] Graceful shutdown: stop quoting → cancel-all → confirm → flush logs
- [ ] Persist orders, fills, positions, PnL (tick DB or Postgres)
- [ ] Tick-to-order latency instrumentation at every hop

**Verify**
- [ ] 24 h, then 7-day unattended run meeting uptime and memory targets
- [ ] Kill -9 mid-session → restart recovers within target
- [ ] Backtest vs paper parity on the same replayed window (BT-7)

**Stretch**
- [ ] Multi-venue paper trading (two exchanges' testnets)

**Read**
- Nygard — *Release It!* (2nd ed.)

**Exit criteria:** a paper-trading service that survives a week unattended and recovers from crashes.

## APP-2 — Strategy runner [Core] (~1 week)

**Concepts**
- Strategy lifecycle state machine: loaded → warming → active → paused → stopped
- Hot parameter updates vs. code changes

**Build**
- [ ] Config-driven strategy loading (INF-5) with schema validation
- [ ] Runtime parameter updates with validation and audit entry
- [ ] Per-strategy risk limits and PnL attribution

**Verify**
- [ ] Invalid parameter update is rejected without affecting the running strategy

**Stretch**
- [ ] Scheduled sessions (trade only in configured windows)

**Read**
- Chan — *Algorithmic Trading: Winning Strategies and Their Rationale* (operational chapters)

**Exit criteria:** strategies are started, paused, re-parameterised and stopped without restarts.

## APP-3 — Monitoring dashboard [Core] (~2 weeks)

**Concepts**
- RED/USE metrics; trading-specific metrics (PnL, inventory, fill ratio, markouts)

**Build**
- [ ] Grafana dashboards: PnL, positions, orders, fills, latency histograms, data lag, GPU utilisation
- [ ] Dashboards as code (provisioned JSON in `infra/`)

**Verify**
- [ ] Every target metric in this file has a panel

**Stretch**
- [ ] Annotations for deploys, config changes and incidents

**Read**
- Grafana and Prometheus documentation
- Beyer et al. — *Site Reliability Engineering* (Google), ch. 6 "Monitoring Distributed Systems"

**Exit criteria:** one screen answers "is it healthy, is it making money, is it fast?".

## APP-4 — Research CLI [Core] (~1 week)

**Build**
- [ ] `qf` command (Typer/Click): `qf data backfill`, `qf backtest run`, `qf ml train`, `qf report`
- [ ] Shared config resolution with services; works from notebooks
- [ ] `--dry-run` and JSON output for scripting

**Verify**
- [ ] CLI integration tests in CI on a tiny fixture dataset

**Stretch**
- [ ] Shell completion and rich progress output

**Read**
- Typer documentation

**Exit criteria:** every research workflow is one documented CLI command.

## APP-5 — Order book visualiser [Advanced] (~1 week)

**Build**
- [ ] Live depth chart over WebSocket
- [ ] Historical liquidity heatmap with trades and own orders overlaid
- [ ] Replay controls (play, pause, speed, seek)

**Verify**
- [ ] Renders 1 day of L2 at 100 ms resolution smoothly in the browser

**Stretch**
- [ ] GPU-accelerated rendering (WebGL)

**Read**
- Bouchaud et al. — *Trades, Quotes and Prices* (for what to visualise)

**Exit criteria:** you can visually debug any strategy decision against the book.

## APP-6 — Operations [Advanced] (~2 weeks)

**Concepts**
- Runbooks, on-call basics, blameless post-mortems

**Build**
- [ ] Runbooks: start/stop, data gap, exchange outage, risk breach, GPU failure
- [ ] Kill-switch drill (scripted)
- [ ] Post-mortem template in `docs/`

**Verify**
- [ ] Kill switch meets target time in drill

**Stretch**
- [ ] Runbook automation scripts linked from alerts

**Read**
- Beyer et al. — *Site Reliability Engineering*, ch. 14–15 (incident management, post-mortems)

**Exit criteria:** every alert links to a runbook, and the kill switch has been drilled.

## APP-7 — Event-sourced audit log [Advanced] (~2 weeks)

**Concepts**
- Event sourcing: state = fold(events); immutable, append-only, sequence-numbered
- Snapshots + replay; idempotent consumers

**Build**
- [ ] System-wide audit log built on the component journals (LL-5 format): commands, orders, acks, fills, risk decisions, config changes
- [ ] Tamper evidence: hash-chained entries (GW-12 defines the compliance fields and reports on top)
- [ ] Rebuild positions/PnL from journal; compare with live state
- [ ] Journal exported to the data lake for analysis

**Verify**
- [ ] Replay reconstructs state byte-identically (audit target)
- [ ] Crash during write → journal remains consistent (checksums, fsync policy documented)

**Stretch**
- [ ] Time-travel debugging: replay to any sequence number

**Read**
- Fowler — "Event Sourcing" (martinfowler.com article)
- Kleppmann — *Designing Data-Intensive Applications*, ch. 11

**Exit criteria:** any past state of the system can be reconstructed from the journal.

## APP-8 — Multi-strategy portfolio manager [Advanced] (~3 weeks)

**Concepts**
- Netting across strategies, capital allocation, firm-level vs strategy-level risk

**Build**
- [ ] Portfolio service aggregating positions and risk across strategies
- [ ] Capital allocation policies (equal risk, volatility targeting from QR-6)
- [ ] Internal crossing / netting of opposing strategy orders
- [ ] Firm-level limits enforced before strategy-level orders reach the gateway

**Verify**
- [ ] Scenario tests: correlated strategies breach firm limit → orders blocked correctly
- [ ] Allocation backtest across strategies

**Stretch**
- [ ] Real-time risk attribution dashboard

**Read**
- Grinold & Kahn — *Active Portfolio Management*

**Exit criteria:** multiple strategies run under one portfolio with firm-level risk enforcement.

## APP-9 — Web control plane with auth & RBAC [Advanced] (~2 weeks)

**Concepts**
- AuthN (OIDC/session) vs AuthZ (roles: viewer, trader, admin); least privilege
- Two-person rule for dangerous actions (optional)

**Build**
- [ ] FastAPI backend + small front end: strategy status, start/pause, parameters, kill switch
- [ ] Authentication and role-based permissions; every mutating call audited (APP-7)
- [ ] Rate limiting and CSRF protection

**Verify**
- [ ] Authorisation tests: each role × each endpoint matrix
- [ ] Security review checklist (OWASP Top 10) passed

**Stretch**
- [ ] Confirmation workflow for risk-limit changes

**Read**
- OWASP — *Top 10* and *ASVS*

**Exit criteria:** the system is controllable from a browser safely, with every action attributable.

## APP-10 — Alerting, SLOs & notifications [Advanced] (~1 week)

**Concepts**
- SLIs/SLOs, error budgets, alert on symptoms not causes, multi-window burn-rate alerts

**Build**
- [ ] SLOs: uptime, tick-to-order p99, data freshness, reconciliation drift
- [ ] Alertmanager routing with severity; notifications to Telegram/Discord/email/mobile push
- [ ] Daily PnL/risk summary notification

**Verify**
- [ ] Injected incidents detected within MTTD target; no alert without a runbook

**Stretch**
- [ ] Error-budget report generated weekly

**Read**
- Beyer et al. — *The Site Reliability Workbook*, ch. 2 & 5 (SLOs, alerting on SLOs)

**Exit criteria:** SLO-based alerting with notifications reaches you within a minute of an incident.

## APP-11 — Game days & chaos engineering [Expert] (~2 weeks)

**Build**
- [ ] Trading-level scenarios using the INF-16 fault-injection toolkit: exchange disconnect, sequence gap storm, clock skew on the trading host, GPU fault (GPU-11), bad config push (infrastructure-only scenarios live in INF-16)
- [ ] Chaos toggles in config; scripted game-day runbook
- [ ] Post-mortem for each game day

**Verify**
- [ ] Each scenario ends in a safe state (flat or protected positions) without manual intervention, or with a documented manual step

**Stretch**
- [ ] Randomised chaos during week-long paper runs

**Read**
- Rosenthal & Jones — *Chaos Engineering* (O'Reilly)

**Exit criteria:** documented game days proving the system fails safe.

## APP-12 — Strategy plugin system [Expert] (~2 weeks)

**Concepts**
- Stable ABI vs. process isolation; sandboxing third-party/experimental strategies

**Build**
- [ ] Strategy SDK: C++ interface + Python interface with versioned API
- [ ] Plugin loading (shared library or separate process over shared-memory queue)
- [ ] Resource limits and crash isolation; a crashing plugin cannot kill the gateway
- [ ] Template repo + `qf strategy new` scaffolding

**Verify**
- [ ] Faulty plugin test: segfault/infinite loop isolated, positions flattened by host

**Stretch**
- [ ] Strategy catalogue page with backtest tearsheets

**Read**
- Lakos — *Large-Scale C++ Software Design* (physical design, ABI)

**Exit criteria:** new strategies are added as isolated plugins without touching core code.

## APP-13 — Demo & documentation site [Expert] (~1 week)

**Build**
- [ ] Public-safe demo mode: replay recorded data through the full stack, no keys required
- [ ] Docs site (MkDocs) with architecture, track write-ups, benchmarks, ADRs
- [ ] 5-minute demo video / recorded walkthrough script

**Verify**
- [ ] A fresh machine reaches the demo in < 15 minutes following the docs

**Stretch**
- [ ] Hosted read-only dashboard for recruiters

**Read**
- Procida — *Diátaxis* documentation framework

**Exit criteria:** anyone can clone, run the demo and understand the architecture.

---

## Common pitfalls

- No reconciliation on startup → strategy trades on wrong position belief.
- Cancel-all that is not verified (acks never checked).
- Dashboards nobody looks at; alerts without runbooks.
- Mutating state from the UI without audit trail.
- Mixing paper and live configs — keep `live` physically disabled.
- Plugins sharing the gateway's address space with no isolation.

## Deliverables & portfolio artifacts

- Running paper-trading stack (`docker compose up` + one command)
- Grafana dashboards as code, SLO definitions and alert rules
- Event-sourced journal with replay tool
- Web control plane with RBAC
- Game-day reports and post-mortems
- Demo mode + documentation site + demo video

## Interview talking points

- How the system starts, reconciles and shuts down safely
- Tick-to-order latency breakdown across hops
- Event sourcing for auditability and time-travel debugging
- Firm-level vs strategy-level risk in the portfolio manager
- A game-day failure you discovered and how you fixed it
- SLOs you chose for a trading system and why
