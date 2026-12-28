# Track LL — Low-Latency Core Libraries (~30 weeks: 12 core + 18 advanced/expert)

> Directory: `libs/` · Back to [master roadmap](../ROADMAP.md)

Goal: the building blocks every hot path (order book, gateway, backtester, GPU handler) depends on. This track is where the Mini-STL knowledge turns into trading infrastructure — and then goes down to the CPU, the kernel and the NIC.

**Prerequisites:** STL weeks 1–5, 12–13, 20, 23 (memory, `unique_ptr`, `list`, hash map, allocators, concurrency).

**Levels:** Core (LL-1..LL-8, required for OB/GW) → Advanced (LL-9..LL-13, makes numbers competitive) → Expert (LL-14..LL-16, conceptual depth + experiments). Linux/WSL2 from LL-1 onward; bare-metal Linux strongly preferred for Advanced/Expert measurements (WSL2 and VMs distort timing).

## Target metrics

Measure on one pinned, isolated core, release build, after warm-up. Report p50 / p99 / p99.9 / max, never only the mean.

| Component | Core target | Advanced target |
|---|---|---|
| `rdtsc`-based timestamp read | < 25 ns | < 10 ns |
| Latency recorder `record()` | < 20 ns | < 10 ns |
| Pool allocate + free | < 20 ns p99 | < 10 ns p99 |
| SPSC queue, cross-core hand-off latency | < 200 ns p99 | < 100 ns p99 |
| SPSC queue throughput (8-byte payload) | > 50M msgs/s | > 150M msgs/s (batched) |
| Async logger call on hot thread | < 50 ns p99 | < 20 ns p99 |
| Binary message decode (fixed layout) | < 20 ns | < 5 ns |
| ITCH-style parse, full file replay | > 20M msgs/s | > 60M msgs/s |
| Kernel UDP receive → user space | measure baseline | kernel bypass < 2 µs p99 |
| Internal tick-to-trade (feed parse → book → strategy → order encode, no network) | < 5 µs p99 | < 1 µs p99 |
| Steady-state heap allocations on hot path | 0 | 0 |
| Jitter: p99.9 / p50 ratio | < 10× | < 3× |

---

## LL-1 — Time & measurement [Core] (~1 week)

**Concepts**
- `steady_clock` vs `system_clock` vs `rdtsc`/`rdtscp`; invariant TSC, TSC frequency, cross-core TSC sync
- Coordinated omission; why averages lie; percentiles and histograms
- Observer effect: measurement cost vs measured cost

**Build**
- [ ] `Timestamp` (int64 ns since epoch, UTC) and `TscClock` with calibration against `CLOCK_MONOTONIC`
- [ ] `rdtscp` + `lfence` variants; document which you use where and why
- [ ] HdrHistogram-style latency recorder: log-linear buckets, constant-time `record()`, mergeable
- [ ] `ScopedTimer` that writes into a pre-allocated buffer (no I/O on the hot path)
- [ ] Benchmark harness conventions: warm-up, pinning, N repetitions, report percentiles

**Verify**
- [ ] Calibration error < 0.01% over 10 minutes
- [ ] Unit tests for bucket boundaries and histogram merge
- [ ] Measure the cost of `steady_clock::now()`, `clock_gettime`, `rdtsc` — write the numbers down

**Stretch**
- Detect TSC instability (`constant_tsc`, `nonstop_tsc` flags) at startup and refuse to run

**Read**
- Gil Tene, talk "How NOT to Measure Latency"
- Brendan Gregg, *Systems Performance* (2nd ed.), methodology chapters
- Chandler Carruth, CppCon 2015 "Tuning C++: Benchmarks, and CPUs, and Compilers! Oh My!"

**Exit criteria:** every later benchmark in the repo uses this clock and recorder.

## LL-2 — Domain primitives [Core] (~1 week)

**Concepts**
- Why no `double` in prices: representation error, comparison, hashing
- Strong typedefs and zero-cost abstraction

