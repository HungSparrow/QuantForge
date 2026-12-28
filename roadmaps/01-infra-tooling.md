# Track INF — Infrastructure, Tooling & Quality (~30 weeks: 14 core + 16 advanced/expert, runs alongside everything)

> Directories: `infra/`, `configs/`, `tests/`, `benchmarks/`, `docs/`, root build files · Back to [master roadmap](../ROADMAP.md)

Goal: make every other track cheap to build, test, measure, and run. Infra is never "done" — start INF-1..INF-3 in week 1 and return to the later milestones when other tracks need them.

**Prerequisites:** none for INF-1..INF-3. INF-4+ assumes Docker (Docker Desktop with WSL2 backend on Windows). INF-15+ assumes a Linux host or a small cloud budget.

**Levels:** Core (INF-1..INF-6) → Advanced (INF-7..INF-14) → Expert (INF-15..INF-17). Core makes the repo buildable, testable and runnable locally; Advanced makes quality and performance regressions impossible to merge unnoticed; Expert runs the stack like a small production system.

## Target metrics

| Metric | Core target | Advanced/Expert target |
|---|---|---|
| Fresh clone → `make build test` green | < 15 min, one command | < 10 min, also in dev container |
| Incremental rebuild after one `.cpp` change | < 10 s | < 5 s (ccache/sccache hit rate ≥ 80%) |
| CI wall time on a PR (build + unit tests) | < 15 min | < 8 min, sanitizer + bench jobs in parallel |
| Line coverage (C++ and Python libraries) | ≥ 80% | ≥ 90% on `libs/` and `engines/` |
| Sanitizer jobs (ASan/UBSan/TSan) | run on every PR | required checks, 0 suppressions without an issue link |
| Benchmark regression detection | manual | automatic, flags > 5% regression with < 2% noise |
| Fuzzing | harnesses exist | ≥ 1 CPU-hour per parser per week, corpus in repo |
| Secrets committed | 0 | 0, enforced by pre-commit + CI scan |
| Dependency versions | pinned | pinned + lockfiles + SBOM per release |
| Local stack (`docker compose up`) to healthy | < 2 min | < 1 min with profiles |
| Service availability in paper trading (INF-15+) | — | ≥ 99.5% over a 7-day run, alerts on every outage |

---

## INF-1 — Monorepo build system [Core] (~1 week)

**Concepts**
- Modern target-based CMake: `target_*` commands, usage requirements, `PUBLIC`/`PRIVATE`/`INTERFACE`
- Presets as the single source of build configurations
- Python packaging with `pyproject.toml` (PEP 517/621) and a lockfile-based tool

**Build**
- [ ] Root `CMakeLists.txt` with C++20 (C++23 where available), one target per subdirectory
- [ ] `CMakePresets.json`: `debug`, `release`, `relwithdebinfo`, `asan`, `ubsan`, `tsan`
- [ ] Strict warnings (`-Wall -Wextra -Wpedantic -Werror` / `/W4 /WX`) via an interface target `qf::warnings`
- [ ] `clang-format` + `clang-tidy` configs
- [ ] `ccache` / `sccache` for faster rebuilds
- [ ] `pyproject.toml` with `uv` (or Poetry), `ruff`, `mypy`, `pytest`
- [ ] `Makefile` as the single entry point (`make build`, `make test`, `make bench`, `make fmt`, `make lint`)
- [ ] Decide dev environment: Windows native for STL, **WSL2/Linux for low-latency, networking and CUDA work**

**Verify**
- [ ] Clean build on GCC, Clang and MSVC with zero warnings
- [ ] `make help` lists every target

**Stretch**
- C++20 modules experiment for `libs/qfstl` (CMake ≥ 3.28, Ninja)
- Unity builds and precompiled headers — measure the build-time effect

**Read**
- Craig Scott, *Professional CMake: A Practical Guide*
- CMake documentation: `cmake-presets(7)`, `cmake-buildsystem(7)`

**Exit criteria:** fresh clone → `make build test` works with one command.

## INF-2 — Test & benchmark harness [Core] (~1 week)

**Concepts**
- Test pyramid: unit, property-based, differential, integration, end-to-end
- Benchmark noise sources: frequency scaling, turbo, SMT siblings, ASLR, cold caches

**Build**
- [ ] GoogleTest or Catch2 wired into CTest with labels (`unit`, `property`, `integration`, `slow`)
- [ ] Google Benchmark wired into `benchmarks/`, JSON output enabled
- [ ] `pytest` for Python packages, `hypothesis` for property-based tests
- [ ] Sanitizer presets runnable from `make` (ASan, UBSan, TSan)
- [ ] Code coverage report (`llvm-cov` / `gcovr`, `coverage.py`)
- [ ] Shared test utilities: `Tracked`, `ThrowOnCopy`, allocation counter, fixture data loader
- [ ] Benchmark methodology doc: warm-up, CPU pinning, turbo/frequency scaling, repetitions, reporting p50/p99

**Verify**
- [ ] `ctest -L unit` runs in < 60 s
- [ ] Coverage report generated in CI as an artifact

**Stretch**
- Mutation testing (e.g. `mull` for C++, `mutmut` for Python) on one critical module

**Read**
- Winters, Manshreck, Wright, *Software Engineering at Google* — testing chapters
- Google Benchmark user guide (`DoNotOptimize`, `ClobberMemory`, repetitions)

**Exit criteria:** every track has a place and a pattern for unit tests, property tests and benchmarks.

## INF-3 — Continuous integration [Core] (~1 week)

**Concepts**
- Required checks, branch protection, fast-feedback vs nightly jobs
- Cache keys and cache invalidation

**Build**
- [ ] GitHub Actions: build + test matrix (GCC, Clang, MSVC)
- [ ] Sanitizer jobs
- [ ] Python lint + type-check + tests
- [ ] `pre-commit` hooks (format, lint, trailing whitespace, large-file guard)
- [ ] Cache dependencies and build artifacts
- [ ] Branch protection on `main`
- [ ] Path filters so docs-only PRs skip C++ jobs
- [ ] Nightly workflow: slow tests, long fuzzing, full benchmark run

**Verify**
- [ ] PR CI under the target wall time
- [ ] Deliberately broken PR (warning, failing test, ASan error) is blocked

**Stretch**
- Self-hosted runner on a Linux box for stable benchmarks and CUDA jobs

**Read**
- Humble & Farley, *Continuous Delivery*
- GitHub Actions documentation: caching, matrices, reusable workflows

**Exit criteria:** nothing reaches `main` without passing build, tests, lint and sanitizers.

## INF-4 — Local platform with Docker Compose [Core] (~2 weeks)

**Concepts**
- Compose profiles, health checks, volumes, networks
- Stateful vs stateless services; data persistence and resets

**Build**
- [ ] `docker-compose.yml` services: Redpanda/Kafka, ClickHouse (or QuestDB/TimescaleDB), MinIO (S3), Prometheus, Grafana, MLflow
- [ ] Health checks and named volumes
- [ ] Profiles so you only start what you need (`--profile data`, `--profile ml`, `--profile trading`)
- [ ] Dev container / reproducible toolchain image (compilers, CMake, Python, CUDA optional)
- [ ] Seed scripts for local data
- [ ] `make up`, `make down`, `make reset` wrappers

**Verify**
- [ ] `docker compose up` to all-healthy under the target time
- [ ] `make reset` → seed → smoke test passes

**Stretch**
- Resource limits per service to mimic a small production box

**Read**
- Docker Compose specification and documentation

**Exit criteria:** any other track's integration test can depend on `make up --profile <x>`.

## INF-5 — Configuration & secrets [Core] (~1 week)

**Concepts**
- 12-factor config; layered config with explicit precedence
- Secrets vs config; fail-closed on missing or invalid config

**Build**
- [ ] Layered config in `configs/` (base → env → local override), YAML or TOML
- [ ] Schema validation (pydantic on Python side, typed loader on C++ side)
- [ ] Environments: `dev`, `backtest`, `paper`, `live` (live stays disabled)
- [ ] Secrets via env vars / `.env` (git-ignored), never committed
- [ ] Fill `.gitignore` properly (build dirs, data, models, `.env`)
- [ ] Effective-config dump at startup (secrets redacted) for every service