**Build**
- [ ] Strong types: `Price`, `Qty`, `OrderId`, `SymbolId`, `Side`, `Seq`
- [ ] Fixed-point decimal price with per-instrument scale; tick-size and lot-size rounding (floor/ceil/nearest by side)
- [ ] Checked arithmetic in debug, unchecked in release
- [ ] Symbol interning (string ↔ dense id) with a perfect-hash or flat table
- [ ] `std::formatter` specialisations for logging

**Verify**
- [ ] Property tests: round-trip text ↔ fixed point, rounding monotonicity, overflow detection
- [ ] `static_assert(sizeof(Price) == 8)` and trivially-copyable checks

**Stretch**
- Compile-time units: refuse `Price + Qty` at compile time

**Read**
- Jonathan Müller, `type_safe` library docs (strong typedef design)

**Exit criteria:** OB and GW use only these types — no raw `int64_t` prices in interfaces.

## LL-3 — Memory for the hot path [Core] (~2 weeks)

**Concepts**
- Cache lines, false sharing, TLB, page faults, hugepages
- Allocation cost and its tail latency; fragmentation

**Build**
- [ ] Fixed-size object pool with intrusive free list (reuse STL week 20)
- [ ] Per-event arena that resets after each message
- [ ] `alignas(std::hardware_destructive_interference_size)` padding helpers
- [ ] Minimal intrusive list and intrusive hash map nodes for OB-3 (no per-node allocation); generalised into hook-based containers later in STL week 28
- [ ] Pre-faulting: touch all pool memory at startup; `mlockall(MCL_CURRENT | MCL_FUTURE)`
- [ ] Hugepage-backed pool (`MAP_HUGETLB` / transparent hugepages experiment)
- [ ] Global allocation counter (`operator new` hook) that can assert zero allocations in a scope

**Verify**
- [ ] Benchmark pool vs `new`/`delete` vs `std::pmr` at p99
- [ ] `perf stat -e page-faults,dTLB-load-misses` with and without hugepages
- [ ] Test: hot loop runs 10M events with allocation counter == 0

**Stretch**
- NUMA-local pools (`numa_alloc_onnode`)

**Read**
- Ulrich Drepper, "What Every Programmer Should Know About Memory"
- Emery Berger et al., "Reconsidering Custom Memory Allocation" (OOPSLA 2002)

**Exit criteria:** zero heap allocations after warm-up, proven by test.

## LL-4 — Lock-free queues [Core] (~2 weeks)

**Concepts**
- C++ memory model: `relaxed`, `acquire`, `release`, `seq_cst`; happens-before
- Cache-coherence (MESI), cache-line ping-pong
- ABA problem, progress guarantees (wait-free / lock-free / obstruction-free)

**Build**
- [ ] SPSC ring buffer: power-of-two capacity, head/tail on separate cache lines
- [ ] Cached opposite index to avoid reading the shared line every op
- [ ] Batch publish / batch consume API
- [ ] MPSC queue (bounded, sequence-per-slot design)
- [ ] Broadcast (one producer → N consumers) ring
- [ ] Disruptor-style sequencer with wait strategies (LL-8)

**Verify**
- [ ] TSan clean; stress tests with randomized sizes and thread sleeps
- [ ] Benchmark vs `BlockingQueue<T>` (STL week 23) and `boost::lockfree::spsc_queue`
- [ ] Hand-off latency histogram producer core → consumer core, same vs different socket

**Stretch**
- Model-check the SPSC algorithm with Relacy or CDSChecker

**Read**
- Anthony Williams, *C++ Concurrency in Action* (2nd ed.), ch. 5 and 7
- Herlihy & Shavit, *The Art of Multiprocessor Programming*
- Thompson, Farley, Barker, Gee, Stewart, "Disruptor: High performance alternative to bounded queues for exchanging data between concurrent threads"
- Paul McKenney, *Is Parallel Programming Hard, And, If So, What Can You Do About It?*

**Exit criteria:** SPSC meets the core latency/throughput targets and is TSan-clean.

## LL-5 — Async low-latency logger & shared journal [Core] (~1 week)

**Concepts**
- Deferred formatting; the hot thread only copies arguments

**Build**
- [ ] Log call encodes format-string id + raw arguments into an SPSC ring
- [ ] Compile-time format string validation
- [ ] Background thread decodes and writes (buffered, `O_APPEND`)
- [ ] Back-pressure policy: drop + counter, never block the hot thread
- [ ] Binary log file + offline decoder tool
- [ ] **Shared append-only journal library** (`libs/journal`): sequenced, CRC-per-record binary records, fsync policies, rotation, forward reader for replay. This is the single journal implementation reused by GW-3 (OMS), OB-11 (engine snapshots/recovery), LL-16 (record/replay), APP-7 (audit) and OB-14/GW-11 (replication)

**Verify**
- [ ] Hot-path call cost p99 < 50 ns
- [ ] No lost lines under normal load; drop counter under overload test

**Stretch**
- Compare against Quill, NanoLog and spdlog async

**Read**
- Stephen Yang, Seo Jin Park, John Ousterhout, "NanoLog: A Nanosecond Scale Logging System" (USENIX ATC 2018)

**Exit criteria:** all hot-path components log through it.

## LL-6 — Binary protocols & serialization [Core] (~2 weeks)

**Concepts**
- Endianness, alignment, strict aliasing, `std::bit_cast`, `std::start_lifetime_as`
- Fixed-layout vs variable-length encodings; schema evolution

**Build**
- [ ] Zero-copy message views (`MessageView<T>` over `std::span<const std::byte>`)
- [ ] Big-endian field readers compiled to single `movbe`/`bswap`
- [ ] NASDAQ ITCH 5.0 decoder (feeds OB-7)
- [ ] SBE-style codec generator from a small schema (Python generator → C++ headers)
- [ ] Framing: length-prefixed TCP stream reassembly

**Verify**
- [ ] libFuzzer on every decoder; UBSan clean
- [ ] Decode throughput on a full ITCH day file

**Stretch**
- Generate decoders with dispatch via `switch` vs jump table vs template table; measure

**Read**
- NASDAQ, *TotalView-ITCH 5.0* specification
- Real Logic, Simple Binary Encoding (SBE) documentation

**Exit criteria:** ITCH day file decoded with zero allocations at > 20M msgs/s.

## LL-7 — Networking [Core] (~2 weeks, Linux/WSL2)

**Concepts**
- Socket buffers, Nagle, `TCP_NODELAY`, `SO_BUSY_POLL`, interrupt coalescing
- UDP multicast, A/B feed arbitration, sequence gaps

**Build**
- [ ] Non-blocking TCP client/server with `epoll` (edge-triggered)
- [ ] UDP multicast receiver with gap detection
- [ ] A/B line arbitration (take first arrival per sequence number)
- [ ] TLS/WebSocket client for crypto venues (Boost.Beast or similar)
- [ ] `io_uring` receive path experiment

**Verify**
- [ ] Loopback and two-host round-trip latency histograms
- [ ] `SO_TIMESTAMPING` software timestamps to split kernel vs user time

**Stretch**
- `recvmmsg` batching vs single `recv`

**Read**
- W. Richard Stevens, *UNIX Network Programming*, Vol. 1
- Linux kernel documentation: `Documentation/networking/timestamping.rst`

**Exit criteria:** multicast feed with A/B arbitration replays a pcap with zero gaps missed.

## LL-8 — Threading model [Core] (~1 week)

**Concepts**
- Pinning, NUMA, SMT siblings, wait strategies, priority inversion

**Build**
- [ ] Thread pinning helpers (`pthread_setaffinity_np` / `SetThreadAffinityMask`)
- [ ] Wait strategies: busy-spin (`_mm_pause`), spin-then-yield, blocking
- [ ] Pipeline skeleton: feed → book → strategy → order threads connected by SPSC queues
- [ ] Topology discovery (hwloc) and a config-driven core map