**Verify**
- [ ] Invalid config → process refuses to start with a clear error
- [ ] Test that secrets never appear in logs or config dumps

**Stretch**
- Config diff tool: show exactly what changed between two runs (used in backtest reports)

**Read**
- The Twelve-Factor App ("Config" section)

**Exit criteria:** every service loads validated config from one place; no secret in git history.

## INF-6 — Python ↔ C++ bindings & packaging [Core] (~2 weeks)

**Concepts**
- Ownership across the language boundary; GIL; buffer protocol and Arrow C data interface
- Wheels, ABI tags, manylinux

**Build**
- [ ] `pybind11` or `nanobind` bindings for core libs (order book, backtester)
- [ ] `scikit-build-core` to build wheels from `pyproject.toml`
- [ ] Zero-copy NumPy / Arrow buffers across the boundary
- [ ] Release-the-GIL for long-running C++ calls
- [ ] Test bindings from `pytest`
- [ ] Type stubs (`.pyi`) generated and checked by `mypy`

**Verify**
- [ ] Benchmark: per-call overhead and bulk zero-copy throughput
- [ ] ASan build of the extension module runs the Python test suite

**Stretch**
- `cibuildwheel` to build wheels for Linux and Windows in CI

**Read**
- nanobind / pybind11 documentation; Apache Arrow C Data Interface specification

**Exit criteria:** `pip install -e .` gives notebooks access to the C++ book and backtester.

## INF-7 — Observability [Advanced] (~2 weeks)

**Concepts**
- Metrics vs logs vs traces; RED and USE methods
- Histogram metrics and percentiles across instances; cardinality control
- SLOs and error budgets

**Build**
- [ ] Structured logging conventions (C++ and Python), correlation ids per order / per backtest run
- [ ] Prometheus metrics exporter (counters, gauges, latency histograms)
- [ ] HdrHistogram for latency measurements, exported as Prometheus histograms
- [ ] OpenTelemetry tracing across services (optional)
- [ ] Grafana provisioning as code (`infra/grafana/`) + platform dashboards: hosts, containers, Kafka, databases (trading dashboards are APP-3)
- [ ] Alertmanager + infrastructure alert rules (process down, disk full, broker/DB down) with runbook links (SLO-based trading alerts are APP-10; data-quality alerts are DP-6/DP-20)
- [ ] Log aggregation (Loki or similar)

**Verify**
- [ ] Kill a service → alert fires within 1 minute
- [ ] Metrics exporter adds < 1% CPU overhead on the hot path (measured)

**Stretch**
- eBPF-based profiling and off-CPU analysis (`bpftrace`, Parca/Pyroscope)

**Read**
- Beyer, Jones, Petoff, Murphy, *Site Reliability Engineering* — monitoring and SLO chapters
- Majors, Fong-Jones, Miranda, *Observability Engineering*

**Exit criteria:** every service is visible on a dashboard with SLOs and actionable alerts.

## INF-8 — Deployment & operations [Advanced] (~2 weeks)

**Concepts**
- Immutable images, health/readiness, graceful shutdown
- Linux host tuning for latency-sensitive processes

**Build**
- [ ] Container images per service (multi-stage builds, small runtime images, non-root user)
- [ ] Process supervision / restart policy (systemd units or compose `restart`)
- [ ] Graceful shutdown hooks (SIGTERM → cancel-all → flush journal → exit)
- [ ] Linux tuning notes: `isolcpus`, `nohz_full`, IRQ affinity, hugepages, governor = performance
- [ ] Backup & restore of data stores, tested
- [ ] Infrastructure runbooks in `docs/` (deploy, rollback, backup/restore); trading runbooks are APP-6

**Verify**
- [ ] Restore drill: wipe a data volume, restore from backup, verify checksums
- [ ] SIGTERM during active paper trading leaves no orphan orders (sim exchange)

**Stretch**
- `tuned` profile for the latency box; measure jitter before/after (LL track numbers)

**Read**
- Brendan Gregg, *Systems Performance* (2nd ed.)
- Red Hat "Low Latency Performance Tuning for RHEL" guide

**Exit criteria:** any service can be deployed, restarted, backed up and restored from documented steps.

## INF-9 — Documentation [Advanced] (~ongoing, ~2 weeks total)

**Concepts**
- Docs as code; ADRs; diagrams that stay in sync with code

**Build**
- [ ] `README.md`: what QuantForge is, architecture diagram, quickstart
- [ ] Architecture Decision Records (ADRs) in `docs/adr/`
- [ ] MkDocs (or similar) site generated from `docs/`
- [ ] Per-component README with invariants, complexity, and benchmarks
- [ ] Doxygen/Sphinx API reference generated in CI
- [ ] Benchmark results published into docs automatically (from INF-14)

**Verify**
- [ ] Link checker and doc build in CI
- [ ] A newcomer follows the quickstart on a clean machine without help

**Stretch**
- Diagrams-as-code (Mermaid / D2) rendered in the docs site

**Read**
- Michael Nygard, "Documenting Architecture Decisions" (blog post introducing ADRs)

**Exit criteria:** docs site builds in CI and explains every component a reviewer would ask about.

## INF-10 — Dependency management & reproducible builds [Advanced] (~1 week)

**Concepts**
- Package managers for C++: vcpkg manifest mode vs Conan 2; binary caching
- Reproducible builds: pinned toolchains, deterministic outputs, `SOURCE_DATE_EPOCH`

**Build**
- [ ] `vcpkg.json` (or `conanfile.py`) with pinned baseline for GoogleTest, Benchmark, fmt, Boost, Arrow, etc.
- [ ] Binary cache shared between CI and local builds
- [ ] Python lockfile (`uv.lock`) committed; CI installs with `--frozen`
- [ ] Toolchain pinned in the dev container image (compiler versions, CMake, Ninja)
- [ ] Renovate or Dependabot for controlled upgrades

**Verify**
- [ ] Two clean builds produce bit-identical static libraries (or document the differences)
- [ ] CI fails if the lockfile is out of date

**Stretch**
- Nix flake or Bazel experiment for hermetic builds — write an ADR on whether it is worth it

**Read**
- vcpkg and Conan 2 documentation; reproducible-builds.org documentation

**Exit criteria:** the same commit builds the same artifacts on any machine, months later.

## INF-11 — Supply-chain security [Advanced] (~1 week)

**Concepts**
- SLSA levels, provenance, SBOMs (SPDX / CycloneDX)
- Secret scanning, dependency vulnerability scanning, least-privilege CI tokens

**Build**
- [ ] Secret scanning in pre-commit and CI (gitleaks or trufflehog)
- [ ] Vulnerability scanning for Python deps (`pip-audit`) and container images (Trivy or Grype)
- [ ] SBOM generated per release (Syft) and attached as an artifact
- [ ] GitHub Actions pinned by commit SHA; `permissions:` minimal per workflow
- [ ] OpenSSF Scorecard run on the repo
- [ ] Exchange testnet keys stored only as CI/local secrets; rotation procedure documented

**Verify**
- [ ] Planted fake secret in a test branch is blocked
- [ ] Known-vulnerable dependency pinned in a test branch fails CI

**Stretch**
- Signed container images and provenance (Sigstore cosign)

**Read**
- SLSA framework specification; OpenSSF Scorecard documentation

**Exit criteria:** every release has an SBOM, scans are required checks, and no secret can be merged.

## INF-12 — Static analysis at scale [Advanced] (~1 week)

**Concepts**
- Linters vs static analyzers vs formal tools; false-positive management
- Baselines: block new findings without fixing the whole backlog first

**Build**
- [ ] `clang-tidy` with a curated check list (bugprone, performance, modernize, concurrency, cppcoreguidelines subset) running on changed files in CI
- [ ] Clang Static Analyzer / `scan-build` nightly
- [ ] `cppcheck` or CodeQL for C++ and Python
- [ ] `mypy --strict` on `data-platform/` and `ml-platform/` packages
- [ ] Findings baseline file; new findings block merges
- [ ] Include-what-you-use for header hygiene

**Verify**
- [ ] Introduce a use-after-move and a data race in a test branch → caught by a required check
- [ ] Track findings count over time on the docs site

**Stretch**
- Custom clang-tidy check enforcing a project rule (e.g. no `double` in `Price` APIs, no allocation in `[[hot]]` functions)