**Verify**
- [ ] End-to-end pipeline latency histogram, each stage timestamped

**Stretch**
- Single-threaded "everything on one core" variant; compare

**Read**
- Carl Cook, CppCon 2017 "When a Microsecond Is an Eternity: High Performance Trading Systems in C++"

**Exit criteria:** pipeline processes 1M msgs/s with measured per-stage latency and zero steady-state allocations.

---

## LL-9 — CPU microarchitecture for latency [Advanced] (~2 weeks)

**Concepts**
- Out-of-order pipeline, front-end vs back-end bound, ports, µop cache
- Branch prediction and misprediction cost; TLB levels; hardware prefetchers
- Top-down microarchitecture analysis (TMA)

**Build**
- [ ] Micro-benchmarks: sorted vs unsorted branch, linked list vs array traversal, stride access, TLB thrash
- [ ] Branchless versions of hot comparisons (cmov, arithmetic masks)
- [ ] Data layout rewrite of one hot struct: hot/cold split, AoS → SoA
- [ ] Software prefetch experiment (`__builtin_prefetch`) on order-id lookups

**Verify**
- [ ] `perf stat` top-down metrics before/after; `perf c2c` for false-sharing detection
- [ ] llvm-mca / uiCA analysis of one hot loop

**Stretch**
- Instructions-per-cycle budget for the order book add path

**Read**
- Denis Bakhvalov, *Performance Analysis and Tuning on Modern CPUs*
- Agner Fog, *Optimizing software in C++* and *The microarchitecture of Intel, AMD and VIA CPUs*
- Intel, *64 and IA-32 Architectures Optimization Reference Manual*
- Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*

**Exit criteria:** one hot path improved ≥ 20% with a written top-down explanation of why.

## LL-10 — Compile-time techniques & compiler optimisation [Advanced] (~2 weeks)

**Concepts**
- Virtual dispatch cost, devirtualization, CRTP, `std::variant` + `visit`, `if constexpr`
- Inlining heuristics, `[[likely]]`/`[[unlikely]]`, `__attribute__((hot,cold,noinline))`
- LTO, PGO (`-fprofile-generate` / `-fprofile-use`), BOLT

**Build**
- [ ] Strategy/handler interface in three styles: virtual, CRTP, `variant` — benchmark
- [ ] Compile-time dispatch tables for message types
- [ ] CMake presets for `-O3 -march=native`, LTO, PGO pipeline (train on replay data)
- [ ] Cold-path outlining for error handling

**Verify**
- [ ] Inspect assembly (Compiler Explorer / `objdump -d`) for the hot path; no unexpected calls
- [ ] PGO/LTO speedup table on replay benchmark

**Stretch**
- BOLT post-link optimisation

**Read**
- Fedor Pikus, *The Art of Writing Efficient Programs*
- Matt Godbolt, CppCon 2017 "What Has My Compiler Done for Me Lately?"
- LLVM BOLT paper: Panchenko et al., "BOLT: A Practical Binary Optimizer for Data Centers and Beyond" (CGO 2019)

**Exit criteria:** release pipeline builds a PGO+LTO binary with a documented speedup.

## LL-11 — SIMD [Advanced] (~2 weeks)

**Concepts**
- SSE/AVX2/AVX-512 registers, lanes, masks; frequency licence effects of AVX-512
- Auto-vectorisation vs intrinsics vs `std::experimental::simd`

**Build**
- [ ] SIMD scan for message delimiters / field boundaries (text protocols, JSON from crypto WS)
- [ ] Vectorised price-level search (compare 8 prices at once)
- [ ] Vectorised checksum / sequence-gap check over a batch
- [ ] Runtime dispatch on CPU features with scalar fallback

**Verify**
- [ ] Scalar vs AVX2 vs AVX-512 benchmarks; correctness tests on identical inputs
- [ ] Parse crypto WS JSON with simdjson vs your hand-rolled parser

**Stretch**
- Branchless binary search with SIMD for level lookup

**Read**
- Geoff Langdale & Daniel Lemire, "Parsing Gigabytes of JSON per Second" (VLDB Journal 2019)
- Intel Intrinsics Guide

**Exit criteria:** one parser and one search routine vectorised with measured gains and a scalar fallback.

## LL-12 — Shared memory IPC & seqlocks [Advanced] (~2 weeks)

**Concepts**
- Process isolation vs latency; `shm_open`/`mmap`; robust layout across processes
- Seqlock: single writer, many readers, no reader-side stores

**Build**
- [ ] Shared-memory SPSC/broadcast ring between processes (feed handler → strategies)
- [ ] Seqlock for top-of-book / latest-value snapshots
- [ ] Versioned shared-memory header (magic, version, layout hash)
- [ ] Crash handling: reader detects dead writer via heartbeat

**Verify**
- [ ] Cross-process latency vs in-process
- [ ] Torn-read stress test for seqlock under TSan-equivalent reasoning + randomized test

**Stretch**
- Compare against Aeron IPC

**Read**
- Hans Boehm, "Can Seqlocks Get Along with Programming Language Memory Models?" (MSPC 2012)
- Real Logic, Aeron documentation (IPC and log buffers)

**Exit criteria:** feed handler and strategy run as separate processes with < 2× in-process latency.

## LL-13 — Linux tuning deep dive [Advanced] (~2 weeks, bare metal)

**Concepts**
- Scheduler noise sources: timer ticks, IRQs, RCU callbacks, kworkers, SMIs
- Power management: C-states, P-states, turbo; THP compaction stalls

**Build**
- [ ] Boot parameters: `isolcpus`, `nohz_full`, `rcu_nocbs`, `intel_idle.max_cstate` / `processor.max_cstate`
- [ ] IRQ affinity script: move all IRQs off isolated cores; NIC queues pinned to chosen cores
- [ ] CPU governor `performance`, disable THP defrag, disable SMT on trading cores (experiment)
- [ ] Jitter-measurement tool: tight loop recording gaps > N ns (like `hiccups` / sysjitter)
- [ ] Tuning checklist script that validates the host before the engine starts

**Verify**
- [ ] Jitter histogram before/after each tuning step — keep a table
- [ ] `perf sched`, `/proc/interrupts` diff on isolated cores == 0

**Stretch**
- `tuned` profile `network-latency`; real-time kernel (`PREEMPT_RT`) comparison

**Read**
- Red Hat, *Low Latency Performance Tuning for Red Hat Enterprise Linux* (tuning guide)
- Linux kernel documentation: `admin-guide/kernel-parameters`, NO_HZ docs
- Brendan Gregg, *Systems Performance*, CPU and kernel chapters

**Exit criteria:** isolated core shows max observed hiccup < 10 µs over 1 hour.

## LL-14 — Kernel bypass networking [Expert] (~3 weeks)

**Concepts**
- Why the kernel costs microseconds; polling vs interrupts; zero-copy RX rings
- DPDK PMDs, AF_XDP, Solarflare/AMD Onload and ef_vi, RDMA/RoCE overview

**Build**
- [ ] AF_XDP UDP receive path (works on commodity NICs) feeding the SPSC ring
- [ ] DPDK receive loop on a supported NIC or virtual device (`net_pcap`/`net_tap`) for learning
- [ ] Common `PacketSource` interface: kernel socket / AF_XDP / DPDK / pcap replay
- [ ] Minimal UDP/IP parsing without the stack

**Verify**
- [ ] Latency comparison table: kernel UDP vs busy-poll vs AF_XDP vs DPDK
- [ ] No packet loss at target rate (pktgen or tcpreplay)

**Stretch**
- Onload/ef_vi if Solarflare/AMD X2 hardware is available

**Read**
- DPDK Programmer's Guide
- Linux kernel documentation: `networking/af_xdp.rst`
- Høiland-Jørgensen et al., "The eXpress Data Path: Fast Programmable Packet Processing in the Operating System Kernel" (CoNEXT 2018)