**Read**
- Clang-Tidy and Clang Static Analyzer documentation; C++ Core Guidelines (Stroustrup & Sutter)

**Exit criteria:** analyzers run on every PR with zero unbaselined findings on `main`.

## INF-13 — Fuzzing infrastructure [Advanced] (~1 week)

**Concepts**
- Coverage-guided fuzzing, corpus minimisation, dictionaries, structure-aware fuzzing
- Differential fuzzing: two implementations, one input, compare outputs

**Build**
- [ ] libFuzzer harnesses for every parser (ITCH, exchange JSON, binary protocols, config loader)
- [ ] Differential fuzz targets: fast order book vs reference book, mini-STL containers vs `std`
- [ ] Seed corpora and dictionaries committed under `tests/fuzz/corpus/`
- [ ] CI smoke fuzz (60 s per target on PR), nightly long runs
- [ ] Crash triage flow: reproducer file → regression unit test
- [ ] `atheris` harnesses for Python parsers

**Verify**
- [ ] Coverage report per fuzz target; corpus grows and is minimised weekly
- [ ] Every past crash has a regression test

**Stretch**
- ClusterFuzzLite in GitHub Actions; AFL++ as a second engine
- Structure-aware fuzzing with libprotobuf-mutator for order-event sequences

**Read**
- Zeller, Gopinath, Böhme, Fraser, Holler, *The Fuzzing Book*
- libFuzzer documentation; OSS-Fuzz documentation

**Exit criteria:** all parsers and core data structures are fuzzed continuously with a growing corpus.

## INF-14 — Performance regression CI [Advanced] (~2 weeks)

**Concepts**
- Benchmark noise: variance sources and statistical tests (Mann–Whitney U, confidence intervals)
- Instruction counts vs wall time as regression signals

**Build**
- [ ] Dedicated benchmark runner (self-hosted Linux, isolated cores, fixed frequency)
- [ ] Benchmarks emit JSON; results stored per commit (git branch, small DB, or Bencher)
- [ ] Comparison script: PR vs `main` baseline with statistical test, comment on the PR
- [ ] Instruction-count benchmarks (`perf stat` / Callgrind / Cachegrind) for noise-free signals
- [ ] Trend dashboard per benchmark (order book ops, queues, hash map, data-pipeline throughput)
- [ ] Latency budgets as code: fail if p99 of a key benchmark exceeds its budget

**Verify**
- [ ] A/A test: same commit twice shows < 2% difference
- [ ] Inject a 10% slowdown → flagged automatically

**Stretch**
- Bisect automation: on regression, find the offending commit

**Read**
- Emery Berger, "Performance Matters" (Strange Loop 2019) and the STABILIZER / Coz papers
- Google Benchmark documentation: `compare.py`

**Exit criteria:** a performance regression in any hot path is caught before merge, with numbers.

## INF-15 — Orchestrated deployment (Kubernetes or Nomad) [Expert] (~2 weeks)

**Concepts**
- Pods, deployments, statefulsets, services, config maps, secrets; or Nomad jobs and allocations
- Where orchestration helps (data platform, ML, dashboards) and where it hurts (latency-critical trading processes)
- GitOps: desired state in git, reconciled by a controller

**Build**
- [ ] Local cluster (kind or k3d) running the data platform, MLflow, monitoring
- [ ] Helm charts or Kustomize overlays per environment (`dev`, `paper`)
- [ ] Statefulsets for Redpanda / ClickHouse / MinIO with persistent volumes
- [ ] GitOps with Argo CD or Flux
- [ ] CPU manager `static` policy + guaranteed QoS pod for a pinned trading process (experiment), or document why trading stays on bare metal
- [ ] GPU node pool / device plugin for ML training jobs (if hardware available)

**Verify**
- [ ] Delete a pod → service recovers with no data loss
- [ ] Measure latency jitter of the trading process in-cluster vs bare metal; record the result in an ADR

**Stretch**
- Nomad as an alternative; ADR comparing operational complexity

**Read**
- Burns, Beda, Hightower, Evenson, *Kubernetes: Up and Running*
- Kubernetes documentation: CPU Manager, Topology Manager

**Exit criteria:** the non-latency-critical stack deploys declaratively from git; the decision for the trading path is measured and documented.

## INF-16 — Chaos engineering & fault injection [Expert] (~1 week)

**Concepts**
- Steady-state hypothesis, blast radius, game days
- Fault types: process kill, network latency/loss/partition, disk full, clock skew, dependency outage

**Build**
- [ ] Fault-injection toolkit: `tc netem` for latency/loss, Toxiproxy between services, scripted `kill -9`
- [ ] Infrastructure scenarios: Kafka broker down, ClickHouse slow, disk full on journal volume, network latency/partition between services, clock jump (trading game days that use this toolkit are APP-11)
- [ ] Expected behaviour written per scenario (e.g. "risk kill switch engages", "no duplicate orders", "data gap flagged")
- [ ] Automated chaos suite in a nightly job against the paper stack (sim exchange)
- [ ] Game-day log template

**Verify**
- [ ] Every scenario passes its steady-state check or produces a tracked issue
- [ ] Mean time to detect and recover measured per scenario

**Stretch**
- Chaos Mesh / Litmus on the INF-15 cluster

**Read**
- Rosenthal & Jones, *Chaos Engineering: System Resiliency in Practice*
- Netflix, "Principles of Chaos Engineering" (principlesofchaos.org)

**Exit criteria:** the paper-trading stack survives the scenario suite with documented, tested recovery.

## INF-17 — Cost-aware infrastructure [Expert] (~1 week)

**Concepts**
- Cost drivers: storage (hot vs cold), egress, GPU hours, idle compute
- Unit economics: cost per symbol-day stored, per backtest run, per training run

**Build**
- [ ] Cost measurement of DP-15's hot/warm/cold storage tiering (DP-15 owns the policies)
- [ ] Cost tagging/labels per track (data, ML, trading) on any cloud resources
- [ ] Spot/preemptible GPU instances for training with checkpointing (ML/GPU tracks)
- [ ] Auto-shutdown for idle dev/GPU machines
- [ ] Monthly cost report: unit costs and trend

**Verify**
- [ ] Storage cost per symbol-day measured before/after lifecycle policies
- [ ] Training job resumes correctly after a simulated spot preemption

**Stretch**
- Cost budget alerts wired into the INF-7 alerting stack

**Read**
- Storment & Fuller, *Cloud FinOps*

**Exit criteria:** you can state, with numbers, what one day of data, one backtest and one training run cost.

---

## Common pitfalls

- Global `CMAKE_CXX_FLAGS` instead of target-based settings — flags leak and differ between targets.
- Benchmarks run on shared CI runners and trusted as absolute numbers.
- Sanitizer suppressions added "temporarily" without an issue link.
- Docker Desktop / WSL2 file-system performance: keep sources inside the WSL2 file system, not `/mnt/c`.
- Secrets in `.env.example`, notebook outputs, or CI logs.
- Unpinned dependencies and floating GitHub Action tags (`@v4`) changing behaviour under you.
- Kubernetes adopted for the latency-critical path without measuring jitter.
- Dashboards with averages only — every latency panel should show p99/p99.9.

## Deliverables & portfolio artifacts

- One-command build/test/run (`make`, presets, compose profiles, dev container)
- CI pipeline with required checks: build matrix, sanitizers, static analysis, fuzz smoke, benchmark regression gate, secret/vuln scanning
- Benchmark trend dashboard and published benchmark pages
- Grafana dashboards-as-code, alert rules and runbooks
- SBOM and provenance per release
- ADRs: tick DB choice, package manager choice, Kubernetes-vs-bare-metal for trading, reproducible-build approach
- Chaos game-day reports

## Interview talking points

- How the CI catches a performance regression with statistical confidence rather than a noisy single run.
- Target-based CMake design and how sanitizer/coverage presets are composed.
- Fuzzing strategy: differential fuzzing of the order book against a reference implementation, and a real bug it found.
- Why the latency-critical trading process runs pinned on bare metal while the data and ML platform run on Kubernetes — with jitter numbers.
- Supply-chain hygiene: pinned actions, SBOMs, secret scanning, least-privilege tokens.
- A chaos scenario (e.g. exchange disconnect storm) and how the system detected and recovered from it.