**Exit criteria:** pcap-driven feed processed through a bypass path with a measured improvement over kernel sockets.

## LL-15 — Hardware timestamping & clock sync [Expert] (~2 weeks)

**Concepts**
- PTP (IEEE 1588), boundary/transparent clocks, `ptp4l` / `phc2sys`, NTP vs PTP accuracy
- NIC hardware timestamps; MiFID II RTS 25 clock accuracy requirements

**Build**
- [ ] Enable `SO_TIMESTAMPING` hardware RX/TX timestamps (if NIC supports)
- [ ] `phc2sys` to discipline system clock; monitor offset
- [ ] Wire-to-wire latency measurement: NIC RX timestamp → order TX timestamp
- [ ] Clock-offset metrics exported to Prometheus

**Verify**
- [ ] Offset histogram over 24h; alert if > threshold

**Stretch**
- Packet capture with timestamps via a mirror port and offline tick-to-trade analysis

**Read**
- IEEE 1588-2019 overview; linuxptp project documentation
- ESMA, MiFID II RTS 25 (clock synchronisation)

**Exit criteria:** tick-to-trade measured from hardware timestamps rather than software clocks.

## LL-16 — Determinism, record/replay & FPGA awareness [Expert] (~3 weeks)

**Concepts**
- Deterministic state machines; inputs = only source of non-determinism
- Journaling inputs for exact replay; replay-based debugging
- FPGA/ASIC in trading: where they sit (feed parsing, pre-trade risk, tick-to-trade in hundreds of ns), HLS vs RTL — conceptual

**Build**
- [ ] Record every external input + timestamp with the LL-5 journal library (no new journal format)
- [ ] Replay driver that reproduces a production session bit-for-bit (same outputs, same order)
- [ ] Inject time via a `Clock` interface (real vs replay clock)
- [ ] Divergence detector: hash of outputs per N events in live vs replay
- [ ] FPGA write-up: design sketch of an ITCH parser + book top on FPGA, latency budget per stage

**Verify**
- [ ] Replay of a 1-hour session produces identical output hash
- [ ] Bug-reproduction exercise using only the journal

**Stretch**
- Small Verilog/HLS ITCH field extractor simulated in Verilator

**Read**
- Martin Fowler, "The LMAX Architecture"
- John W. Lockwood et al., "A Low-Latency Library in FPGA Hardware for High-Frequency Trading" (HOTI 2012)

**Exit criteria:** any session can be replayed deterministically from its journal.

---

## Common pitfalls

- Benchmarking with turbo, SMT siblings and unpinned threads, then trusting the numbers
- Reporting averages; ignoring coordinated omission
- `std::atomic` with `seq_cst` everywhere "to be safe", or `relaxed` without a proof
- False sharing between producer and consumer indices
- Logging, `std::string`, `std::function` or exceptions sneaking into the hot path
- Page faults on first touch of pools during market open
- Measuring on WSL2/VMs and drawing conclusions about bare metal
- Optimising code that profiling never showed as hot
- Assuming `-march=native` binaries run on the production host

## Deliverables & portfolio artifacts

- `libs/ll/` library: clock, histogram, pools, SPSC/MPSC/broadcast queues, seqlock, logger, codecs, packet sources
- Benchmark report (Markdown + charts) with the target-metrics table filled in
- Jitter tuning log: each Linux setting and its measured effect
- Kernel vs bypass networking comparison
- Deterministic replay demo with output-hash verification
- Blog-style write-ups: "SPSC queue from scratch", "Measuring latency honestly", "What 1 µs buys you"

## Interview talking points

- Walk through your SPSC queue: memory orderings chosen and why each is sufficient
- How you proved zero allocations on the hot path
- A real false-sharing or TLB issue you found with `perf` and how you fixed it
- Virtual vs CRTP vs variant dispatch: measured cost and when it matters
- Sources of jitter on Linux and how you eliminated each one
- Why kernel bypass helps and what it costs operationally
- How deterministic replay changes debugging of production incidents
- Where FPGAs beat software in trading and where they don't
